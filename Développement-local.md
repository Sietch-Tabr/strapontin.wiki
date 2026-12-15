# Développement local

Construire, tester et déployer sur l'environnement de développement. L'infrastructure elle-même est décrite dans [[Déploiement]].

## Environnement

- Code et build sur le poste du développeur ; application déployée sur le LXC dev (VMID 114, `192.168.20.78`), qui ne démarre pas tout seul (`pct start 114` sur l'hôte Proxmox).
- Outils : JDK 27, Maven (3.10.3 sur le poste de développement ; la CI utilise celui de son image), Node 26, Docker (tests d'intégration).
- Application : `http://192.168.20.78:8080`. Actuator : ports 9090 (web) et 9091 (worker). Le worker n'écoute qu'en local.
- Journaux : `journalctl -fu strapontin-web`, `journalctl -fu strapontin-worker` sur le LXC.

## Installer un nouveau poste

- Cloner le dépôt et, à côté, le wiki : `git clone https://github.com/Sietch-Tabr/strapontin.wiki.git strapontin-wiki` (`scripts/verifier-doc.sh` le cherche en `../strapontin-wiki`, ou dans `$DEPOT_WIKI`). Le wiki GitHub se sert depuis `master` : publier par `git push origin main:master` si le remote s'appelle `origin`, puis comparer `git ls-remote <remote> refs/heads/master` à `git rev-parse HEAD`.
- Outils : ceux de la section Environnement, plus `gh` connecté au dépôt, `npm ci` dans `front/` et `e2e/` puis `npx playwright install`, et l'accès SSH au réseau local des conteneurs (tunnel `ssh -L 15432:127.0.0.1:5432 root@192.168.20.78` pour les tests d'intégration sur la base du dev).
- Fichiers locaux, jamais versionnés : `.claude/scripts/acces.local.sh` (à créer depuis `acces.exemple.sh`, accès aux conteneurs prod et dev), `CLAUDE.local.md` (préférences du poste), `.claude/settings.local.json` (permissions).
- Mémoire de Claude Code : elle n'est pas dans le dépôt. L'état d'un jalon vit dans les tickets, la Roadmap et la pull request ; l'historique du suivi de fiabilité est dans `.claude/skills/suivi-fiabilite/HISTORIQUE.md`, et le skill recrée son fichier d'état au premier check.

## Variables d'environnement

`/etc/opt/strapontin/strapontin.env` (root, `chmod 600`), généré par `provision.sh`, commun au web et au worker, lu par systemd :

| Variable                                                                            | Rôle                                                                                      |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | Connexion PostgreSQL                                                                      |
| `APP_CONFIG_SECRET`                                                                 | Clé de chiffrement de la configuration et des secrets TOTP                                |
| `BACKUP_INTERNAL_SECRET`, `INTEGRITY_INTERNAL_SECRET`, `UPDATE_INTERNAL_SECRET`     | Authentification des scripts de sauvegarde et d'intégrité, compte rendu de la mise à jour |
| `SPRING_PROFILES_ACTIVE`                                                            | `dev` ou `prod`                                                                           |

Le profil `dev` autorise l'accès par adresse IP, un cookie non `Secure` (HTTP) et la remise à zéro des limites de débit par les tests. Les clés Ticketmaster, Resend et VAPID se saisissent dans Administration → Configuration.

## Construire et déployer sur dev

Le skill `/deploy-dev` enchaîne tout : build du front, build Maven avec tests, livraison des scripts et des JAR, `update.sh`, lecture des journaux. À la main :

```bash
cd front && npm ci && npm run build && cd ..
mvn -f java/pom.xml -pl web,worker,mise-a-jour,exploitation-controle -am clean package
SSH=ssh SCP=scp HOST=root@192.168.20.78
. scripts/deposer-exploitation.sh && deposer_exploitation
for jar in web worker mise-a-jour exploitation-controle; do
  scp java/$jar/target/$jar-*.jar root@192.168.20.78:/opt/strapontin/application/$jar.jar.new
done
ssh root@192.168.20.78 /opt/strapontin/exploitation/update.sh
```

Les quatre JAR viennent du même build : les scripts d'exploitation livrés appellent les commandes du JAR `exploitation-controle` de la même version (sans lui, une sauvegarde ou une restauration échoue avec un message clair). `update.sh` n'exige que `web.jar.new` et `worker.jar.new`, les deux autres sont mis en place s'ils sont présents.

`update.sh` vérifie que les fichiers livrés sont ceux du dépôt, contrôle l'intégrité, aligne unités et configuration AIDE (chaque écart est signalé), remplace les JAR en gardant les précédents (`.jar.prev`), redémarre, vérifie la santé et revient en arrière en cas d'échec.

## Migrations de base

Un seul jeu de migrations Flyway, dans `java/web/src/main/resources/db/migration/`, appliqué au démarrage du web ; les tests du worker l'appliquent aussi. Créer `V{N}__description.sql`, ne jamais modifier une migration déjà appliquée, indexer toute clé étrangère (un test le vérifie). Règles détaillées : `.claude/rules/sql-migrations.md`.

## Tests

| Suite                          | Commande                                                                                                                                                                                               |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Java (7 modules, Docker)       | `mvn -f java/pom.xml clean test -pl core,sources,web,worker,exploitation-commun,mise-a-jour,exploitation-controle -am`                                                                                 |
| Fonctions pures du front       | `cd front && npm run test:unit`                                                                                                                                                                        |
| Analyse statique Java          | `mvn -f java/pom.xml -pl core,sources,web,worker,exploitation-commun,mise-a-jour,exploitation-controle -am compile checkstyle:check pmd:check pmd:cpd-check spotless:check spotbugs:check -DskipTests` |
| Vulnérabilités des dépendances | `bash scripts/analyse-dependances.sh local` (Docker, même analyse que la CI)                                                                                                                           |
| Analyse statique front         | `cd front && npm run lint && npm run lint:css`                                                                                                                                                         |
| Bout en bout (dev)             | `cd e2e && npx playwright test`                                                                                                                                                                        |
| Analyse statique complète      | `bash scripts/analyse-statique.sh`                                                                                                                                                                     |
| Bout en bout, run détaché      | `bash e2e/lancer-e2e.sh` (`--suivre` pour se rattacher) : bilan « N réussis, N échecs, N instables, N ignorés »                                                                                        |

- Les tests Java montent un vrai PostgreSQL (Testcontainers). Sous macOS, `caffeinate -i` évite qu'une mise en veille perturbe une longue exécution.
- L'analyse statique est bloquante en CI : un échec local se corrige, ne se contourne pas.
- Les tests de bout en bout tournent toujours sur les cinq navigateurs (Chromium, Firefox, WebKit, Chrome et Safari mobiles), sans `--project`.
- Scripts du dev : `bash scripts/dev.sh demarrer|arreter|etat` (LXC 114), `bash scripts/sql-dev.sh "requête"` (SQL sur le dev, jamais la prod), `bash scripts/declencher-jobs-dev.sh [type…]` (les jobs Quartz un par un, détachés sur le LXC ; `--suivre` pour se rattacher). `node e2e/outils/releve-console.mjs` relève la console sur trois navigateurs en session utilisateur et admin, `node e2e/outils/verifier-service-worker.mjs` vérifie le service worker hors ligne sur `localhost`.

## Tests de bout en bout

- Ils s'exécutent contre le LXC dev, avec deux comptes dédiés : `e2eadmin` et `e2euser`, créés par `bash scripts/seed-e2e.sh root@192.168.20.78` (idempotent ; supprimer ensuite `e2e/tests/e2e/.auth-*.json`). Le script fait aussi suivre à `e2euser` les artistes les plus chargés jusqu'à plus de 150 concerts à venir (au moins deux pages de 100), pour que la pagination de Mes spectacles soit exercée. `seed-e2e.sh` refuse la production (adresse `192.168.20.79` ou `kwaite.fr`) puis toute cible dont `SPRING_PROFILES_ACTIVE` n'est pas `dev` : les mots de passe de ces comptes sont publics.
- `global-setup.ts` refuse d'abord toute cible qui n'est pas un serveur de profil dev (la route interne `/api/interne/mise-a-jour-etat` doit répondre 403, quel que soit le nom ou l'alias de l'adresse), puis revalide les sessions enregistrées auprès du serveur (`/api/session`) avant de les réutiliser. Il ouvre les deux sessions, remet à zéro les limites de débit des signalements et la cadence d'envoi des invitations (profil dev) et ajoute l'en-tête applicatif exigé par la protection contre les requêtes forgées.
- La limite de connexion (15 essais par 15 minutes par IP) peut être atteinte par des exécutions répétées : redémarrer `strapontin-web` sur dev la remet à zéro.
- Le dev est servi en HTTP : le service worker n'y est pas disponible.
- Durée normale d'un run complet : environ 15 minutes pour cinq projets (un worker, traçage au premier retry seulement) ; `lancer-e2e.sh` affiche la durée cumulée par projet et avertit au-delà de deux fois la médiane, signe d'un run anormal à diagnostiquer (charge du poste ou du dev).
- Un test ne s'ignore jamais faute de donnée : la précondition est posée par le seed ou par le test, sinon il échoue. Les navigateurs de Playwright doivent être réinstallés à chaque montée de version (`npx playwright install`).

## Mettre à jour le dev depuis une release, sans interface

Le dev expose, sur son seul profil, une demande de mise à jour protégée par le secret interne (pas de TOTP) :

```bash
SECRET=$(ssh root@192.168.20.78 "sed -n 's/^UPDATE_INTERNAL_SECRET=//p' /etc/opt/strapontin/strapontin.env")
curl -s -X POST -H "Authorization: Bearer $SECRET" http://192.168.20.78:8080/api/interne/mise-a-jour-demande
curl -s -H "Authorization: Bearer $SECRET" http://192.168.20.78:8080/api/interne/mise-a-jour-etat
```

La première demande la version proposée (la release publiée la plus récente, pré-versions comprises sur le dev) ; la seconde donne la version en service, la version proposée et le dernier état. Le module fait ensuite tout le reste (provenance, sauvegarde, retour arrière). Ces routes n'existent pas sur la prod.

## Instance vierge

1. Provisionner : copier `scripts/provision.sh` et `scripts/update.sh` dans `/tmp` de l'hôte Proxmox, puis y lancer en root `bash /tmp/provision.sh dev`.
2. Déployer (ci-dessus), ouvrir `/setup` et créer le premier administrateur.
3. Saisir les clés dans Administration → Configuration, puis lancer `seed-e2e.sh`.

Pour repartir d'une copie de la prod sans en reprendre les secrets, voir le skill `/restauration-dev`.

## Pièges connus de l'environnement

- **Numéro de migration Flyway** : ne jamais chercher la dernière version avec `ls | tail` ni `MAX(version)` de `flyway_schema_history` (colonne texte, tri lexical : `"9"` dépasse `"20"`). Trier par numéro réel : `ls java/web/src/main/resources/db/migration | sed 's/V\([0-9]*\)__.*/\1 &/' | sort -n`. Deux migrations de même numéro empêchent le démarrage ; seuls un démarrage réel ou un test d'intégration le révèlent.
- **Eclipse (jdtls) et Maven en ligne de commande** : sur le même arbre source, ils peuvent se concurrencer et produire des erreurs `cannot find symbol` ou `Failed to delete target/classes` transitoires. Relancer avec `clean` ; si l'erreur disparaît sans changement de code, c'était cette concurrence.
- **Safari MCP** : un menu natif `<select>` ouvert par `page_interactions` peut geler tout le serveur MCP. Pour déboguer des pages avec des `<select>`, utiliser un script Playwright autonome (`e2e/outils/releve-console.mjs`).
- **Lire le dev sans le démarrer** : depuis l'hôte Proxmox, `pct mount 114` monte son disque sous `/var/lib/lxc/114/rootfs` (journaux, base en lecture), puis `pct unmount 114`. Aucun service ni timer ne démarre.
- **Maven après un renommage ou une extraction de classes** : `mvn clean compile test-compile`, jamais `compile` seul (les `.class` périmés de `target/` masquent un symbole manquant). Jamais `-DskipTests`.
- **Hook de formatage Java** : il supprime tout import sans usage au moment de l'édition. Écrire l'import et son premier usage dans la même modification, sinon `grep -n "^import"` avant de compiler.
