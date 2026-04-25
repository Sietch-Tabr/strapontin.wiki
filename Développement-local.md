# Développement local

## Environnement

Le développement se fait sur un LXC dédié (VMID 114, `192.168.20.78`, VLAN 20).
Stack : PostgreSQL 18, Redis 8, Node 22, pnpm — même stack que prod.

Le LXC ne démarre pas automatiquement. Le démarrer et l'arrêter selon le besoin depuis le host Proxmox :

```bash
# Depuis le host Proxmox (192.168.1.99)
pct start 114
pct stop 114
```

## Connexion

```bash
ssh root@192.168.20.78
```

## Lancer le dev server

Le worker et le serveur web doivent tourner dans deux terminaux SSH séparés :

```bash
# Terminal 1 — SvelteKit HMR (port 3000)
cd /opt/strapontin && pnpm dev

# Terminal 2 — BullMQ worker
cd /opt/strapontin && pnpm worker:dev
```

L'application est accessible sur `http://192.168.20.78:3000`.

## Variables d'environnement

Le fichier `.env` sur le LXC contient uniquement les variables d'infrastructure :

| Variable             | Description                                                  |
| -------------------- | ------------------------------------------------------------ |
| `DATABASE_URL`       | `postgresql://strapontin:password@localhost:5432/strapontin` |
| `REDIS_URL`          | `redis://localhost:6379`                                     |
| `BETTER_AUTH_SECRET` | Secret généré lors du provisioning                           |
| `PUBLIC_BASE_URL`    | `http://192.168.20.78:3000`                                  |

Les clés applicatives (Ticketmaster, Resend, VAPID) se configurent depuis `/admin` → Configuration après le premier `/setup`.

## Provisioning (première fois)

```bash
# Depuis le host Proxmox
bash /opt/strapontin-scripts/provision-lxc-dev.sh
# ou depuis le Mac :
ssh root@192.168.1.99 "bash -s" < scripts/provision-lxc-dev.sh
```

Le script demande interactivement la clé SSH publique du Mac pour configurer l'accès.

## Migrations

```bash
# Générer une migration après modification du schéma
pnpm --filter @strapontin/core db:generate

# Appliquer les migrations en attente
pnpm --filter @strapontin/core db:migrate
```

## Tests

```bash
# Tous les packages (core + sources + worker)
pnpm -r test

# Par package
pnpm --filter @strapontin/core test
pnpm --filter @strapontin/sources test
pnpm --filter @strapontin/worker test

# Mode watch
pnpm --filter @strapontin/sources test:watch
```

Les tests du worker mockent la connexion DB — aucune base PostgreSQL requise.

Les tests tournent aussi automatiquement dans Woodpecker sur chaque push (toutes branches).

## Premier compte

En environnement vierge, accéder à `/setup` pour créer le premier compte admin (accessible uniquement si aucun utilisateur en base).
