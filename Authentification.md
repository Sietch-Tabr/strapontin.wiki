# Authentification

## Modèle

- **Username / password** — login par identifiant (insensible à la casse), pas par email
- **Pas de OAuth, pas de magic link**
- **Invite-only** — pas de page d'inscription publique
- **Rôles** : `user` | `admin`

L'email est la donnée de contact : il sert au reset de mot de passe et aux notifications, mais pas comme identifiant de connexion.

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
   - Un username temporaire (`u_` + 8 chars hex, ex. `u_3f9a1c4e`)
   - Un mot de passe temporaire (16 chars base64url)
   - Le flag `must_change_credentials = true`
4. Un email d'invitation est envoyé via Resend avec les identifiants temporaires et un lien vers `/login`
5. L'affichage à l'écran conserve les identifiants (filet de sécurité si l'email n'arrive pas)
6. L'utilisateur se connecte → redirigé automatiquement vers `/first-login`

## Flux — première connexion (/first-login)

Déclenché automatiquement si `must_change_credentials = true` (guard dans `hooks.server.ts`).

1. L'utilisateur saisit son nom d'affichage, son nouvel identifiant, son mot de passe temporaire et son nouveau mot de passe (12 chars min)
2. Better-Auth change le mot de passe (`changePassword`)
3. Le profil est mis à jour (nom, username) et le flag `must_change_credentials` passe à `false`
4. Redirection vers `/`

Le badge "premier login en attente" est visible dans la liste des utilisateurs sur `/admin`.

## Gestion du compte par l'utilisateur

Accessible depuis `/parametres → Mon compte` :

- **Nom d'affichage** — modifiable à tout moment
- **Adresse email** — modifiable (unicité vérifiée). Utilisée pour les notifications et le reset MDP
- **Identifiant (username)** — modifiable (format `[a-z0-9_]+`, 3-30 chars)
- **Mot de passe** — changeable avec confirmation du mot de passe actuel (révocation des autres sessions)

**Suppression du compte (RGPD art. 17)** — accessible depuis `/parametres → Zone de danger`. Suppression irréversible de toutes les données via cascade FK (`user_artistes`, `user_salles`, `user_config`, `user_matches`, `sessions`, `accounts`). Confirmation à deux étapes (bouton + confirmation).

## Gestion des utilisateurs par l'admin

Accessible depuis `/admin` :

- **Créer** — email uniquement → username + mdp temporaires générés, email d'invitation envoyé
- **Modifier** — nom d'affichage et email (formulaire inline par utilisateur)
- **Réinitialiser le mot de passe** — envoie un lien de reset via Resend à l'adresse email du compte
- **Supprimer** — confirmation à deux étapes, irréversible

## Reset de mot de passe

1. L'utilisateur clique sur « Mot de passe oublié ? » sur `/login`
2. Il saisit son adresse email sur `/forgot-password`
3. Better-Auth (`requestPasswordReset`) génère un token tokenisé et appelle `sendResetPassword` → Resend envoie un lien vers `/reset-password?token=...` (valable 1 heure)
4. L'utilisateur choisit un nouveau mot de passe (12 chars min) sur `/reset-password`
5. Redirection vers `/login` avec message de confirmation

La réponse de `/forgot-password` est identique que l'email existe ou non (protection contre l'énumération de comptes).

## Routes protégées

Toutes les routes sous `/(app)/` sont protégées par `hooks.server.ts`. Les routes publiques sont `/login`, `/forgot-password`, `/reset-password`, `/setup` et `/health`. La route `/first-login` requiert une session mais est accessible même avec `must_change_credentials = true`.

## Configuration Better-Auth

La variable `BETTER_AUTH_SECRET` dans `.env` doit être un secret aléatoire fort. Better-Auth s'initialise au démarrage du serveur — `.env` doit être sourcé avant le build (`set -a; source .env; set +a && pnpm build`).

Plugin `username` activé dans `apps/web/src/lib/auth.ts` (min 3, max 30 caractères).

Champ additionnel `must_change_credentials` déclaré dans `additionalFields` de `auth.ts` pour exposition via le session user.

`sendResetPassword` configuré dans `emailAndPassword` — délègue à `envoyerResetMotDePasse()` dans `apps/web/src/lib/server/email.ts`.
