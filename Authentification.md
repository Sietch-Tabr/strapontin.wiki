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
4. Un email d'invitation est envoyé via Resend avec un lien de création de mot de passe (`/reset-password?token=…`, valable 1 heure) et l'identifiant temporaire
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

Accessible depuis `/parametres` (onglet **Compte**) :

- **Nom d'affichage** — modifiable à tout moment
- **Adresse email** — modifiable (unicité vérifiée). Utilisée pour les notifications et le reset MDP
- **Identifiant (username)** — modifiable (format `[a-z0-9_]+`, 3-30 chars)
- **Mot de passe** — changeable avec confirmation du mot de passe actuel (révocation des autres sessions)

**Suppression du compte (RGPD art. 17)** — accessible depuis `/parametres → Zone de danger`. Suppression irréversible de toutes les données via cascade FK (`user_artistes`, `user_salles`, `user_config`, `user_matches`, `sessions`, `accounts`). Confirmation à deux étapes (bouton + confirmation).

## Gestion des utilisateurs par l'admin

Accessible depuis `/admin` :

- **Créer** — email uniquement → username + mdp temporaires générés, email d'invitation envoyé
- **Modifier** — nom d'affichage et email (formulaire inline par utilisateur) — l'admin ne peut pas modifier son propre compte via ce formulaire (utiliser `/parametres`)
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

Toutes les routes sous `/(app)/` sont protégées par `hooks.server.ts`. Les routes publiques sont `/login`, `/forgot-password`, `/reset-password`, `/setup`, `/health` et `/api/push` (clé VAPID pour PWA). La route `/first-login` requiert une session mais est accessible même avec `must_change_credentials = true`.

Tout admin avec `twoFactorEnabled = false` est redirigé vers `/parametres#deux-facteurs`, **y compris sur les routes `/api/*`** — aucune exclusion.

## Configuration Better-Auth

La variable `BETTER_AUTH_SECRET` dans `.env` doit être un secret aléatoire fort. Better-Auth s'initialise au démarrage du serveur — `.env` doit être sourcé avant le build (`set -a; source .env; set +a && pnpm build`).

Plugin `username` activé dans `apps/web/src/lib/auth.ts` (min 3, max 30 caractères).

Champ additionnel `must_change_credentials` déclaré dans `additionalFields` de `auth.ts` pour exposition via le session user.

`sendResetPassword` configuré dans `emailAndPassword` — délègue à `envoyerResetMotDePasse()` dans `apps/web/src/lib/server/email.ts`.

## Double authentification TOTP (2FA)

Plugin `twoFactor` activé dans `auth.ts` avec `issuer: "Strapontin"`.

### Activation

1. L'utilisateur va dans Paramètres → Double authentification
2. Il saisit son mot de passe pour confirmer
3. L'application génère un secret TOTP et renvoie un QR code + codes de secours (10 codes à usage unique)
4. L'utilisateur scanne le QR code dans son application (Google Authenticator, Authy, 1Password…)
5. La 2FA est immédiatement active

### Flux de connexion avec 2FA

1. L'utilisateur saisit identifiant + mot de passe sur `/login`
2. Better Auth retourne `{ twoFactorRedirect: true }` — Better Auth crée une session partielle
3. La page affiche un formulaire de code TOTP (6 chiffres)
4. L'utilisateur saisit le code de son application
5. Appel à `authClient.twoFactor.verifyTotp({ code })` → session complète créée
6. Redirection vers `/`

### Désactivation

Dans Paramètres → Double authentification → confirmer avec le mot de passe → 2FA désactivée.

### Admin obligatoire

Le guard dans `hooks.server.ts` redirige tout administrateur sans 2FA activée vers `/parametres#deux-facteurs`, sur toutes les routes sauf `/parametres`, `/first-login` et `/api/*`.

### Codes de secours

10 codes générés à l'activation. Chaque code est à usage unique. Si perdu, l'admin peut supprimer et recréer le compte.

### Schéma

- Colonne `two_factor_enabled` (boolean) sur la table `users`
- Table `two_factor` : `id`, `user_id`, `secret` (chiffré par Better Auth), `backup_codes`, `verified`

### Rate limiting

`/two-factor/verify-totp` : 5 tentatives max / 15 min (même règle que `/sign-in/username`).
