# Déploiement

L'infrastructure de Strapontin, l'intégration continue et la mise en production, et ce qu'il faut adapter pour l'héberger soi-même. L'exploitation courante (sauvegardes, supervision, incidents) est dans [[Exploitation]].

## Infrastructure

| Élément        | Valeur                                                                                                   |
| -------------- | -------------------------------------------------------------------------------------------------------- |
| Hyperviseur    | Proxmox VE (hôte `192.168.1.99`, réseau d'administration distinct)                                       |
| Prod           | LXC 113, Debian 13 non privilégié, `192.168.20.79` (VLAN 20), 2 vCPU, 2 Go, 20 Go                        |
| Dev            | LXC 114, `192.168.20.78`, démarré à la demande                                                           |
| CI             | Woodpecker, LXC 111 (`192.168.20.88`), 2 Go                                                              |
| Reverse proxy  | Nginx Proxy Manager (LXC 100) : `strapontin.kwaite.fr` → `192.168.20.79:8080`                            |
| Sur chaque LXC | PostgreSQL 18 ; `strapontin-web` (8080, actuator 9090) ; `strapontin-worker` (local 8081, actuator 9091) |

Le LXC de CI n'a volontairement aucune route vers le réseau d'administration de Proxmox : un pipeline compromis ne peut pas atteindre l'hyperviseur.

## Intégration continue et mise en production

Chaque push sur `main` déclenche `.woodpecker/ci.yaml`, qui teste, construit et déploie la prod. Un seul pipeline à la fois (`concurrency: limit: 1`).

| Étape                    | Contenu                                              | Après                    |
| ------------------------ | ---------------------------------------------------- | ------------------------ |
| `test`                   | Tests Java des quatre modules (Testcontainers)       | —                        |
| `test-front`             | Vitest                                               | —                        |
| `build-front`            | Build de l'application Vue, sans avertissement non déclaré | `test-front`       |
| `lint-front`             | Outillage `.claude`, essais du contrôle d'avertissements, avertissements de `npm ci`, ESLint, stylelint | `build-front` |
| `static-analysis`        | Checkstyle, PMD (duplication comprise), Spotless     | `test`, `lint-front`     |
| `inventaire-dependances` | Inventaire des dépendances Java (CycloneDX)          | `static-analysis`        |
| `analyse-dependances`    | Vulnérabilités connues (OSV), Java et npm, bloquante | `inventaire-dependances` |
| `build`                  | JAR web et worker                                    | toutes les précédentes   |
| `backup`                 | Sauvegarde de la prod                                | `build`                  |
| `deploy`                 | Copie des JAR et des scripts, `update.sh`            | `backup`                 |

Les étapes lourdes sont sérialisées : avec 2 Go de mémoire, deux installations npm simultanées ou l'analyse statique en parallèle d'une étape front ont déjà provoqué des arrêts par manque de mémoire.

**Secrets Woodpecker** : `ssh_key` (clé SSH vers le LXC prod), `lxc_host` (son adresse). Le dépôt doit être marqué « trusted » (volumes du cache Maven). Le webhook Codeberg ne doit envoyer que l'événement push.

**Règles** : jamais de push direct sur `main` ; travail sur une branche, validation sur dev, demande de fusion, merge. La clôture d'un jalon suit le skill `/cloture-jalon`.

## `update.sh`

Le script de mise à jour, sur le LXC, déployé par la CI ou `/deploy-dev` :

1. Contrôle d'intégrité (AIDE) : un fichier modifié hors déploiement bloque la mise à jour de la référence et lève une alerte.
2. `web.jar.new` et `worker.jar.new` remplacent les JAR en service, les précédents gardés en `.jar.prev`.
3. Redémarrage puis contrôle de santé ; en cas d'échec, retour aux JAR précédents, qui retire les `.jar.prev` que la référence d'intégrité attend : elle est donc régénérée aussi dans ce cas (sauf si un changement externe a déjà été détecté, la référence reste alors à authentifier).
4. Régénération de la référence d'intégrité.

Les migrations Flyway s'appliquent au démarrage du web.

## Services

- `strapontin-worker` : arrêt jusqu'à 90 s, le temps de terminer un job en cours (Quartz attend la fin des jobs ; les appels HTTP sont bornés dans le temps).
- PostgreSQL : `statement_timeout` et `idle_in_transaction_session_timeout` à 30 s, pour qu'une transaction bloquée n'épuise jamais le pool de connexions.
- Timers systemd : sauvegardes locale et NAS (quotidiennes, indépendantes des déploiements), contrôle d'intégrité (4h).

## Reverse proxy (Nginx Proxy Manager)

- Proxy host `strapontin.kwaite.fr` vers `192.168.20.79:8080`, Let's Encrypt, HTTPS forcé, HTTP/2, WebSocket désactivé.
- Configuration avancée : en-têtes de sécurité (voir [[Sécurité]]), refus des fichiers cachés (`.git`, `.env`), limitation de débit par IP.
- Page de maintenance (`scripts/maintenance.html`, déposée dans `/data/maintenance` du LXC 100) servie sur les erreurs 502 et 503, et qui se recharge seule au retour du service.
- NPM régénère sa configuration depuis sa base SQLite : une modification se fait dans l'interface ou dans la base, jamais dans le fichier `.conf`.

## Héberger sa propre instance

**Prérequis** : Proxmox VE avec un modèle Debian 13, un bridge réseau, un NAS monté sur l'hôte (`provision.sh` refuse les deux profils sans lui).

**À adapter** dans le bloc de paramètres en tête de `scripts/provision.sh` : `IP`, `GW`, `BRIDGE`, `VLAN_TAG`, `MAC`, `NAS_MOUNT_PATH`. Le script crée le LXC, installe PostgreSQL et Java, génère `/etc/opt/strapontin/strapontin.env` et ses secrets (à archiver : sans `APP_CONFIG_SECRET`, la configuration chiffrée est perdue), installe les services et les timers.

**Clés à obtenir**, toutes saisies ensuite dans Administration → Configuration, aucune n'empêchant le démarrage :

| Clé                      | Source                                      | Sans elle                              |
| ------------------------ | ------------------------------------------- | -------------------------------------- |
| Ticketmaster             | developer.ticketmaster.com (gratuit)        | Aucun concert Ticketmaster             |
| Resend et secret webhook | resend.com (3 000 emails par mois gratuits) | Aucun email ; liens affichés à l'admin |
| VAPID                    | générées depuis l'administration            | Pas de notification push               |

**Sans Woodpecker** : construire (`mvn -f java/pom.xml -pl web,worker -am clean package`), copier les JAR en `.jar.new` et lancer `update.sh`, comme décrit dans [[Développement-local]].
