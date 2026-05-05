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

### Responsabilité des headers de sécurité

| Header                         | Couche    | Remarque                                               |
| ------------------------------ | --------- | ------------------------------------------------------ |
| `Strict-Transport-Security`    | NPM       | max-age=63072000, preload                              |
| `X-Frame-Options`              | NPM       | SAMEORIGIN                                             |
| `X-Content-Type-Options`       | NPM       | nosniff                                                |
| `Referrer-Policy`              | NPM       | no-referrer-when-downgrade                             |
| `Permissions-Policy`           | NPM       | camera, mic, geoloc désactivés                         |
| `Content-Security-Policy`      | SvelteKit | mode nonce via `svelte.config.js` — spécifique à l'app |
| `X-Robots-Tag`                 | SvelteKit | noindex, nofollow — spécifique à l'app                 |
| `Cross-Origin-Opener-Policy`   | SvelteKit | same-origin — non géré par NPM                         |
| `Cross-Origin-Resource-Policy` | SvelteKit | same-origin — non géré par NPM                         |

SvelteKit ne pose **pas** les 5 premiers headers (NPM les gère pour tous les services). Le CSP est géré par SvelteKit avec `mode: "nonce"` : un nonce par requête est injecté dans les balises `<script>` — `script-src` n'a pas de `'unsafe-inline'`. `style-src` conserve `'unsafe-inline'` (styles scoped Svelte, comportement interne attendu).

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

Trois steps :

1. **`test`** (image `node:24`) — lance `pnpm -r test`
2. **`typecheck`** (image `node:24`) — vérifie la compilation avant le deploy :
   - `svelte-check` sur `@strapontin/web`
   - `tsc --noEmit` sur `@strapontin/worker`
   - Crée un `.env` stub (dont `PUBLIC_BASE_URL=http://localhost`) pour la génération des types
3. **`deploy`** (image `alpine`, `depends_on: [typecheck, test]`) — SSH vers le LXC prod, exécute `update.sh`

Images **Debian** (`node:24`, pas Alpine) — Alpine causait des incompatibilités avec le postinstall d'esbuild.

Le deploy ne se déclenche pas si le typecheck ou les tests échouent.

Voir `.woodpecker.yaml` pour le YAML complet.

**Secrets Woodpecker** :

- `ssh_key` : clé privée générée par `provision.sh --env prod` (affichée dans le résumé de fin)
- `lxc_host` : IP du LXC prod (également affichée dans le résumé de fin)

> **Recréation du LXC** : `provision.sh` génère une nouvelle paire de clés à chaque provisioning. Mettre à jour `ssh_key` dans Woodpecker avec la nouvelle clé privée.

### Piège pnpm store en CI

Les steps CI passent `--store-dir ./.pnpm-store` en flag CLI — le store est dans le workspace, partagé entre les steps du même run. `PNPM_STORE_DIR` (env var) n'est pas fiable sur pnpm@10.

`typecheck` a `depends_on: [test]` : sans cette sérialisation, les deux steps lancent `pnpm install` en parallèle sur le même store, ce qui cause une race condition ENOENT (fichier marqué présent dans l'index du store mais pas encore écrit sur disque).

`package-import-method=copy` est absent du `.npmrc` — il causait la même race condition et n'est plus nécessaire avec un store sur filesystem réel.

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
7. Health check : `curl -f http://localhost:3000/health` (10 retries × 3s) — vérifie PostgreSQL **et** Redis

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
scp scripts/provision.sh scripts/deploy.sh root@192.168.1.99:/opt/strapontin/scripts/

# 2. Depuis le host Proxmox — créer et provisionner le LXC
ssh root@192.168.1.99 "bash /opt/strapontin/scripts/provision.sh --env prod"
# Pour le LXC dev :
ssh root@192.168.1.99 "bash /opt/strapontin/scripts/provision.sh --env dev"

# 3. Depuis le LXC prod (après provisioning) — premier déploiement
bash /opt/strapontin/scripts/deploy.sh   # clone + build + migrations + démarrage services
# Note : le dev est entièrement provisionné par provision.sh --env dev (pas de deploy.sh séparé)
```

Le script `provision.sh` génère un `.env` minimal (`DATABASE_URL`, `REDIS_URL`, `BETTER_AUTH_SECRET`). L'URL publique (`PUBLIC_BASE_URL`) est saisie lors du setup dans l'IHM (`/setup`) — le champ est pré-rempli avec l'origin de l'URL visitée — et stockée dans `app_config`.

## Configuration CI/CD (une seule fois)

La clé SSH Woodpecker est **générée automatiquement par `provision.sh --env prod`** — aucune commande manuelle requise.

À la fin du provisioning, le résumé affiche :

```
  Mettre à jour les secrets Woodpecker :
    lxc_host = 192.168.20.79
    ssh_key  = clé privée ci-dessous

-----BEGIN OPENSSH PRIVATE KEY-----
...
-----END OPENSSH PRIVATE KEY-----
```

Dans Woodpecker (`http://192.168.20.88`) : activer le repo, puis mettre à jour les secrets `ssh_key` (coller la clé privée affichée) et `lxc_host` (IP affichée).
