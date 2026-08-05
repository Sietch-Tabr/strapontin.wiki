# Authentification

## Modèle

- **Username / password** — login par identifiant (insensible à la casse), pas par email
- **Pas de OAuth, pas de magic link**
- **Invite-only** — pas de page d'inscription publique
- **Rôles** : `user` | `admin`

L'email est la donnée de contact : il sert au reset de mot de passe et aux notifications, mais pas comme identifiant de connexion.

## Identifiant (username)

- 3 à 30 caractères, lettres, chiffres, `.`, `-` et `_` (regex `[a-zA-Z0-9._-]+` — corrigé en v2.6.4 #813 : un second contrôle serveur plus strict, `^[a-zA-Z0-9_]+$`, rejetait à tort point et tiret malgré une validation Bean déjà correcte depuis #712)
- Normalisé en minuscules à la saisie — `Kwaite`, `kwaite`, `KWAITE` → même compte
- Stocké dans `users.username` (unique) et `users.display_username`
- Modifiable dans `/parametres` (section "Identifiant de connexion")
- **`display_username` personnalisé par un admin préservé (v2.6.4, #814)** : un changement d'identifiant par l'utilisateur (self-service ou activation d'invitation) ne resynchronise `display_username` sur le nouvel identifiant que s'il n'a jamais été personnalisé par un admin (`display_username = username` au moment du changement) — sinon un nom affiché fixé manuellement depuis `/admin` était écrasé silencieusement.

## Politique de mot de passe

**12 caractères minimum, pas de contrainte de complexité** (recommandation NIST SP 800-63B).
S'applique à :

- `/setup` (création premier admin)
- `/parametres` → changement de mot de passe
- `/reset-password` (création de compte via invitation)

Le mot de passe temporaire généré par l'admin (placeholder, non exposé à l'invité) fait 16 chars base64url — déjà conforme.

## Flux — premier compte

Accessible uniquement si aucun utilisateur n'existe en base :

1. Accéder à `/setup`
2. Renseigner identifiant, email et mot de passe (12 chars min)
3. Le compte est créé avec `role=admin`
4. `/setup` redirige vers `/login` si un utilisateur existe déjà

## Flux — invitation par l'admin

1. L'admin accède à `/admin` et saisit uniquement l'**email** du nouvel utilisateur
2. Le système génère en base un username temporaire (placeholder invisible pour l'invité), un mot de passe temporaire et un token d'invitation valable 7 jours
3. Un email est envoyé via Resend avec un bouton "Créer mon compte →" (`/reset-password?token=…`)
4. L'invité clique sur le lien — `/reset-password` détecte le type `invite` via `GET /api/auth/type-token` et affiche un formulaire avec deux champs : **identifiant** et **mot de passe**
5. À la soumission : `POST /api/auth/reset-password` avec identifiant + mdp → `AuthService.activerCompteInvite()` met à jour `username`, `display_username`, encode le mot de passe et lève `must_change_credentials` — puis une session est ouverte automatiquement (auto-login)
6. Redirection directe vers `/` — aucune étape supplémentaire

```mermaid
sequenceDiagram
    actor Admin
    participant Web
    participant EmailService
    participant Resend
    actor Utilisateur

    Admin->>Web: POST /api/admin/utilisateurs (email)
    Web->>Web: génère username placeholder + token invite (7j)
    Web->>EmailService: envoyerInvitation(email, lienReset)
    EmailService->>Resend: POST /emails
    Resend-->>Utilisateur: email — "Créer mon compte →" /reset-password?token=...
    Utilisateur->>Web: GET /api/auth/type-token?token=...
    Web-->>Utilisateur: {type: "invite"}
    Utilisateur->>Web: POST /api/auth/reset-password (token + identifiant + mdp)
    Web->>Web: activerCompteInvite() → maj username + mdp + must_change=false
    Web->>Web: auto-login → crée session
    Web-->>Utilisateur: UtilisateurDto + cookie SESSION
    Utilisateur->>Web: GET /
```

Le badge **"activation en attente"** est visible dans la liste des utilisateurs sur `/admin` tant que l'invité n'a pas cliqué sur son lien (`must_change_credentials = true` en base).

## Gestion du compte par l'utilisateur

Accessible depuis `/parametres` (onglet **Compte**) :

- **Adresse email** — modifiable via un flux de confirmation : un email avec un lien valable 24 h est envoyé à la nouvelle adresse. L'email est mis à jour en base uniquement après validation du lien (`GET /parametres/confirmer-email?token=xxx`). L'adresse en attente est stockée dans `users.pending_email` et affichée dans l'UI jusqu'à confirmation
- **Identifiant (username)** — modifiable (format `[a-zA-Z0-9._-]+`, 3-30 chars)
- **Mot de passe** — changeable avec confirmation du mot de passe actuel (révocation de la session courante + redirection vers `/login`)

**Suppression du compte (RGPD art. 17)** — accessible depuis `/parametres → Données → Supprimer mon compte`. Suppression irréversible de toutes les données via cascade FK (`user_artistes`, `user_salles`, `user_config`, `user_matches`, `SPRING_SESSION`, `accounts`). Confirmation via `<dialog>` HTML natif (pas `window.confirm`).

## Gestion des utilisateurs par l'admin

Accessible depuis `/admin` :

- **Créer** — email uniquement → token d'invitation généré (7 jours), email envoyé avec lien "Créer mon compte →" — l'invité choisit son identifiant et mot de passe en une seule étape
- **Modifier** — email (formulaire inline par utilisateur) — l'admin ne peut pas modifier son propre compte via ce formulaire (utiliser `/parametres`)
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

Toutes les routes applicatives sont protégées par Spring Security (`SecurityConfiguration`). Les routes publiques sont `/login`, `/forgot-password`, `/reset-password`, `/setup`, `/api/setup`, `/actuator/health`, `GET /api/push` (clé VAPID pour PWA), ainsi que tous les assets statiques (`/css/**`, `/js/**`, `/assets/**`, `/fonts/**`, `/images/**`, `/icons/**`, `sw.js`, `offline.html`, `offline-fallback.js`, `index.html`).

⚠️ **`/offline-fallback.js` absent de cette liste jusqu'en v2.7.2 (#983)** : le filet de secours PWA (voir [Architecture.md](Architecture), section « PWA — filet de secours hors-ligne ») tombait dans `.anyRequest().authenticated()`, redirigeant tout visiteur non authentifié vers `/login` (302) au lieu de servir le script — cassé précisément là où il serait le plus utile (premier lancement hors-ligne avant toute connexion). Reproduit sur les 5 cibles Playwright (chromium/firefox/webkit/mobile-chrome/mobile-safari), avec une erreur supplémentaire sur Firefox (le service worker plantait en traitant la réponse HTML 302 à la place du JS attendu). Corrigé en ajoutant `/offline-fallback.js` à la liste `permitAll`.

**Depuis v2.2.0 (Epic B)** : les pages `/login`, `/forgot-password`, `/reset-password` et `/auth/totp` sont servies par `SpaFallbackController` → `index.html` (Vue SPA). `AuthViewController` et `FirstLoginViewController` sont supprimés. L'API REST `/api/auth/*` est inchangée.

**Comportement sans session** : les routes non-API redirigent vers `/login` (302) ; les routes `/api/**` retournent 401 JSON `{"erreur":"Authentification requise"}`. L'accès refusé (403) suit le même schéma : JSON pour `/api/`, redirect pour les autres.

TOTP optionnel pour tous les utilisateurs, y compris les admins — chacun fait son choix depuis `/parametres`.

## Configuration Spring Security

Sessions persistées en base PostgreSQL via Spring Session JDBC (table `SPRING_SESSION`). Survivent aux redémarrages du serveur.

Cookie `SESSION` : `HttpOnly`, `SameSite=Strict`, `Path=/`, `Max-Age=2592000` (30 jours). CSRF désactivé car SameSite=Strict offre une protection équivalente.

**Timeout d'inactivité** : 30 jours (`setDefaultMaxInactiveInterval(Duration.ofDays(30))`), réinitialisé à chaque requête. Configurable via `SessionRepositoryCustomizer<JdbcIndexedSessionRepository>` dans `SecurityConfiguration` — `spring.session.timeout` n'est pas pris en compte par Spring Session 4.

Rate limiting via `RateLimitingLoginFilter` (Bucket4j) — limites par IP :

| Endpoint                         | Limite                 |
| -------------------------------- | ---------------------- |
| `POST /api/auth/login`           | 15 tentatives / 15 min |
| `POST /api/auth/forgot-password` | 15 tentatives / 15 min |
| `POST /api/auth/reset-password`  | 30 tentatives / heure  |

Les buckets sont stockés en mémoire Caffeine : les compteurs sont perdus au redémarrage de l'application. Les tentatives bloquées (HTTP 429) sont loguées dans `logs_admin` (source `auth`, niveau `warn`). Le risque résiduel est acceptable pour un système invite-only.

Accès direct par IP bloqué via `BloquerAccesDirectIpFilter` — vérifie le header `Host`, rejette (403) si c'est une adresse IPv4 ou IPv6. Ignoré en profil `dev`.

## Double authentification TOTP (2FA)

Optionnelle pour tous les utilisateurs. Chaque utilisateur peut l'activer depuis `/parametres` → onglet **Compte** → section "Authentification à deux facteurs".

### Implémentation

- **Algorithme** : RFC 6238 (TOTP), HMAC-SHA1, 6 chiffres, fenêtre 30 s, tolérance ±1 fenêtre (conformité couverte par des vecteurs de test RFC 6238). La saisie est nettoyée de ses espaces avant vérification (les applications comme Bitwarden affichent le code par groupes : `365 493`)
- **Anti-rejeu** : un code valide ne peut être accepté qu'une seule fois par fenêtre de 90 s (cache Caffeine TTL=90 s, clé `secret:pas`)
- **Secret** : 20 octets aléatoires (`SecureRandom`), encodés en Base32
- **QR code** : généré côté serveur en SVG via OkapiBarcode — compatible Google Authenticator, Aegis, 1Password, etc.
- **Stockage** : colonne `two_factor_secret TEXT` sur la table `users` ; `two_factor_enabled BOOLEAN` ; `totp_failure_count INT DEFAULT 0` (compteur d'échecs persisté — v2.5.6)

### Enrollment

1. L'utilisateur accède à `/parametres/totp`
2. Un QR code SVG est généré et affiché (+ lien `otpauth://` + code Base32 pour saisie manuelle)
3. L'utilisateur scanne avec son application TOTP et saisit le premier code pour confirmer
4. Si le code est valide, le secret est persisté et `two_factor_enabled = true`

### Challenge à la connexion

Dès qu'un utilisateur a `two_factor_enabled = true`, chaque connexion réussie (identifiant + mot de passe) déclenche un challenge TOTP :

1. `TotpSuccessHandler` pose `TOTP_EN_ATTENTE=true` en session et redirige vers `/auth/totp`
2. `TotpGuardFilter` bloque toutes les routes (sauf `/auth/totp`, `/logout`, assets statiques) tant que le challenge n'est pas validé
3. Après 5 échecs consécutifs, la session est invalidée et le compte est **verrouillé de façon persistante** (`totp_failure_count ≥ 5` en base) — un admin doit réinitialiser la 2FA pour déverrouiller

Après un challenge validé, le compteur `totp_failure_count` est remis à 0 en base. Le front recharge la session (`chargerSession()`) **avant** de naviguer ; sans cela, le garde de route renverrait vers `/login` malgré l'authentification réussie. Les succès et échecs de challenge TOTP sont consignés dans `logs_admin` (source `auth`).

### Réinitialisation par l'admin

Si un utilisateur perd l'accès à son application d'authentification, si son secret se désynchronise, ou si son compte est verrouillé (trop d'échecs TOTP), un admin réinitialise sa 2FA depuis `/admin` → onglet **Utilisateurs** → bouton « Réinit. 2FA » (`POST /api/admin/utilisateurs/{id}/reset-totp`). Le secret est effacé, `two_factor_enabled` repasse à `false` et `totp_failure_count` est remis à 0 : l'utilisateur peut se reconnecter sans code, puis ré-enrôler.

```mermaid
flowchart TD
    LOGIN[Login OK\nidentifiant + mdp valides] --> ENABLED{two_factor_enabled ?}
    ENABLED -- Non --> ACCUEIL[Accès à l'application]
    ENABLED -- Oui --> HANDLER[TotpSuccessHandler\nTOTP_EN_ATTENTE = true]
    HANDLER --> PAGE[redirect /auth/totp]
    PAGE --> SAISIE[Utilisateur saisit le code TOTP]
    SAISIE --> VALID{Code valide ?}
    VALID -- Oui --> ACCUEIL
    VALID -- Non --> ECHECS[totp_failure_count++ en DB]
    ECHECS --> MAX{≥ 5 échecs ?}
    MAX -- Non --> PAGE
    MAX -- Oui --> INVALIDE[Session invalidée\nCompte verrouillé en DB]
    INVALIDE --> LOGIN_PAGE[redirect /login\nreset-totp admin requis]
```

### Désactivation

L'utilisateur peut désactiver le TOTP depuis `/parametres` en saisissant un code valide (confirmation requise).

### Rate limiting

5 tentatives max avant verrouillage persistant (compteur `totp_failure_count` en base — v2.5.6). Un admin doit faire un reset-totp pour déverrouiller. Le compteur est remis à 0 après un code valide.

## Sessions actives (appareils)

Depuis `/parametres` (onglet **Compte**), un utilisateur voit la liste de ses sessions actives (« appareils connectés ») et peut en révoquer une individuellement. Un admin peut révoquer d'un coup toutes les sessions d'un utilisateur depuis `/admin` (onglet Utilisateurs, bouton « Révoquer sessions »).

**Modèle** : la table `session_appareils` associe un `appareil_id` (UUID opaque) à chaque `SPRING_SESSION.SESSION_ID`, sans modifier le schéma tiers géré par Spring Session JDBC. Le véritable `session_id` n'est **jamais** exposé côté client — seul l'`appareil_id` circule dans l'API. Cette indirection empêche qu'une faille XSS, en lisant la liste des appareils, ne puisse déduire un identifiant de session directement exploitable pour usurper une session active.

**Enregistrement — pourquoi pas au login lui-même**. Spring Session (backend JDBC) ne persiste la ligne `SPRING_SESSION` en base qu'à la toute fin de son propre filtre servlet, une fois que le contrôleur de login a déjà rendu sa réponse. Une tentative d'écriture dans `session_appareils` (qui référence `SPRING_SESSION` par clé étrangère) depuis `AuthController.login()` viole donc systématiquement cette contrainte — la ligne référencée n'existe simplement pas encore. L'enregistrement est réalisé par `AppareilEnregistrementInterceptor` (intercepteur Spring MVC), déclenché au premier appel API authentifié qui **suit** le login : cette requête arrive nécessairement après que la précédente (le login) a fini de répondre, donc après que Spring Session a persisté la session. Un attribut de session (`appareilEnregistre`) évite de refaire l'écriture à chaque requête.

**Révocation** : `DELETE FROM SPRING_SESSION` ciblé, filtré par `appareil_id` + `user_id` (empêche de révoquer la session d'un autre utilisateur en devinant un identifiant). La révocation groupée admin filtre par `PRINCIPAL_NAME` (username).

Les abonnements aux notifications push (endpoints) sont exposés et révocables au même endroit, indépendamment des sessions.
