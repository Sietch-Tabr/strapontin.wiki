# Déploiement

## Portabilité — déploiement par un tiers (auto-hébergement)

Le reste de cette page documente l'infrastructure personnelle de l'auteur (IPs `192.168.20.x`,
VMIDs, NAS Synology). Cette section sépare ce qui est un **prérequis générique** de ce qui doit
être **fourni par l'installateur**, pour un tiers souhaitant auto-héberger Strapontin (#975/#977).

### Prérequis génériques

- Un hyperviseur **Proxmox VE** avec un template Debian 13 disponible (`provision.sh` cible LXC)
- Un **réseau bridgé** (bridge Proxmox, VLAN si utilisé sur son réseau)
- Un **NAS** accessible en montage — voir décision ci-dessous, ce n'est pas strictement
  indispensable pour dev, mais requis pour prod avec le script actuel

### Valeurs à éditer avant de lancer `provision.sh`

Le bloc `# Paramètres` en tête du script (lignes ~19-52) regroupe toutes les valeurs propres à
une infrastructure donnée — un admin capable de monter un NAS et un bridge VLAN peut éditer ces
lignes directement, sans avoir besoin d'arguments CLI ni de variables d'environnement :

| Variable         | Rôle                                                        |
| ---------------- | ----------------------------------------------------------- |
| `IP` / `GW`      | Adresse et passerelle du LXC (dev et prod)                  |
| `BRIDGE`         | Bridge réseau Proxmox (ex. `vmbr0`)                         |
| `VLAN_TAG`       | Tag VLAN, si utilisé                                        |
| `MAC`            | Adresse MAC dédiée au LXC (réservation DHCP)                |
| `NAS_MOUNT_PATH` | Chemin de montage NAS côté host Proxmox (profil prod, #975) |

### Clés API et secrets à se procurer (#980)

| Clé                     | Où l'obtenir                                                                      | Bloquant au premier démarrage ?                                                 |
| ----------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `TICKETMASTER_API_KEY`  | [developer.ticketmaster.com](https://developer.ticketmaster.com) — compte gratuit | Non : l'app démarre, mais aucune donnée TM n'est récupérée                      |
| `RESEND_API_KEY`        | [resend.com](https://resend.com) — tier gratuit 3 000 emails/mois                 | Non : l'app démarre, mais aucun email (notifications, invitations) n'est envoyé |
| Clés VAPID (push)       | Génération locale : `node scripts/generer-vapid.mjs`                              | Non : les notifications push restent indisponibles                              |
| `RESEND_WEBHOOK_SECRET` | Dashboard Resend → Webhooks (signature Svix)                                      | Non : uniquement nécessaire pour le traitement des bounces email                |

Toutes ces clés se configurent après le premier démarrage, depuis `/admin` → Configuration
(chiffrées AES-256-GCM en base, voir section _Configuration applicative_ du CLAUDE.md du dépôt).
Aucune n'est requise par `provision.sh` lui-même.

### Montage NAS obligatoire en profil prod (#979)

**Décision actée** : le garde-fou reste bloquant. `provision.sh` échoue (`exit 1`, vérification
`mountpoint -q /mnt/backup`) si le NAS n'est pas monté en profil `prod` — c'est un prérequis dur,
pas une option. Le backup local 7 jours (`backup-local.sh`, `strapontin-backup-local.timer`)
existe indépendamment mais n'est pas considéré comme un substitut suffisant pour la sauvegarde
d'un environnement de production. Un tiers sans NAS disponible doit soit s'en procurer un, soit
éditer lui-même le script pour retirer cette vérification (non supporté officiellement).

### Chemin CI/CD pour un tiers sans Woodpecker existant (#978)

`.woodpecker/ci.yaml` est générique côté code (secrets `ssh_key`/`lxc_host` lus dynamiquement,
rien de personnel en dur) mais suppose un serveur Woodpecker déjà configuré avec un runner ayant
accès au socket Docker (Testcontainers, #940). Deux chemins possibles pour un tiers :

1. **Déploiement manuel**, sans CI du tout : `mvn -f java/pom.xml -pl web,worker -am package`
   puis `scp` + `ssh ... scripts/update.sh` (voir section _Déploiement manuel_ ci-dessous)
2. **Mise en place de son propre serveur Woodpecker** (ou équivalent CI) pour du déploiement
   automatique sur push — nécessite de configurer les secrets `ssh_key` (clé SSH vers le LXC
   prod) et `lxc_host` (IP du LXC), et de marquer le repo "trusted" (voir _Prérequis Woodpecker_
   plus bas)

## Infrastructure

| Élément       | Valeur                                                                           |
| ------------- | -------------------------------------------------------------------------------- |
| LXC           | VMID 113, `strapontin`, Debian 13, non-privilégié, `nesting=1`                   |
| IP            | `192.168.20.79` (VLAN 20)                                                        |
| Ressources    | 2 vCPU, 2 Go RAM, 20 Go disque                                                   |
| Services      | `postgresql` (18), `strapontin-web` (port 8080), `strapontin-worker` (port 8081) |
| Reverse proxy | Nginx Proxy Manager (LXC 100) → `strapontin.kwaite.fr` → `192.168.20.79:8080`    |

```mermaid
flowchart LR
    INT[Internet] --> NPM["Nginx Proxy Manager\nLXC 100\nstrapontin.kwaite.fr"]
    NPM --> WEB["strapontin-web :8080\nLXC prod 113"]
    WEB <--> WORKER["strapontin-worker :8081\nLXC prod 113"]
    WEB --> PG[(PostgreSQL 18)]
    WORKER --> PG
```

## Configuration NPM (proxy host)

Paramètres du proxy host Strapontin dans NPM :

| Option                | Valeur  | Raison                                           |
| --------------------- | ------- | ------------------------------------------------ |
| WebSocket Support     | **off** | Strapontin utilise SSE (`keep-alive`), pas de WS |
| Block Common Exploits | **off** | Redondant avec le contenu du `advanced_config`   |
| SSL forcé             | on      | Redirect 80 → 443                                |
| HTTP/2                | on      |                                                  |
| Trust Forwarded Proto | off     | NPM n'est pas derrière un autre proxy            |

Le champ **Custom Nginx Configuration** (onglet Advanced) contient la config de sécurité commune à tous les services :

```nginx
  location ~ /\.(git|env|htaccess|svn) { deny all; return 404; }

  location / {
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    limit_req zone=perip burst=300 nodelay;
    limit_req_status 429;
    proxy_http_version 1.1;
    include /etc/nginx/conf.d/include/proxy.conf;
  }
```

> **Piège NPM** : si ce contenu est collé via un outil externe qui encode les sauts de ligne en `\n` littéraux, nginx échoue au test de config. NPM supprime alors le `.conf` en rollback silencieux. Toujours coller directement dans le champ Advanced de l'interface NPM.

### Responsabilité des headers de sécurité

| Header                      | Couche | Remarque                        |
| --------------------------- | ------ | ------------------------------- |
| `Strict-Transport-Security` | NPM    | max-age=63072000, preload       |
| `X-Frame-Options`           | NPM    | DENY                            |
| `X-Content-Type-Options`    | NPM    | nosniff                         |
| `Referrer-Policy`           | NPM    | strict-origin-when-cross-origin |
| `Permissions-Policy`        | NPM    | camera, mic, geoloc désactivés  |
| `X-Robots-Tag`              | Spring | noindex, nofollow               |
| `Content-Security-Policy`   | Spring | Géré par Spring Boot            |

## Pipeline Woodpecker

Woodpecker CI tourne sur le LXC 111 (`192.168.20.88`, VLAN 20).

Pipeline Java (`.woodpecker/ci.yaml`) :

1. **`test`** — `mvn -pl core,sources,web,worker -am test` (avec Docker pour Testcontainers worker)
2. **`test-front`** — `npm ci && npm run test:unit` (Vitest, node:26-alpine, en parallèle de `test`)
3. **`build-front`** — `npm ci && npm run build` (dépend de `test-front`)
4. **`lint-front`** (v2.9.1) — `npm ci && npm run lint && npm run lint:css` (ESLint + stylelint, dépend de `build-front` — pas de `test-front` directement, voir incident RAM ci-dessous)
5. **`static-analysis`** (v2.9.1) — `mvn -pl core,sources,web,worker -am compile checkstyle:check pmd:check -DskipTests` (dépend de `test` **et** `lint-front`, `MAVEN_OPTS=-Xmx768m`)
6. **`build`** — `mvn -pl web,worker -am package -DskipTests` (dépend de `test`, `build-front`, `static-analysis`, `lint-front` — un échec d'analyse statique bloque désormais le déploiement)
7. **`backup`** — `woodpecker-backup.sh` (backup local LXC prod avant déploiement)
8. **`deploy`** — `woodpecker-deploy.sh` (scp atomique + SSH `update.sh`)

> **Incident RAM agent CI (v2.9.1, post-merge #1211)** : `lint-front`/`build-front` ajoutés initialement en parallèle (tous deux dépendant seulement de `test-front`) — deux `npm ci` concurrents sur le même workspace partagé de la pipeline (`front/node_modules`) produisaient un `ENOTEMPTY` sur `rmdir` (course, pipeline #1395). Une fois sérialisés, `static-analysis` (dépendant seulement de `test`) tournait encore en parallèle de `build-front`/`lint-front` : le cumul dépassait les 1,5 Go RAM de l'agent (LXC 111) et l'OOM killer du noyau tuait le conteneur Maven (`docker events` : `container oom`, exitCode 137, pipeline #1396). Même entièrement sérialisé après toute la chaîne front, `static-analysis` continuait à se faire tuer en ~25s : la mémoire des Testcontainers de `test` (Ryuk) n'est pas toujours libérée avant que le step suivant démarre (pipeline #1397, reproduit et confirmé directement sur l'agent). Fix final : chaîne entièrement sérialisée (`build-front` → `lint-front` → `static-analysis`, ce dernier dépendant aussi de `test`) + `MAVEN_OPTS=-Xmx768m` sur `static-analysis` pour ne plus dépendre de l'état mémoire transitoire de l'étape précédente.

```mermaid
flowchart TD
    PUSH[push main] --> TEST[test\nmvn -pl core,sources,web,worker test]
    PUSH --> TESTFRONT[test-front\nnpm ci && npm run test:unit]
    TESTFRONT --> FRONT[build-front\nnpm ci && npm run build]
    FRONT --> LINTFRONT[lint-front\neslint + stylelint]
    TEST --> ANALYSIS[static-analysis\ncheckstyle:check pmd:check\nMAVEN_OPTS=-Xmx768m]
    LINTFRONT --> ANALYSIS
    TEST --> BUILD[build\nmvn -pl web,worker package -DskipTests]
    FRONT --> BUILD
    ANALYSIS --> BUILD
    LINTFRONT --> BUILD
    BUILD --> BACKUP[backup\nwoodpecker-backup.sh]
    BACKUP --> SCP[deploy\nwoodpecker-deploy.sh\nscp JARs → *.jar.new]
    SCP --> RESTART["ssh update.sh\nmv *.jar.new → *.jar\nrestart services"]
    RESTART --> HC[healthcheck /actuator/health]
    HC -- OK --> DONE[Déploiement terminé]
    HC -- KO --> RB[Rollback *.jar.prev\nrestart]
    RB --> FAIL[Échec déploiement]
```

Secrets requis dans Woodpecker :

| Secret     | Valeur                              |
| ---------- | ----------------------------------- |
| `ssh_key`  | Clé SSH de l'agent vers le LXC prod |
| `lxc_host` | IP du LXC Java prod                 |

> La branche `main` est la branche de production active depuis le 2026-05-24. L'ancienne branche `v2` a été supprimée après fusion sur `main`.

> **Concurrence** (v2.7.0, #891) : `concurrency: limit: 1` à la racine de `.woodpecker/ci.yaml` — si deux push sur `main` se chevauchent, la seconde exécution du pipeline reste en file d'attente jusqu'à la fin de la première au lieu de lancer un second `deploy` en parallèle (risque de race condition sur `update.sh`).

## Sauvegardes — cadence indépendante du déploiement

Depuis v2.7.0 (#899), les sauvegardes ne dépendent plus uniquement du pipeline de déploiement.
`backup-local.sh` (LXC prod, rétention 7 jours) et `backup.sh` (NAS, rétention 30 jours) sont
toujours appelés par `woodpecker-backup.sh`/`woodpecker-deploy.sh` à chaque déploiement, **et**
désormais aussi par des timers systemd indépendants (`strapontin-backup-local.timer` quotidien
01h00, `strapontin-backup.timer` quotidien) — définis dans `scripts/provision.sh`, appliqués
manuellement sur prod (113) et dev (114) le 13 juillet 2026. Auparavant ces timers existaient
dans le script depuis le 1er juin mais n'avaient jamais été installés sur les LXC déjà
provisionnés : un incident sans déploiement pendant plusieurs jours (ex. 05-08 juillet, 3 jours)
gelait aussi bien la fréquence des sauvegardes que la purge de rétention.

## Workflow Git

```
git checkout main
git checkout -b feature/nom
     ↓
  développement + validation locale (LXC dev 114)
     ↓
  git push feature/nom
     ↓
  PR feature/xxx → main  ← review + merge
     ↓
  main (prod active)     ← Woodpecker déploie sur LXC 113 prod
```

Ne jamais pousser directement sur `main` — Woodpecker déclenche le déploiement prod automatiquement.

> **Prérequis Woodpecker** : le repo doit être marqué "trusted" dans les paramètres Woodpecker (Settings → repo → Trusted) pour que les volumes Maven (cache `.m2`) soient autorisés.

**Webhook Codeberg (vérifié 19/07/2026)** : seul l'événement **Soumission** (push) doit être coché dans les réglages du webhook Codeberg → Woodpecker (Settings → Webhooks) — `.woodpecker/ci.yaml` ne déclenche des étapes que sur `event: push, branch: main`. Les autres événements (Création, Publication/release, tout le bloc Demande d'ajout) peuvent être décochés sans impact : Woodpecker ignore silencieusement tout événement qui ne matche aucune étape, et les garder cochés n'apporte qu'un risque de pipeline fantôme visible (`status: error`) si Codeberg a un incident réseau pile au moment de cet événement inutile (constaté une fois avec "Publication" lors de la création d'une release, sans impact fonctionnel réel).

## Build Java

```bash
# Build complet (depuis la racine du repo)
mvn -f java/pom.xml -pl web,worker -am package
# → java/web/target/web-2.0.0-SNAPSHOT.jar
# → java/worker/target/worker-2.0.0-SNAPSHOT.jar
```

## Déploiement manuel (Mac → LXC dev)

```bash
scp java/web/target/web-2.x.x-SNAPSHOT.jar root@192.168.20.78:/opt/strapontin/web.jar.new
scp java/worker/target/worker-2.x.x-SNAPSHOT.jar root@192.168.20.78:/opt/strapontin/worker.jar.new
ssh root@192.168.20.78 "/opt/strapontin/scripts/update.sh"
```

`update.sh` effectue le `mv` atomique, sauvegarde les JARs précédents en `.prev`, redémarre les services, vérifie `/actuator/health` et restaure `.prev` automatiquement en cas d'échec.

## Services systemd

Les services sur le LXC dev (114) et prod (113) s'appellent :

- `strapontin-web` — Spring Boot port 8080
- `strapontin-worker` — Spring Boot + Quartz port 8081

```bash
journalctl -fu strapontin-web
journalctl -fu strapontin-worker
systemctl restart strapontin-web strapontin-worker
```

**`strapontin-worker.service` — arrêt gracieux des jobs Quartz (v2.7.0, #886)** : `TimeoutStopSec=90` (défini dans `scripts/provision.sh`) laisse le temps à `spring.quartz.wait-for-jobs-to-complete-on-shutdown=true` (`application.properties`) de terminer un cycle `fetch:*` en cours plutôt que de le tuer silencieusement (`RAMJobStore` ne persiste aucun trigger, aucune trace dans `fetch_jobs_historique` sinon). Couplé à `spring.lifecycle.timeout-per-shutdown-phase=80s` (10s de marge sous `TimeoutStopSec` avant le SIGKILL systemd) et au timeout HTTP borné de `TicketmasterSource`/`EventimSource` (connexion 10s/lecture 30s, #887) — sans ce dernier, l'attente pourrait pendre indéfiniment sur un hoquet réseau. ⚠️ Ces valeurs ne s'appliquent qu'à un nouveau provisionnement (`provision.sh`) : un LXC déjà déployé (dev ou prod) nécessite une modification manuelle du fichier `.service` existant + `systemctl daemon-reload` pour en bénéficier.

**PostgreSQL — `statement_timeout`/`idle_in_transaction_session_timeout` (30s, juillet 2026)** : protection contre une transaction bloquante qui épuiserait le pool HikariCP (cf. incident v2.6.3). Ajoutés à `scripts/provision.sh` (paramètres PostgreSQL de contexte `user` — un simple `systemctl reload postgresql` suffit, pas de restart nécessaire) et appliqués manuellement sur les LXC dev et prod déjà provisionnés. Le tuning mémoire historique (`shared_buffers`/`work_mem`/`effective_cache_size`, #705) n'a en réalité jamais pris effet sur ces deux instances (valeurs par défaut PostgreSQL) — sans impact mesurable vu le volume de données (~16 Mo, cf. Roadmap).

## Page de maintenance (NPM)

Fichier `scripts/maintenance.html` — page statique servie par NPM lors d'un redémarrage ou déploiement. Se recharge automatiquement toutes les 5 secondes via `fetch('/')` jusqu'au retour du service.

**Déploiement du fichier (une seule fois) :**

```bash
# Depuis le host Proxmox
pct exec 100 -- mkdir -p /data/maintenance
pct push 100 scripts/maintenance.html /data/maintenance/maintenance.html
```

**Configuration nginx (via SQLite NPM) :**

NPM stocke la configuration des proxy hosts dans `/data/database.sqlite`. La config du proxy Strapontin (id=26) doit contenir en tête de son `advanced_config` :

```nginx
error_page 502 503 /maintenance.html;
location = /maintenance.html {
    root /data/maintenance;
    internal;
}
```

Ces directives précèdent le `error_page 500 502 503 504 @http_cat` du `server_proxy.conf` global — nginx applique la première déclaration correspondante dans le même bloc `server`.

Pour mettre à jour la SQLite sans passer par l'UI NPM :

```bash
pct exec 100 -- sqlite3 /data/database.sqlite \
  "UPDATE proxy_host SET advanced_config = 'error_page 502 503 /maintenance.html;
location = /maintenance.html {
    root /data/maintenance;
    internal;
}

' || advanced_config WHERE id = 26"
# Puis recharger nginx :
pct exec 100 -- nginx -s reload
```

> **Piège NPM** : toute sauvegarde d'un proxy host via l'UI ou l'API régénère le `.conf` depuis la SQLite — la modification directe du `.conf` serait écrasée. Toujours mettre à jour la SQLite.

La page s'affiche automatiquement quand l'upstream (`192.168.20.79:8080`) est injoignable.

**Mise à jour du fichier après modification dans le repo** : réexécuter le `pct push` ci-dessus écrase la copie sur le LXC 100 (aucun rechargement nginx nécessaire, le fichier est servi statiquement).

```bash
pct push 100 scripts/maintenance.html /data/maintenance/maintenance.html
```

> **Couverture** : seuls les codes **502** et **503** déclenchent la page de maintenance (upstream down / en cours de redémarrage). Un **504** (timeout upstream) n'est pas couvert et retombe sur le `@http_cat` global.

## Prérequis réseau (une seule fois)

### Réservation DHCP

| Champ   | Valeur                |
| ------- | --------------------- |
| MAC     | `02:00:00:00:00:13`   |
| IP      | `192.168.20.79`       |
| Masque  | `255.255.255.0` (/24) |
| Gateway | `192.168.20.1`        |

### Création du proxy host dans NPM

1. Ouvrir NPM (LXC 100) → **Proxy Hosts → Add Proxy Host**
2. Onglet **Details** :
   - Domain Names : `strapontin.kwaite.fr`
   - Forward Hostname/IP : `192.168.20.79`
   - Forward Port : `8080`
   - WebSocket Support : **off**
3. Onglet **SSL** → SSL Certificate Let's Encrypt, Force SSL on, HTTP/2 on
4. Onglet **Advanced** → coller la config nginx

## Variables d'environnement — `java/web/.env`

```
DATABASE_URL=jdbc:postgresql://localhost/strapontin
APP_CONFIG_SECRET=<clé AES-256-GCM de 64 hex chars>
BACKUP_INTERNAL_SECRET=<secret partagé pour /api/interne/backup-statut>
```

`APP_CONFIG_SECRET` est généré automatiquement par `provision.sh` lors d'une primo-MEP si la valeur est laissée vide. La valeur générée est affichée dans la console et doit être archivée : toute perte rend illisibles toutes les entrées `app_config` chiffrées.

`BACKUP_INTERNAL_SECRET` (depuis v2.2.2) protège l'endpoint `POST /api/interne/backup-statut` : `backup-local.sh` le lit dans ce même `.env` et le présente via `Authorization: Bearer`. Si la variable est absente, l'endpoint répond `403` et les notifications de backup ne sont pas enregistrées.

Les clés applicatives (TM, Resend, VAPID) se configurent depuis `/admin` → Configuration. Elles sont stockées dans `app_config` chiffrée AES-256-GCM.
