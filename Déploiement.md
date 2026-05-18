# Déploiement

## Infrastructure

| Élément       | Valeur                                                                                     |
| ------------- | ------------------------------------------------------------------------------------------ |
| LXC           | VMID 113, `strapontin`, Debian 13, non-privilégié, `nesting=1`                             |
| IP            | `192.168.20.79` (VLAN 20)                                                                  |
| Ressources    | 2 vCPU, 2 Go RAM, 20 Go disque                                                             |
| Services      | `postgresql` (18), `strapontin-web` (port 8080), `strapontin-worker` (port 8081) |
| Reverse proxy | Nginx Proxy Manager (LXC 100) → `strapontin.kwaite.fr` → `192.168.20.79:8080`              |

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

Pipeline v2 Java (`.woodpecker.yaml`) :

1. **`test`** — `mvn -pl core,sources test` (toutes branches)
2. **`build`** — `mvn -pl web,worker -am package -DskipTests` (toutes branches)
3. **`deploy`** — scp JARs + SSH `update.sh` (sur push `v2` uniquement)

Secrets requis dans Woodpecker :

| Secret          | Valeur                              |
| --------------- | ----------------------------------- |
| `ssh_key`       | Clé SSH de l'agent vers le LXC prod |
| `lxc_java_host` | IP du LXC Java prod                 |

> La branche `main` correspond à la v1 Node.js encore en production. Woodpecker ne déploie plus sur `main` depuis la migration du pipeline. Le pipeline `main` → prod v1 est remplacé lors de la bascule blue-green (Phase 9).

## Workflow Git (v2)

```
git checkout v2
git checkout -b feature/nom
     ↓
  développement + validation locale (LXC dev 114)
     ↓
  git push feature/nom
     ↓
  PR feature/xxx → v2   ← review + merge
     ↓
  v2 → main            ← uniquement Phase 9, au jour J
```

Ne jamais pousser directement sur `main` — Woodpecker déclenche le déploiement prod automatiquement.

## Build Java

```bash
# Build complet (depuis la racine du repo)
mvn -f java/pom.xml -pl web -am package -DskipTests
# → java/web/target/web-2.0.0-SNAPSHOT.jar

# Build worker
mvn -f java/pom.xml -pl worker -am package -DskipTests
# → java/worker/target/worker-2.0.0-SNAPSHOT.jar
```

## Déploiement manuel (Mac → LXC dev 114)

> Le LXC dev 114 a été provisionné historiquement avec `APP_DIR=/opt/strapontin-java`. Les LXC greenfield (115, futur prod) utilisent `/opt/strapontin`.

```bash
# LXC dev 114 (APP_DIR historique /opt/strapontin-java)
scp java/web/target/web-2.0.0-SNAPSHOT.jar root@192.168.20.78:/opt/strapontin-java/web.jar
scp java/worker/target/worker-2.0.0-SNAPSHOT.jar root@192.168.20.78:/opt/strapontin-java/worker.jar
ssh root@192.168.20.78 "/opt/strapontin-java/update.sh"
```

`update.sh` redémarre les services et attend le healthcheck `/actuator/health`.

## Services systemd

Les services sur le LXC dev (114) et prod (113) s'appellent :

- `strapontin-web` — Spring Boot port 8080
- `strapontin-worker` — Spring Boot + Quartz port 8081

```bash
journalctl -fu strapontin-web
journalctl -fu strapontin-worker
systemctl restart strapontin-web strapontin-worker
```

## Page de maintenance (NPM)

Fichier `scripts/maintenance.html` — page statique à charger dans Nginx Proxy Manager.

**Configuration dans NPM :**

1. Aller dans **Settings → Custom Error Pages**
2. Uploader `maintenance.html` pour les codes `502`, `503` et `504`

La page s'affiche automatiquement quand l'upstream (`192.168.20.79:8080`) est injoignable.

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
DATABASE_URL=jdbc:postgresql://localhost/strapontin_v2
APP_CONFIG_SECRET=<valeur de BETTER_AUTH_SECRET LXC 113>
```

Les clés applicatives (TM, Resend, VAPID) se configurent depuis `/admin` → Configuration. Elles sont stockées dans `app_config` chiffrée AES-256-GCM.
