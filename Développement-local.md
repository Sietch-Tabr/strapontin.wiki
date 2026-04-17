# Développement local

## Prérequis

- Node.js (version compatible SvelteKit)
- pnpm
- PostgreSQL 18 (installé via Homebrew sur Mac)
- Redis 8 (installé via Homebrew sur Mac)

## Installation

```bash
git clone https://codeberg.org/Kwaite/strapontin.git
cd strapontin
pnpm install
```

## Variables d'environnement

Copier `.env.example` en `.env.local` (prioritaire sur `.env`) et renseigner les valeurs :

```bash
cp .env.example .env.local
```

| Variable               | Description                                                  |
| ---------------------- | ------------------------------------------------------------ |
| `TICKETMASTER_API_KEY` | Clé API Ticketmaster Discovery v2                            |
| `BANDSINTOWN_APP_ID`   | Identifiant app Bandsintown                                  |
| `DATABASE_URL`         | `postgresql://strapontin:password@localhost:5432/strapontin` |
| `REDIS_URL`            | `redis://localhost:6379`                                     |
| `BETTER_AUTH_SECRET`   | Secret aléatoire pour Better-Auth                            |
| `RESEND_API_KEY`       | Clé API Resend (notifications email)                         |
| `PUBLIC_BASE_URL`      | `http://localhost:3000` en dev                               |

## Lancer le dev server

Le worker et le serveur web doivent tourner dans deux terminaux séparés :

```bash
# Terminal 1 — SvelteKit (HMR, port 3000)
pnpm dev

# Terminal 2 — BullMQ worker
pnpm worker:dev
```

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

# Mode watch (développement)
pnpm --filter @strapontin/sources test:watch
```

Les tests du worker mockent automatiquement la connexion DB — aucune base PostgreSQL requise pour les lancer.

## Accès réseau local

Le dev server est accessible depuis le réseau local via WireGuard (`http://192.168.100.3:3000`), utile pour tester sur mobile ou valider le SSR sans déployer.

## Premier compte

En environnement vierge, aucune page d'inscription n'est disponible. Accéder à `/setup` pour créer le premier compte admin (accessible uniquement si aucun utilisateur en base).
