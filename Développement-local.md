# Développement local

## Environnement

Le développement se fait sur un LXC dédié (VMID 114, `192.168.20.78`, VLAN 20).
Stack : PostgreSQL 18, Redis 8, Node 24, pnpm — même stack que prod.

Le LXC ne démarre pas automatiquement. Le démarrer et l'arrêter selon le besoin depuis le host Proxmox :

```bash
# Depuis le host Proxmox (192.168.1.99)
pct start 114
pct stop 114
```

## Accès

```bash
ssh root@192.168.20.78
```

Application : `http://192.168.20.78:3000`

## Démarrage automatique

Les services `strapontin-dev-web` (`pnpm dev`, port 3000) et `strapontin-dev-worker` (`pnpm worker:dev`) démarrent automatiquement au lancement du LXC. Aucune action manuelle requise.

```bash
# Logs en direct
journalctl -fu strapontin-dev-web
journalctl -fu strapontin-dev-worker

# Redémarrer après git pull + pnpm install
systemctl restart strapontin-dev-web strapontin-dev-worker

# État des services
systemctl status strapontin-dev-web strapontin-dev-worker
```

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
# Depuis le Mac — pousser le script vers Proxmox puis l'exécuter
scp scripts/provision.sh root@192.168.1.99:/opt/strapontin/scripts/
ssh root@192.168.1.99 "bash /opt/strapontin/scripts/provision.sh --env dev"
```

Le script demande interactivement :

1. La clé SSH publique du Mac (contenu de `~/.ssh/id_*.pub`)
2. La clé deploy Codeberg (générée par le script, à ajouter dans Codeberg → Settings → Deploy Keys)

À la fin, l'application est opérationnelle et accessible sur `http://192.168.20.78:3000`.

## Mettre à jour le code

Le script `scripts/update-dev.sh` déploie la branche courante du dépôt local sur le LXC dev. À exécuter depuis la racine du dépôt sur le Mac :

```bash
bash scripts/update-dev.sh
```

Le script fetch origin, checkout la branche locale, installe les dépendances, redémarre les services et vérifie le healthcheck.

## Migrations

```bash
# Générer une migration après modification du schéma
pnpm --filter @strapontin/core db:generate

# Appliquer les migrations en attente
pnpm --filter @strapontin/core db:migrate
```

## Tests

### Tests unitaires (Vitest — aucune dépendance externe)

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

Les tests tournent aussi automatiquement dans Woodpecker sur chaque push (toutes branches).

### Tests fonctionnels SvelteKit (Vitest — sans navigateur)

Tests des `load` et `actions` de `+page.server.ts` avec mocks Drizzle. Aucune base PostgreSQL requise.

```bash
pnpm --filter web test:fonctionnel
```

### Tests d'intégration worker (Vitest — PostgreSQL + Redis réels)

Ces tests s'exécutent contre une base `strapontin_test` sur le LXC dev. Un tunnel SSH est requis :

```bash
# Ouvrir le tunnel (dans un terminal séparé)
ssh -L 15432:127.0.0.1:5432 -L 16379:127.0.0.1:6379 root@192.168.20.78

# Lancer les tests
pnpm --filter worker test:integration
```

Le tunnel peut aussi être ouvert automatiquement par le global-setup si les ports ne sont pas accessibles.

### Tests E2E Playwright (Chromium — app déployée sur LXC dev)

Tests de bout en bout sur l'app déployée. Le LXC dev doit être démarré.

```bash
E2E_BASE_URL=http://192.168.20.78:3000 pnpm --filter web test:e2e
```

Le global-setup crée automatiquement la session E2E (`e2e@test.local` / `E2e-Test-2026!!`). Si le compte n'existe pas, il est créé au premier lancement.

> Note : Better Auth exige le header `Origin` pour accepter les requêtes depuis Node.js — déjà géré dans le global-setup.

## Premier compte

En environnement vierge, accéder à `/setup` pour créer le premier compte admin (accessible uniquement si aucun utilisateur en base).

## Détruire et reprovisioner

```bash
ssh root@192.168.1.99 "pct set 114 --protection 0 && pct stop 114 && pct destroy 114"
# Puis relancer le provisioning
scp scripts/provision.sh root@192.168.1.99:/opt/strapontin/scripts/
ssh root@192.168.1.99 "bash /opt/strapontin/scripts/provision.sh --env dev"
```
