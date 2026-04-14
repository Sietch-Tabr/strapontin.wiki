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

## Politique de mot de passe

**12 caractères minimum, pas de contrainte de complexité** (recommandation NIST SP 800-63B).
S'applique à :

- `/setup` (création premier admin)
- `/parametres` → changement de mot de passe
- `/first-login` (première connexion utilisateur invité)

Le mot de passe temporaire généré par l'admin fait 16 chars base64url — déjà conforme.

## Flux — premier compte

Accessible uniquement si aucun utilisateur n'existe en base :

1. Accéder à `/setup`
2. Renseigner nom d'affichage, identifiant, email et mot de passe (12 chars min)
3. Le compte est créé avec `role=admin`
4. `/setup` redirige vers `/login` si un utilisateur existe déjà

## Flux — invitation par l'admin

1. L'admin accède à `/admin`
2. Il saisit uniquement l'**email** du nouvel utilisateur
3. Le système génère automatiquement :
   - Un username temporaire (`u_` + 8 chars aléatoires)
   - Un mot de passe temporaire (16 chars base64url)
   - Le flag `must_change_credentials = true`
4. L'admin transmet le username temporaire et le mot de passe temporaire hors-bande
5. L'utilisateur se connecte → redirigé automatiquement vers `/first-login`

## Flux — première connexion (/first-login)

Déclenché automatiquement si `must_change_credentials = true` (guard dans `hooks.server.ts`).

1. L'utilisateur saisit son nom d'affichage, son nouvel identifiant, son mot de passe temporaire et son nouveau mot de passe (12 chars min)
2. Better-Auth change le mot de passe (`changePassword`)
3. Le profil est mis à jour (nom, username) et le flag `must_change_credentials` passe à `false`
4. Redirection vers `/`

Le badge "premier login en attente" est visible dans la liste des utilisateurs sur `/admin`.

## Routes protégées

Toutes les routes sous `/(app)/` sont protégées par `hooks.server.ts`. Les routes publiques sont `/login`, `/setup` et `/health`. La route `/first-login` requiert une session mais est accessible même avec `must_change_credentials = true`.

## Configuration Better-Auth

La variable `BETTER_AUTH_SECRET` dans `.env` doit être un secret aléatoire fort. Better-Auth s'initialise au démarrage du serveur — `.env` doit être sourcé avant le build (`set -a; source .env; set +a && pnpm build`).

Plugin `username` activé dans `apps/web/src/lib/auth.ts` (min 3, max 30 caractères).

Champ additionnel `must_change_credentials` déclaré dans `additionalFields` de `auth.ts` pour exposition via le session user.
