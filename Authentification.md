# Authentification

## Modèle

- **Username / password** — login par identifiant (insensible à la casse), pas par email
- **Pas de OAuth, pas de magic link**
- **Invite-only** — pas de page d'inscription publique
- **Rôles** : `user` | `admin`

L'email est conservé comme donnée de contact (récupération de compte future — v 1.2) mais n'est plus l'identifiant de connexion.

## Identifiant (username)

- 3 à 30 caractères, lettres, chiffres et `_` uniquement
- Normalisé en minuscules à la saisie — `Kwaite`, `kwaite`, `KWAITE` → même compte
- Stocké dans `users.username` (unique) et `users.display_username`
- Modifiable dans `/parametres` (section "Identifiant de connexion")

## Flux — premier compte

Accessible uniquement si aucun utilisateur n'existe en base :

1. Accéder à `/setup`
2. Renseigner nom d'affichage, identifiant, email et mot de passe
3. Le compte est créé avec `role=admin`
4. `/setup` redirige vers `/login` si un utilisateur existe déjà

## Flux — création de compte par l'admin

1. L'admin se connecte et accède à `/admin`
2. Il saisit le nom, l'identifiant et l'email du nouvel utilisateur
3. Un mot de passe temporaire est généré et affiché une seule fois
4. L'admin transmet l'identifiant et le mot de passe temporaire hors-bande
5. L'utilisateur se connecte avec son identifiant et peut changer son mot de passe dans `/parametres`

## Routes protégées

Toutes les routes sous `/(app)/` sont protégées par le layout d'authentification SvelteKit. Les routes publiques sont `/login`, `/setup` et `/health`.

## Configuration Better-Auth

La variable `BETTER_AUTH_SECRET` dans `.env` doit être un secret aléatoire fort. Better-Auth s'initialise au démarrage du serveur — `.env` doit être sourcé avant le build (`set -a; source .env; set +a && pnpm build`).

Plugin `username` activé dans `apps/web/src/lib/auth.ts` (min 3, max 30 caractères).
