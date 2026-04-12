# Authentification

## Modèle

- **Email / password uniquement** — pas de OAuth, pas de magic link
- **Invite-only** — pas de page d'inscription publique
- **Rôles** : `user` | `admin`

## Flux — premier compte

Accessible uniquement si aucun utilisateur n'existe en base :

1. Accéder à `/setup`
2. Renseigner email + mot de passe
3. Le compte est créé avec `role=admin`
4. `/setup` redirige vers `/login` si un utilisateur existe déjà

## Flux — création de compte par l'admin

1. L'admin se connecte et accède à `/admin`
2. Il saisit l'email du nouvel utilisateur
3. Un mot de passe temporaire est généré et affiché une seule fois
4. L'admin transmet les identifiants à l'utilisateur hors-bande
5. L'utilisateur se connecte et peut changer son mot de passe dans `/parametres`

## Routes protégées

Toutes les routes sous `/(app)/` sont protégées par le layout d'authentification SvelteKit. Les routes publiques sont `/login`, `/setup` et `/health`.

## Configuration Better-Auth

La variable `BETTER_AUTH_SECRET` dans `.env` doit être un secret aléatoire fort. Better-Auth s'initialise au démarrage du serveur — `.env` doit être sourcé avant le build (`set -a; source .env; set +a && pnpm build`).
