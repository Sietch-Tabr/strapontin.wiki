# Déploiement

## Infrastructure

| Élément       | Valeur                                                                        |
| ------------- | ----------------------------------------------------------------------------- |
| LXC           | VMID 113, `strapontin`, Debian 13, non-privilégié, `nesting=1`                |
| IP            | `192.168.20.79` (VLAN 20)                                                     |
| Ressources    | 2 vCPU, 2 Go RAM, 20 Go disque                                                |
| Services      | `postgresql` (18), `redis` (8), `strapontin-web`, `strapontin-worker`         |
| Reverse proxy | Nginx Proxy Manager (LXC 100) → `strapontin.kwaite.fr` → `192.168.20.79:3000` |

## Configuration NPM (proxy host 26)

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
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    limit_req zone=perip burst=300 nodelay;
    limit_req_status 429;
    proxy_http_version 1.1;
    include /etc/nginx/conf.d/include/proxy.conf;
  }
```

> **Piège NPM** : si ce contenu est collé via un outil externe qui encode les sauts de ligne en `\n` littéraux (deux caractères `\` et `n`), nginx échoue au test de config avec `unknown directive "\n\n"`. NPM supprime alors le `.conf` en rollback silencieux — le site devient inaccessible sans message d'erreur visible dans les logs NPM. Toujours coller directement dans le champ Advanced de l'interface NPM.

### Régénération forcée du conf (en cas de `.conf` manquant)

Si `26.conf` est absent après un échec NPM :

```bash
# Vérifier l'erreur stockée en DB
pct exec 100 -- sqlite3 /data/database.sqlite "SELECT meta FROM proxy_host WHERE id=26;"

# Corriger advanced_config si besoin, puis régénérer via le script
pct push 100 /tmp/regenerate.mjs /tmp/regenerate.mjs
pct exec 100 -- node /tmp/regenerate.mjs
```

Contenu de `/tmp/regenerate.mjs` :

```javascript
process.chdir("/app");
process.env.NODE_ENV = "production";
const { default: internalNginx } = await import("/app/internal/nginx.js");
const { default: proxyHostModel } = await import("/app/models/proxy_host.js");
const host = await proxyHostModel
  .query()
  .where("id", 26)
  .withGraphFetched("[certificate]")
  .first();
await internalNginx.configure(proxyHostModel, "proxy_host", host);
process.exit(0);
```

## Pipeline Woodpecker

Woodpecker CI tourne sur le LXC 111 (`192.168.20.88`, VLAN 20). Il déploie **uniquement sur push vers `main`**.

Deux steps :

1. **`typecheck`** (image `node:22-alpine`) — vérifie la compilation avant le deploy :
   - `svelte-check` sur `@strapontin/web`
   - `tsc --noEmit` sur `@strapontin/worker`
   - Crée un `.env` stub pour que `svelte-kit sync` génère les types `$env/static/*`
2. **`deploy`** (image `alpine`, `depends_on: [typecheck]`) — SSH vers le LXC prod, exécute `update.sh`

Le deploy ne se déclenche pas si le typecheck échoue.

```yaml
steps:
  - name: typecheck
    image: node:22-alpine
    commands:
      - corepack enable
      - pnpm install --frozen-lockfile
      - printf 'DATABASE_URL=x\nBETTER_AUTH_SECRET=x\n...\n' > .env
      - pnpm --filter @strapontin/web run check
      - pnpm --filter @strapontin/worker exec tsc --noEmit
    when:
      - event: push
        branch: main

  - name: deploy
    image: alpine
    depends_on: [typecheck]
    commands:
      - apk add openssh-client
      - echo "$$SSH_KEY" > /tmp/key && chmod 600 /tmp/key
      - ssh -i /tmp/key -o StrictHostKeyChecking=no root@$$LXC_HOST "/opt/strapontin/scripts/update.sh"
    when:
      - event: push
        branch: main
```

Secrets Woodpecker : `ssh_key` (clé privée dédiée), `lxc_host` = `192.168.20.79`.

### Cache pnpm persistant

Les steps `test` et `typecheck` montent un volume Docker pour éviter de retélécharger les packages à chaque build. Le store pnpm (~224 packages) est conservé entre les pipelines sur le LXC 111.

**Répertoire sur LXC 111 :** `/var/cache/pnpm-store` (permissions 777, accessible à l'utilisateur root du container Docker)

**Configuration dans `.woodpecker.yaml`** :

```yaml
environment:
  PNPM_STORE_DIR: /root/.local/share/pnpm/store
backend_options:
  docker:
    volumes:
      - /var/cache/pnpm-store:/root/.local/share/pnpm/store:rw
```

La variable `PNPM_STORE_DIR` force pnpm à utiliser un chemin fixe à l'intérieur du container, ce qui permet de le faire correspondre au bind mount.

**Création du répertoire (une seule fois depuis le host Proxmox) :**

```bash
ssh root@192.168.1.99 "pct exec 111 -- bash -c 'mkdir -p /var/cache/pnpm-store && chmod 777 /var/cache/pnpm-store'"
```

## Workflow Git

```
git checkout -b feature/nom
     ↓
  développement + validation locale
     ↓
  git push feature/nom    ← Woodpecker ignore les branches feature
     ↓
  PR feature/xxx → main   ← review + merge
     ↓
  push main               ← Woodpecker déclenche update.sh
```

Ne jamais committer directement sur `main`.

## update.sh — ordre strict

1. `backup.sh` — jamais d'update sans backup préalable
2. `git fetch origin && git reset --hard origin/main` — mémorise `PREV_COMMIT` au préalable
3. `pnpm install`
4. `set -a; source .env; set +a && pnpm build`
5. `drizzle-kit migrate`
6. `systemctl restart strapontin-web strapontin-worker`
7. Health check : `curl -f http://localhost:3000/health` (10 retries × 3s)

Si le health check expire, `update.sh` déclenche un **rollback automatique** :

- `git reset --hard $PREV_COMMIT`
- rebuild + restart avec l'ancienne version
- log `ERREUR CRITIQUE` si le rollback lui-même échoue (intervention manuelle requise)

## Page de maintenance (NPM)

Fichier `scripts/maintenance.html` — page statique à charger dans Nginx Proxy Manager.

**Configuration dans NPM :**

1. Aller dans **Settings → Custom Error Pages**
2. Uploader `maintenance.html` pour les codes `502`, `503` et `504`

La page s'affiche automatiquement quand l'upstream (`192.168.20.79:3000`) est injoignable — pendant un déploiement qui tourne mal ou lors d'un crash applicatif. Aucun service supplémentaire sur le LXC n'est nécessaire.

## Prérequis réseau (une seule fois)

### Réservation DHCP

Le LXC est créé avec la MAC fixe `02:00:00:00:00:13`. Configurer une réservation statique sur le serveur DHCP du VLAN 20 pour que cette MAC reçoive toujours `192.168.20.79` :

| Champ   | Valeur                |
| ------- | --------------------- |
| MAC     | `02:00:00:00:00:13`   |
| IP      | `192.168.20.79`       |
| Masque  | `255.255.255.0` (/24) |
| Gateway | `192.168.20.1`        |

Sans cette réservation, le LXC tombera sur une IP dynamique au prochain redémarrage et ne sera plus joignable via NPM ni par Woodpecker.

### Création du proxy host dans NPM

Si le proxy host n'existe pas encore (nouvelle installation) :

1. Ouvrir NPM (LXC 100) → **Proxy Hosts → Add Proxy Host**
2. Onglet **Details** :
   - Domain Names : `strapontin.kwaite.fr`
   - Forward Hostname/IP : `192.168.20.79`
   - Forward Port : `3000`
   - WebSocket Support : **off**
   - Block Common Exploits : **off**
3. Onglet **SSL** :
   - SSL Certificate : sélectionner ou demander un certificat Let's Encrypt
   - Force SSL : **on**
   - HTTP/2 Support : **on**
4. Onglet **Advanced** → coller la config nginx (voir section "Configuration NPM" ci-dessus)

> **Piège** : coller la config via un outil externe encode parfois les sauts de ligne en `\n` littéraux → nginx échoue silencieusement. Toujours coller directement dans le champ Advanced de l'interface NPM.

## Premier déploiement

```bash
# 1. Depuis le Mac — pousser les scripts vers le host Proxmox
ssh root@192.168.1.99 "mkdir -p /opt/strapontin/scripts"
scp scripts/provision-lxc.sh scripts/deploy.sh root@192.168.1.99:/opt/strapontin/scripts/

# 2. Depuis le host Proxmox — créer et provisionner le LXC
ssh root@192.168.1.99 "bash /opt/strapontin/scripts/provision-lxc.sh"

# 3. Depuis le LXC (après provisioning) — premier déploiement
bash /opt/strapontin/scripts/deploy.sh   # clone + build + migrations + démarrage services
```

## Configuration CI/CD (une seule fois)

```bash
# 1. Générer la clé SSH dédiée Woodpecker
ssh-keygen -t ed25519 -C "woodpecker-strapontin" -f ~/.ssh/woodpecker_strapontin -N ""

# 2. Autoriser la clé sur le LXC strapontin
cat ~/.ssh/woodpecker_strapontin.pub | ssh root@192.168.1.99 \
  "pct exec 113 -- bash -c 'mkdir -p /root/.ssh && cat >> /root/.ssh/authorized_keys'"
```

Ensuite dans Woodpecker (http://LXC-111) : activer le repo, ajouter les secrets `ssh_key` et `lxc_host`.
