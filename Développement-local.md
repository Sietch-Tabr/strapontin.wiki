# Développement local

## Environnement

Le développement se fait sur un LXC dédié (VMID 114, `192.168.20.78`, VLAN 20).
Stack : PostgreSQL 18, JDK 25 (Temurin/Eclipse), Maven 3.9.

Le LXC ne démarre pas automatiquement. Le démarrer et l'arrêter depuis le host Proxmox :

```bash
# Depuis le host Proxmox (192.168.1.99)
pct start 114
pct stop 114
```

## Accès

```bash
ssh root@192.168.20.78
```

Application : `http://192.168.20.78:8080` (web) / `http://192.168.20.78:8081` (worker)

## Démarrage automatique

Les services `strapontin-web` et `strapontin-worker` démarrent automatiquement au lancement du LXC.

```bash
# Logs en direct
journalctl -fu strapontin-web
journalctl -fu strapontin-worker

# Redémarrer après déploiement
systemctl restart strapontin-web strapontin-worker

# État des services
systemctl status strapontin-web strapontin-worker
```

## Variables d'environnement

Le fichier `java/web/.env` sur le LXC contient :

| Variable            | Description                                                         |
| ------------------- | ------------------------------------------------------------------- |
| `DATABASE_URL`      | `jdbc:postgresql://localhost/strapontin`                            |
| `APP_CONFIG_SECRET` | Secret dérivé de `BETTER_AUTH_SECRET` v1 (chiffrement `app_config`) |

Les clés applicatives (Ticketmaster, Resend, VAPID) se configurent depuis `/admin` → Configuration après le premier `/setup`.

## Build

```bash
# Sur le Mac (depuis la racine du repo)

# Build front Vue (requis si les sources front/ ont changé)
cd front && npm ci && npm run build && cd ..

# Build web complet
mvn -f java/pom.xml -pl web -am package -DskipTests
# → java/web/target/web-2.2.0.jar

# Build worker complet
mvn -f java/pom.xml -pl worker -am package -DskipTests
# → java/worker/target/worker-2.2.0.jar

# Build tous les modules
mvn -f java/pom.xml package -DskipTests
```

## Déploiement sur le LXC dev

```bash
scp java/web/target/web-2.0.0-SNAPSHOT.jar root@192.168.20.78:/opt/strapontin/web.jar
scp java/worker/target/worker-2.0.0-SNAPSHOT.jar root@192.168.20.78:/opt/strapontin/worker.jar
ssh root@192.168.20.78 "/opt/strapontin/update.sh"
```

`update.sh` redémarre les services et attend le healthcheck `/actuator/health`.

## Migrations DB

Les migrations Flyway sont dans `java/web/src/main/resources/db/migration/`. Elles sont appliquées **automatiquement au démarrage** de `strapontin-java-web`. Pour créer une nouvelle migration :

1. Créer `V{N}__description.sql` dans le dossier `db/migration/`
2. Ne jamais modifier les migrations existantes
3. Rebuilder et redémarrer le service — Flyway applique la migration au démarrage

## Tunnel SSH pour les tests d'intégration

```bash
# Ouvrir le tunnel (dans un terminal séparé)
ssh -L 15432:127.0.0.1:5432 root@192.168.20.78
```

## Tests

### Tests unitaires (JUnit 6 — aucune dépendance externe)

```bash
# Modules core, sources et web (controllers, services, sécurité)
mvn -f java/pom.xml -pl core,sources,web test

# Module spécifique
mvn -f java/pom.xml -pl core test
mvn -f java/pom.xml -pl sources test
mvn -f java/pom.xml -pl web test
```

### Tests d'intégration worker (Testcontainers — PostgreSQL réel)

```bash
# Requiert Docker
mvn -f java/pom.xml -pl worker -am test
```

### Tests unitaires front (Vitest, #781)

Portée volontairement réduite : uniquement les fonctions pures exportées de `front/src/utils/` (mapping statut→libellé/classe, formatage...), sans montage de composant ni jsdom — complémentaire à Playwright (flux utilisateur, rendu réel), pas redondant. Config dédiée (`front/vitest.config.js`), séparée de `vite.config.js` pour ne pas embarquer les plugins Vue/PWA dans l'exécution des tests.

```bash
cd front && npm run test:unit
```

### Analyse statique (Checkstyle/PMD/ESLint/stylelint, v2.9.1)

Bloquante en CI (`failOnViolation=true`) depuis v2.9.1, après remédiation intégrale de l'existant — un échec local doit être corrigé avant push, jamais contourné.

```bash
# Java : Checkstyle + PMD (java/checkstyle.xml, java/pmd-ruleset.xml)
mvn -f java/pom.xml -pl core,sources,web,worker -am compile checkstyle:check pmd:check -DskipTests

# Front : ESLint + stylelint (front/eslint.config.js, front/stylelint.config.js)
cd front && npm run lint && npm run lint:css
```

SpotBugs n'est pas activé (mis de côté au spike Java 25 initial du jalon, hors périmètre du mode bloquant). `selector-class-pattern` de stylelint assoupli pour accepter la convention BEM française du projet (`--modificateur`/`__element`) — voir `.claude/rules/frontend-vue.md`.

### Tests E2E Playwright

Tests de bout en bout sur l'app déployée sur le LXC dev. Depuis v2.2.2, les tests utilisent **deux comptes dédiés** créés par `seed-e2e.sh` — distincts du compte personnel pour éviter toute pollution de données :

- `e2eadmin` (`role=admin`) → session `tests/e2e/.auth-admin.json`
- `e2euser` (`role=user`) → session `tests/e2e/.auth-user.json` (storageState par défaut)

`global-setup.ts` ouvre les deux sessions via `POST /api/auth/login` et les met en cache. Les tests admin déclarent `test.use({ storageState: FICHIER_AUTH_ADMIN })`.

```bash
cd e2e
npx playwright test
# Mots de passe surchargeable au besoin :
E2E_ADMIN_MOT_DE_PASSE=... E2E_USER_MOT_DE_PASSE=... npx playwright test
```

Le test `invitation_tokenValide` **crée sa propre invitation** via `POST /api/admin/utilisateurs` au moment de l'exécution — il ne dépend plus du token pré-seedé. Il ne tourne que sur chromium.

`global-setup.ts` réinitialise automatiquement les buckets de rate-limiting avant chaque suite (via `DELETE /api/salles/rate-limits/signalement`, actif uniquement sur le profil `dev`). Le rate-limiter de **login** (`RateLimitingLoginFilter`, 15 tentatives/15 min par IP) n'a pas d'équivalent de reset — tout test effectuant plusieurs `POST /api/auth/login` doit être restreint à `chromium` (`test.skip(testInfo.project.name !== "chromium", ...)`) pour ne pas épuiser le quota partagé en le répétant sur les 5 projets navigateurs (constaté jalon 2.6.6, #877 : `mobile-chrome`/`mobile-safari` recevaient 429 au lieu de 401, exécutés en dernier après que les autres projets aient déjà consommé le quota).

**Piège `page.waitForFunction()` avec prédicat `async`** (découvert jalon 2.6.6) : si la fonction passée est `async () => {...}`, `waitForFunction` peut résoudre dès le premier appel dès que la fonction retourne un objet (la `Promise` elle-même, toujours _truthy_), sans attendre sa valeur résolue — constaté sur `navigator.serviceWorker.getRegistration()` dans `pwa.e2e.ts`, un test passait en ~100 ms indépendamment de l'état réel vérifié. Pour un prédicat asynchrone, préférer un polling manuel explicite (`while` + `await page.evaluate(async () => ...)` + `await page.waitForTimeout(...)`) plutôt que `page.waitForFunction()`.

**`navigator.serviceWorker` indisponible en E2E dev** : le LXC dev sert l'app en HTTP sur une IP privée (`192.168.20.78`), donc `window.isSecureContext` est `false` — l'API Service Worker (qui exige HTTPS ou `localhost`) n'est jamais exposée par le navigateur, quel que soit le code applicatif. Toute logique liée au service worker (ex. cycle `controllerchange`) doit être testée en Vitest avec un conteneur simulé plutôt qu'en E2E réel (voir `front/src/composables/useMiseAJourServiceWorker.js` + son test).

**Accès DB ponctuel depuis un test E2E** : pour simuler un état impossible à produire via l'API (ex. token de vérification réellement expiré, jalon 2.6.6 #877), passer par SSH direct sur le LXC dev (`ssh root@192.168.20.78`, contrairement à la prod où le SSH direct est bloqué) puis `su postgres -c "psql -d strapontin"`, avec le SQL transmis via **stdin** (`execFileSync("ssh", [...], { input: sql })`) plutôt qu'en argument — évite tout problème d'échappement des guillemets simples PostgreSQL à travers deux niveaux de shell (local + SSH). Toujours sur une donnée de test éphémère, jamais sur des données réelles, et seulement après validation explicite de l'utilisateur.

## Premier compte et initialisation dev

En environnement vierge :

1. Accéder à `/setup` — créer le premier compte admin personnel (accessible uniquement si aucun utilisateur en base)
2. Exécuter `seed-e2e.sh` depuis le Mac pour créer les comptes dédiés aux tests automatisés :

```bash
bash scripts/seed-e2e.sh root@192.168.20.78
```

Ce script insère directement en SQL (via `su - postgres`) les deux comptes E2E : `e2eadmin` (admin) et `e2euser` (user). Il insère aussi un artiste avec concerts à venir dans les favoris de `e2euser` (et les entrées `user_matches` correspondantes) — précondition du test de masquage d'accueil.

**Idempotent** — à relancer si les comptes ont été supprimés ou si la base a été réinitialisée. Après relancement, supprimer les sessions en cache pour forcer la reconnexion :

```bash
rm -f e2e/tests/e2e/.auth-admin.json e2e/tests/e2e/.auth-user.json
```

Entre les suites normales, il n'est pas nécessaire de relancer le seed — `global-setup.ts` réutilise les sessions existantes et réinitialise les buckets de rate-limiting.

## Provisioning (première fois)

```bash
# Depuis le Mac — pousser le script vers Proxmox puis l'exécuter
scp scripts/provision.sh root@192.168.1.99:/opt/strapontin/scripts/
ssh root@192.168.1.99 "bash /opt/strapontin/scripts/provision.sh --env dev"
```

## Détruire et reprovisioner

```bash
ssh root@192.168.1.99 "pct set 114 --protection 0 && pct stop 114 && pct destroy 114"
# Puis relancer le provisioning
scp scripts/provision.sh root@192.168.1.99:/opt/strapontin/scripts/
ssh root@192.168.1.99 "bash /opt/strapontin/scripts/provision.sh --env dev"
```
