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

### Tests E2E Playwright

Tests de bout en bout sur l'app déployée sur le LXC dev. Les tests utilisent un compte admin dédié (`e2e-admin`) — distinct du compte personnel — pour éviter toute pollution de données.

```bash
cd e2e
E2E_IDENTIFIANT=e2e-admin \
  E2E_MOT_DE_PASSE=... \
  npx playwright test
```

Le compte `e2e-admin` doit être créé une fois après le premier `/setup` (voir ci-dessous).

## Premier compte et initialisation dev

En environnement vierge :

1. Accéder à `/setup` — créer le premier compte admin personnel (accessible uniquement si aucun utilisateur en base)
2. Exécuter `seed-e2e.sh` depuis le Mac pour créer le compte dédié aux tests automatisés :

```bash
bash scripts/seed-e2e.sh root@192.168.20.78
```

Ce script vérifie que le setup a bien été effectué (au moins un utilisateur en base), puis insère `e2e-admin` avec `role=admin` directement en SQL. À n'exécuter qu'une seule fois. Les credentials sont définis dans le script — les reporter dans `e2e/.env`.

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
