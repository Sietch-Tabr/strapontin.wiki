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
4. Un email d'invitation est envoyé via Resend avec un lien de création de mot de passe (`/reset-password?token=…`, valable 24 heures) et l'identifiant temporaire
5. L'affichage à l'écran conserve les identifiants (filet de sécurité si l'email n'arrive pas)
6. L'utilisateur se connecte → redirigé automatiquement vers `/first-login`

```mermaid
sequenceDiagram
    actor Admin
    participant AdminController
    participant EmailService
    participant Resend
    actor Utilisateur

    Admin->>AdminController: POST /admin/creer-compte (email)
    AdminController->>AdminController: génère username + mdp temporaires + token reset
    AdminController->>EmailService: envoyerInvitation()
    EmailService->>Resend: POST /emails
    Resend-->>Utilisateur: email — lien /reset-password?token=... (24h)
    Utilisateur->>AdminController: POST /reset-password (nouveau mdp)
    Utilisateur->>AdminController: GET / → redirect /first-login
    Utilisateur->>AdminController: POST /first-login (identifiant + mdp)
    AdminController-->>Utilisateur: redirect /
```

## Flux — première connexion (/first-login)

Déclenché automatiquement si `must_change_credentials = true` (guard dans `FirstLoginIntercepteur` — `HandlerInterceptor` Spring MVC).

1. L'utilisateur saisit son nom d'affichage, son nouvel identifiant, son mot de passe actuel et son nouveau mot de passe (12 chars min)
2. Le mot de passe est changé, le profil mis à jour (nom, username) et le flag `must_change_credentials` passe à `false`
3. Redirection vers `/`

Le badge "premier login en attente" est visible dans la liste des utilisateurs sur `/admin`.

## Gestion du compte par l'utilisateur

Accessible depuis `/parametres` (onglet **Compte**) :

- **Nom d'affichage** — modifiable à tout moment
- **Adresse email** — modifiable via un flux de confirmation : un email avec un lien valable 24 h est envoyé à la nouvelle adresse. L'email est mis à jour en base uniquement après validation du lien (`GET /parametres/confirmer-email?token=xxx`). L'adresse en attente est stockée dans `users.pending_email` et affichée dans l'UI jusqu'à confirmation
- **Identifiant (username)** — modifiable (format `[a-z0-9_]+`, 3-30 chars)
- **Mot de passe** — changeable avec confirmation du mot de passe actuel (révocation de la session courante + redirection vers `/login`)

**Suppression du compte (RGPD art. 17)** — accessible depuis `/parametres → Données → Supprimer mon compte`. Suppression irréversible de toutes les données via cascade FK (`user_artistes`, `user_salles`, `user_config`, `user_matches`, `SPRING_SESSION`, `accounts`). Confirmation via `<dialog>` HTML natif (pas `window.confirm`).

## Gestion des utilisateurs par l'admin

Accessible depuis `/admin` :

- **Créer** — email uniquement → username + mdp temporaires générés, email d'invitation envoyé
- **Modifier** — nom d'affichage et email (formulaire inline par utilisateur) — l'admin ne peut pas modifier son propre compte via ce formulaire (utiliser `/parametres`)
- **Réinitialiser le mot de passe** — envoie un lien de reset via Resend à l'adresse email du compte
- **Supprimer** — confirmation à deux étapes, irréversible

## Reset de mot de passe

1. L'utilisateur clique sur « Mot de passe oublié ? » sur `/login`
2. Il saisit son adresse email sur `/forgot-password`
3. Un token est généré et stocké dans la table `verifications`, Resend envoie un lien vers `/reset-password?token=...` (valable 1 heure)
4. L'utilisateur choisit un nouveau mot de passe (12 chars min) sur `/reset-password`
5. Redirection vers `/login` avec message de confirmation

La réponse de `/forgot-password` est identique que l'email existe ou non (protection contre l'énumération de comptes).

```mermaid
sequenceDiagram
    actor Utilisateur
    participant Web
    participant EmailService
    participant Resend

    Utilisateur->>Web: GET /forgot-password
    Utilisateur->>Web: POST /forgot-password (email)
    Web->>Web: génère token + stocke dans verifications
    Web->>EmailService: envoyerResetMotDePasse()
    EmailService->>Resend: POST /emails
    Resend-->>Utilisateur: email — lien /reset-password?token=... (1h)
    Utilisateur->>Web: GET /reset-password?token=...
    Utilisateur->>Web: POST /reset-password (nouveau mdp)
    Web-->>Utilisateur: redirect /login + confirmation
```

## Routes protégées

Toutes les routes applicatives sont protégées par Spring Security (`SecurityConfiguration`). Les routes publiques sont `/login`, `/forgot-password`, `/reset-password`, `/setup`, `/api/setup`, `/actuator/health`, `GET /api/push` (clé VAPID pour PWA), ainsi que tous les assets statiques (`/css/**`, `/js/**`, `/assets/**`, `/fonts/**`, `/images/**`, `/icons/**`, `sw.js`, `offline.html`, `index.html`). La route `/first-login` requiert une session mais est accessible même avec `must_change_credentials = true`.

**Depuis v2.2.0 (Epic B)** : les pages `/login`, `/forgot-password`, `/reset-password`, `/auth/totp` et `/first-login` sont servies par `SpaFallbackController` → `index.html` (Vue SPA). `AuthViewController` et `FirstLoginViewController` sont supprimés. L'API REST `/api/auth/*` est inchangée.

**Comportement sans session** : les routes non-API redirigent vers `/login` (302) ; les routes `/api/**` retournent 401 JSON `{"erreur":"Authentification requise"}`. L'accès refusé (403) suit le même schéma : JSON pour `/api/`, redirect pour les autres.

TOTP optionnel pour tous les utilisateurs, y compris les admins — chacun fait son choix depuis `/parametres`.

## Configuration Spring Security

Sessions persistées en base PostgreSQL via Spring Session JDBC (table `SPRING_SESSION`). Survivent aux redémarrages du serveur.

Cookie `SESSION` : `HttpOnly`, `SameSite=Strict`, `Path=/`, `Max-Age=2592000` (30 jours). CSRF désactivé car SameSite=Strict offre une protection équivalente.

**Timeout d'inactivité** : 30 jours (`setDefaultMaxInactiveInterval(Duration.ofDays(30))`), réinitialisé à chaque requête. Configurable via `SessionRepositoryCustomizer<JdbcIndexedSessionRepository>` dans `SecurityConfiguration` — `spring.session.timeout` n'est pas pris en compte par Spring Session 4.

Rate limiting via `RateLimitingLoginFilter` (Bucket4j) sur `POST /api/auth/login` et `POST /api/auth/forgot-password`.

Accès direct par IP bloqué via `BloquerAccesDirectIpFilter` — vérifie le header `Host`, rejette (403) si c'est une adresse IPv4 ou IPv6. Ignoré en profil `dev`.

## Double authentification TOTP (2FA)

Optionnelle pour tous les utilisateurs. Chaque utilisateur peut l'activer depuis `/parametres` → onglet **Compte** → section "Authentification à deux facteurs".

### Implémentation

- **Algorithme** : RFC 6238 (TOTP), HMAC-SHA1, 6 chiffres, fenêtre 30 s, tolérance ±1 fenêtre
- **Anti-rejeu** : un code valide ne peut être accepté qu'une seule fois par fenêtre de 90 s (cache Caffeine TTL=90 s, clé `secret:pas`)
- **Secret** : 20 octets aléatoires (`SecureRandom`), encodés en Base32
- **QR code** : généré côté serveur en SVG via OkapiBarcode — compatible Google Authenticator, Aegis, 1Password, etc.
- **Stockage** : colonne `two_factor_secret TEXT` sur la table `users` ; `two_factor_enabled BOOLEAN`

### Enrollment

1. L'utilisateur accède à `/parametres/totp`
2. Un QR code SVG est généré et affiché (+ lien `otpauth://` + code Base32 pour saisie manuelle)
3. L'utilisateur scanne avec son application TOTP et saisit le premier code pour confirmer
4. Si le code est valide, le secret est persisté et `two_factor_enabled = true`

### Challenge à la connexion

Dès qu'un utilisateur a `two_factor_enabled = true`, chaque connexion réussie (identifiant + mot de passe) déclenche un challenge TOTP :

1. `TotpSuccessHandler` pose `TOTP_EN_ATTENTE=true` en session et redirige vers `/auth/totp`
2. `TotpGuardFilter` bloque toutes les routes (sauf `/auth/totp`, `/logout`, assets statiques) tant que le challenge n'est pas validé
3. Après 5 échecs consécutifs, la session est invalidée → retour `/login`

```mermaid
flowchart TD
    LOGIN[Login OK\nidentifiant + mdp valides] --> ENABLED{two_factor_enabled ?}
    ENABLED -- Non --> ACCUEIL[Accès à l'application]
    ENABLED -- Oui --> HANDLER[TotpSuccessHandler\nTOTP_EN_ATTENTE = true]
    HANDLER --> PAGE[redirect /auth/totp]
    PAGE --> SAISIE[Utilisateur saisit le code TOTP]
    SAISIE --> VALID{Code valide ?}
    VALID -- Oui --> ACCUEIL
    VALID -- Non --> ECHECS[TOTP_ECHECS++]
    ECHECS --> MAX{≥ 5 échecs ?}
    MAX -- Non --> PAGE
    MAX -- Oui --> INVALIDE[Session invalidée]
    INVALIDE --> LOGIN_PAGE[redirect /login]
```

### Désactivation

L'utilisateur peut désactiver le TOTP depuis `/parametres` en saisissant un code valide (confirmation requise).

### Rate limiting

5 tentatives max avant invalidation de session (compteur `TOTP_ECHECS` en session).
