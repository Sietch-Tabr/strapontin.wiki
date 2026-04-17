# Déploiement

## Infrastructure

| Élément       | Valeur                                                                |
| ------------- | --------------------------------------------------------------------- |
| LXC           | VMID 113, `strapontin`, Debian 13                                     |
| IP            | `192.168.20.79` (VLAN 20)                                             |
| Ressources    | 2 vCPU, 2 Go RAM, 20 Go disque                                        |
| Services      | `postgresql` (18), `redis` (8), `strapontin-web`, `strapontin-worker` |
| Reverse proxy | Nginx Proxy Manager → `strapontin.kwaite.fr` → `192.168.20.79:3000`   |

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

## Premier déploiement

```bash
# Depuis le host Proxmox
bash scripts/provision-lxc.sh   # création + provisioning LXC (idempotent)

# Depuis le LXC (après provisioning)
bash scripts/deploy.sh          # clone + build + migrations + démarrage services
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
