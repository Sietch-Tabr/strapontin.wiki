# Déploiement

L'infrastructure de Strapontin, l'intégration continue et la mise en production, et ce qu'il faut adapter pour l'héberger soi-même. L'exploitation courante (sauvegardes, supervision, incidents) est dans [[Exploitation]].

## Infrastructure

| Élément        | Valeur                                                                                                   |
| -------------- | -------------------------------------------------------------------------------------------------------- |
| Hyperviseur    | Proxmox VE (hôte `192.168.1.99`, réseau d'administration distinct)                                       |
| Prod           | LXC 113, Debian 13 non privilégié, `192.168.20.79` (VLAN 20), 2 vCPU, 3 Go, 20 Go                        |
| Dev            | LXC 114, `192.168.20.78`, démarré à la demande                                                           |
| CI             | GitHub Actions (runners hébergés par GitHub, Ubuntu 24.04)                                               |
| Reverse proxy  | Nginx Proxy Manager (LXC 100) : `strapontin.kwaite.fr` → `192.168.20.79:8080`                            |
| Sur chaque LXC | PostgreSQL 19 ; `strapontin-web` (8080, actuator 9090) ; `strapontin-worker` (local 8081, actuator 9091) |

La CI ne reçoit aucun secret de déploiement et n'atteint ni les LXC ni l'hyperviseur : un pipeline compromis ne peut rien livrer. Les JAR sont livrés depuis le poste de l'administrateur.

## Intégration continue et mise en production

Chaque push sur `main` déclenche `.github/workflows/ci.yml`, qui teste, analyse et construit, mais ne déploie rien. Une seule exécution à la fois ; une exécution en attente est remplacée par la plus récente. La même CI tourne aussi sur chaque PR vers `main`, sans attestation ni release.

| Job                | Contenu                                                                                                        | Après               |
| ------------------ | -------------------------------------------------------------------------------------------------------------- | ------------------- |
| `tests-java`       | Tests Java des sept modules (Testcontainers)                                                                   | —                   |
| `analyse-statique` | Checkstyle, PMD (duplication comprise), SpotBugs, Spotless, tests des scripts d'exploitation                   | —                   |
| `front`            | Outillage `.claude`, avertissements de `npm ci` et du build, Vitest, ESLint, stylelint, build de l'application | —                   |
| `dependances`      | Inventaire des dépendances Java (CycloneDX) puis vulnérabilités connues (OSV), Java et npm, bloquante          | —                   |
| `secrets`          | Détection de secrets (gitleaks) sur tout l'historique                                                          | —                   |
| `origine-du-tag`   | Un tag `v*` dont le commit n'appartient pas à `main` fait échouer le job : ni JAR ni release (sans effet sur un push de `main`) | —                   |
| `construction`     | Les quatre JAR (web, worker, mise-a-jour, exploitation-controle, avec l'application Vue du job `front`), archive d'exploitation (reproductible octet pour octet : entrées triées, dates et propriétaires fixés, empaquetage Python, contrôlé par `tester-exploitation.sh`), `tester-sauvegardes.sh` avec le JAR construit ; lecture seule, sans jeton OIDC | tous les précédents |
| `attestation`      | Attestation de provenance des fichiers de l'artefact `jars` : job sans Maven, seul à signer (dépôt public seulement) | `construction` |
| `publication`      | Release GitHub (tag `vX.Y.Z` seulement) : JAR, archive d'exploitation, `SHA256SUMS` | `construction`, `attestation` |

Les trois jobs qui ne livrent rien (`tests-java`, `analyse-statique`, `dependances`) gardent les dépendances Maven en cache, pour ne pas retélécharger environ 140 Mo à chaque exécution ; `construction` et `publication` n'ont aucun cache, donc les JAR livrés et attestés viennent toujours de Maven Central. Seuls les push de `main` et de tags écrivent dans ce cache. Quand Maven Central refuse un téléchargement malgré les reprises de Maven (limite de débit, HTTP 429), `scripts/mvn-avec-reprise.sh` relance la commande entière, trois exécutions au plus ; une erreur de construction n'est jamais rejouée et les fichiers livrés restent identiques.

Les actions sont épinglées par leur SHA de commit, les images d'outils par leur condensat, et le jeton de la CI est en lecture seule sauf dans `attestation` (OIDC et attestation, sans Maven) et `publication` (release). Les JAR et le build du front passent d'un job à l'autre par des artefacts conservés un jour.

**Livraison** : le skill `/deploiement-prod`, lancé par l'administrateur, vérifie que le commit a un run vert, télécharge les JAR de l'artefact, vérifie leur attestation (`gh attestation verify`, avec le commit et le workflow attendus), sauvegarde la base, livre les scripts puis les JAR et lance `update.sh`. La prod ne reçoit jamais un JAR construit sur un poste.

**Release** : un tag `vX.Y.Z` fait rejouer tous les jobs puis publier la release (commit dans `main`, étiquette `v<version du pom>`, ou avec un suffixe pour une pré-version, publiée comme pré-release avec une note fixe : une pré-version d'essai n'a ni entrée de changelog ni entrée de Roadmap). Elle contient `web.jar`, `worker.jar`, `mise-a-jour.jar` (module de mise à jour depuis l'administration), `exploitation-controle.jar` (commandes d'exploitation : les scripts de contrôle n'en sont que des enveloppes), `exploitation.tar.gz` (scripts, unités systemd, `aide.conf`, manifeste sha256, rangés comme dans `/opt/strapontin/exploitation`) et `SHA256SUMS`. Leurs attestations sont lues par empreinte sur l'API de GitHub, elles ne sont pas jointes. Les notes viennent du changelog utilisateur.

**Tags** (3.2.3) : un ruleset du dépôt (`protection-tags-versions`, réglage hors code) réserve la création des tags `v*` au rôle administrateur et interdit leur suppression et leur déplacement ; la clôture d'un jalon tague donc avec le compte administrateur.

**Dépôt** : aucun secret n'est configuré dans la CI. Le push forcé et la suppression de `main` sont interdits par une règle du dépôt ; l'analyse des secrets de GitHub et sa protection au push sont activées ; Dependabot ne propose que les mises à jour des actions (les alertes de sécurité Maven et npm n'ouvrent aucune demande de fusion).

**Règles** : jamais de push direct sur `main` ; travail sur une branche, validation sur dev, demande de fusion, merge. La clôture d'un jalon suit le skill `/cloture-jalon`.

## `update.sh`

Le script de mise à jour, sur le LXC, lancé par `/deploiement-prod` ou `/deploy-dev` :

1. Contrôle d'intégrité (AIDE) : un fichier modifié hors déploiement bloque la mise à jour de la référence et lève une alerte.
2. `web.jar.new` et `worker.jar.new` remplacent les JAR en service, les précédents gardés en `.jar.prev`.
3. Redémarrage puis contrôle de santé ; en cas d'échec, retour aux JAR précédents, qui retire les `.jar.prev` que la référence d'intégrité attend : elle est donc régénérée aussi dans ce cas (sauf si un changement externe a déjà été détecté, la référence reste alors à authentifier).
4. Si `mise-a-jour.jar.new` ou `exploitation-controle.jar.new` sont présents, ils remplacent les JAR du même nom (après un déploiement réussi seulement ; un retour en arrière n'y touche pas). Ils sont livrés par la mise à jour depuis l'administration.
5. Régénération de la référence d'intégrité.

Les migrations Flyway s'appliquent au démarrage du web.

## Services

- `strapontin-worker` : arrêt jusqu'à 90 s, le temps de terminer un job en cours (Quartz attend la fin des jobs ; les appels HTTP sont bornés dans le temps).
- PostgreSQL : `statement_timeout` et `idle_in_transaction_session_timeout` à 30 s, pour qu'une transaction bloquée n'épuise jamais le pool de connexions.
- Timers systemd : sauvegardes locale et NAS (quotidiennes, indépendantes des déploiements), contrôle d'intégrité (4h), contrôle système (`strapontin-controle-systeme.timer`).

## Reverse proxy (Nginx Proxy Manager)

- Proxy host `strapontin.kwaite.fr` vers `192.168.20.79:8080`, Let's Encrypt, HTTPS forcé, HTTP/2, WebSocket désactivé.
- Configuration avancée : en-têtes de sécurité (voir [[Sécurité]]), refus des fichiers cachés (`.git`, `.env`), limitation de débit par IP.
- Page de maintenance (`scripts/maintenance.html`, déposée dans `/data/maintenance` du LXC 100) servie sur les erreurs 502 et 503, et qui se recharge seule au retour du service.
- NPM régénère sa configuration depuis sa base SQLite : une modification se fait dans l'interface ou dans la base, jamais dans le fichier `.conf`.

## Héberger sa propre instance

**Prérequis** : Proxmox VE avec un modèle Debian 13, un bridge réseau, un NAS monté sur l'hôte (`provision.sh` refuse les deux profils sans lui).

**À adapter** dans le bloc de paramètres en tête de `scripts/provision.sh` : `IP`, `GW`, `BRIDGE`, `VLAN_TAG`, `MAC`, `NAS_MOUNT_PATH`. Le script crée le LXC, installe PostgreSQL et Java, génère `/etc/opt/strapontin/strapontin.env` et ses secrets, dont celui du compte rendu de mise à jour (à archiver : sans `APP_CONFIG_SECRET`, la configuration chiffrée est perdue), installe les services et les timers.

**Premier déploiement** : `provision.sh` ne livre aucun JAR. Après lui : (1) construire `mvn -f java/pom.xml -pl web,worker,mise-a-jour,exploitation-controle -am package` (après `npm run build` dans `front/`), ou prendre les quatre JAR attestés d'un run vert de `main` ; (2) les copier dans `/opt/strapontin/application/` sous les noms `web.jar.new`, `worker.jar.new`, `mise-a-jour.jar.new` et `exploitation-controle.jar.new` ; (3) lancer `/opt/strapontin/exploitation/update.sh`, qui les met en place, redémarre les services et prépare la mise à jour depuis l'administration ; (4) ouvrir `/setup`. `/deploy-dev` et `/deploiement-prod` font ces étapes.

**Mise à jour depuis l'administration** : `preparer-mise-a-jour.sh` (appelé par `provision.sh` et par chaque `update.sh`, idempotent) crée les dossiers `demandes` (propriétaire `strapontin`, 0750, écrit par l'application), `etat` (root, 0755, lu par l'application), `telechargements` et `sigstore` (root, 0700) sous `/var/opt/strapontin`, ajoute `UPDATE_INTERNAL_SECRET` à `strapontin.env` s'il manque (jamais écrasé) et active `strapontin-mise-a-jour.path`. Un LXC déjà en service est donc prêt dès son prochain déploiement. Le module est ensuite remplacé par les mises à jour elles-mêmes (`mise-a-jour.jar.new`, mis en place par `update.sh` après un déploiement réussi).

**Clés à obtenir**, toutes saisies ensuite dans Administration → Configuration, aucune n'empêchant le démarrage :

| Clé                      | Source                                      | Sans elle                              |
| ------------------------ | ------------------------------------------- | -------------------------------------- |
| Ticketmaster             | developer.ticketmaster.com (gratuit)        | Aucun concert Ticketmaster             |
| Resend et secret webhook | resend.com (3 000 emails par mois gratuits) | Aucun email ; liens affichés à l'admin |
| VAPID                    | générées depuis l'administration            | Pas de notification push               |

**Sans la CI GitHub** : construire (`mvn -f java/pom.xml -pl web,worker,mise-a-jour,exploitation-controle -am clean package`), copier les quatre JAR en `.jar.new` et lancer `update.sh`, comme décrit dans [[Développement-local]].
