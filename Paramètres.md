# Paramètres

## Vue d'ensemble

Page `/parametres` — accessible depuis la navigation (sidebar, bottom nav). Paramètres de l'utilisateur courant organisés en 4 onglets.

**Route Vue** : `/parametres` → `ParametresPage.vue`
**Page TOTP enrollment** : `/parametres/totp` → `ParametresTotpPage.vue`

## Structure — 4 onglets

| Onglet        | Ancre            | Contenu                                                  |
| ------------- | ---------------- | -------------------------------------------------------- |
| Préférences   | `#preferences`   | Départements de découverte, filtre disponibles, thème    |
| Notifications | `#notifications` | Fréquence email, grille Email/Push artistes/salles, push |
| Compte        | `#compte`        | Profil (nom + email), identifiant, TOTP, mot de passe    |
| Données       | `#donnees`       | Export JSON, import JSON, suppression de compte          |

Navigation par ancres (hash URL). Le composant Vue lit `$route.hash` pour activer l'onglet au chargement.

## API REST

### Profil et compte

| Route                          | Méthode | Corps / Params                          | Réponse                                                                |
| ------------------------------ | ------- | --------------------------------------- | ---------------------------------------------------------------------- |
| `/api/user/profile`            | GET     | —                                       | `{id, email, identifiant, pendingEmail, twoFactorActif}`               |
| `/api/user/identifiant`        | PATCH   | `{identifiant}`                         | `{succes}` ou 400                                                      |
| `/api/user/password`           | POST    | `{motDePasseActuel, motDePasseNouveau}` | `{succes}` + invalidation session                                      |
| `/api/parametres/email-change` | POST    | `{email}`                               | `{succes}` ou 400/503                                                  |
| `/api/parametres/stats`        | GET     | —                                       | `{nbArtistes, nbSalles}`                                               |
| `/api/user`                    | DELETE  | —                                       | 204 + invalidation session                                             |
| `/api/user/appareils`          | GET     | —                                       | `[{appareilId, userAgent, creeLe, derniereActivite, sessionCourante}]` |
| `/api/user/appareils/{id}`     | DELETE  | —                                       | 204 ou 404                                                             |
| `/api/push/abonnements`        | GET     | —                                       | `[{endpoint, creeLe}]`                                                 |

**Changement d'email** (`POST /api/parametres/email-change`) :

- Déclenche un email de confirmation vers la nouvelle adresse
- Stocke l'email en attente dans `users.pending_email`
- Requiert que Resend soit configuré — sinon 503 `{erreur: "L'envoi d'email n'est pas configuré."}`
- Token de confirmation stocké dans `verifications` (24 h), haché SHA-256

**Confirmation email** : `GET /api/parametres/confirmer-email?token=...`

- Route Spring (non-SPA fallback), exige une session active
- Valide le token, met à jour `users.email`, supprime `pending_email`
- Redirige vers `/parametres?succes=email-confirme#compte`

**Changement de mot de passe** : après succès, la session est invalidée côté serveur. Le Vue doit rediriger vers `/login?reset=true`.

### Configuration

| Route | Méthode | Corps | Réponse |
| -------------------------------- | ------- | ------------------------------------------------------------------------------------------ | -------------------- | ---------- | ----------------- |
| `/api/user/config` | GET | — | `ConfigUtilisateur` |
| `/api/user/config/departements` | PATCH | `{departements: string}` | `{succes, ignores?}` |
| `/api/user/config/notifications` | PATCH | `{frequenceNotifications, notifArtistes, notifSalles, notifArtistesPush, notifSallesPush}` | `{succes}` |
| `/api/user/config/filtres` | PATCH | `{filtreDisponibles: boolean}` | `{succes}` |
| `/api/user/config/theme` | PATCH | `{valeur: 'auto'                                                                           | 'clair'              | 'sombre'}` | `{succes, theme}` |

`ConfigUtilisateur` : `{departements[], filtreDisponibles, frequenceNotifications, notifArtistes, notifSalles, notifArtistesPush, notifSallesPush, resendDisponible, theme}`

**Thème** : le cookie `theme` est géré entièrement côté client via `useTheme.js#enregistrerTheme()`. Le PATCH côté serveur persiste la valeur en base uniquement.

### Push

Voir [Notifications-push](Notifications-push.md) pour le détail.

| Route       | Méthode | Corps                              | Réponse                      |
| ----------- | ------- | ---------------------------------- | ---------------------------- |
| `/api/push` | GET     | —                                  | `{disponible, clePublique?}` |
| `/api/push` | POST    | `{endpoint, keys: {p256dh, auth}}` | 201                          |
| `/api/push` | DELETE  | `{endpoint}`                       | 200                          |

### TOTP enrollment

| Route                  | Méthode | Corps    | Réponse                           |
| ---------------------- | ------- | -------- | --------------------------------- |
| `/api/totp/setup`      | GET     | —        | `{otpUri, totpSecret, qrCodeSvg}` |
| `/api/totp/confirmer`  | POST    | `{code}` | `{succes}` ou 400 `{erreur}`      |
| `/api/totp/desactiver` | POST    | `{code}` | `{succes}` ou 400 `{erreur}`      |

`GET /api/totp/setup` génère un secret (20 octets SecureRandom, Base32), le stocke en session sous `TOTP_SECRET_SETUP`, construit l'URI `otpauth://` et génère le QR code SVG via OkapiBarcode.

**Session expirée** entre setup et confirmer → 400 `{erreur: "Session expirée. Recommencez la configuration."}`.

## Section Préférences

### Départements

Champ texte libre, codes séparés par des virgules (`75, 92, 93`). La validation côté serveur normalise et filtre les codes non reconnus. Les codes invalides sont retournés dans `ignores[]` → afficher un avertissement toast (non bloquant).

### Filtre disponibles

Toggle switch auto-submit. PATCH immédiat sans confirmation.

### Thème

3 boutons (Automatique / Clair / Sombre). Au clic :

1. `useTheme.js#enregistrerTheme(valeur)` → cookie local + `document.documentElement.classList`
2. `PATCH /api/user/config/theme` → persistance en base

L'application du thème est immédiate (pas de rechargement).

## Section Notifications

### Email

Boutons radio fréquence (`jamais` / `quotidien` / `temps_reel`) + grille 3 colonnes (libellé / email / push) pour artistes et salles.

- Boutons radio et checkboxes désactivés si `config.resendDisponible === false`
- Soumission unique du formulaire (fréquence + checkboxes en un PATCH)

### Push

Section affichée uniquement si `'serviceWorker' in navigator && 'PushManager' in window`.

États possibles (mutuellement exclusifs) :

1. VAPID non configuré (`disponible === false`) → section masquée
2. Permission refusée (`Notification.permission === 'denied'`) → message explicatif
3. Abonné → message confirmation + bouton "Désactiver"
4. Non abonné → bouton "Activer les notifications push"

**Abonnement** : bouton → `requestPermission()` → `subscribe()` → POST `/api/push` + cookie `push_opt_in=1` (1 an).
**Désabonnement** : `unsubscribe()` → DELETE `/api/push` + supprime cookie `push_opt_in`.

Le bouton "Activer" est désactivé si `frequenceNotifications === 'jamais'`.

## Section Compte

### Profil (email)

Formulaire avec un seul champ éditable :

- **Email** → `POST /api/parametres/email-change` si différent de l'email courant

Le nom affiché (`display_username`) n'est pas modifiable en self-service — uniquement par un admin depuis `/admin` (cas d'usage #12).

Si `pendingEmail` renseigné → afficher `"En attente de confirmation : <email>"`.

### Identifiant

Champ texte inline. `PATCH /api/user/identifiant`. Contraintes : 3-30 chars, `[a-zA-Z0-9._-]+` (point et tiret autorisés depuis #712, effectivement appliqué côté serveur depuis v2.6.4 #813).

### TOTP

- TOTP inactif → bouton "Configurer le TOTP" → navigue vers `/parametres/totp`
- TOTP actif → formulaire de désactivation avec code 6 chiffres → `POST /api/totp/desactiver`

### Mot de passe

Formulaire avec mot de passe actuel + nouveau (min. 12 chars). Compteur de caractères live.

Après succès → redirect `/login?reset=true` (session invalidée côté serveur).

### Appareils connectés (v2.7.8, #1029)

Liste des sessions actives de l'utilisateur (`GET /api/user/appareils`), résumé lisible du `User-Agent` (navigateur + OS extraits par regex), date de dernière activité, badge « Session actuelle » sur celle en cours. Bouton **Révoquer** par appareil (sauf la session actuelle) → `DELETE /api/user/appareils/{appareilId}`.

### Abonnements notifications push

Liste des endpoints push abonnés (`GET /api/push/abonnements`), date d'abonnement. Bouton **Révoquer** par abonnement → `DELETE /api/push` (endpoint dans le corps JSON).

## Section Données

### Export

Lien `<a href="/api/preferences">Télécharger (JSON)</a>` avec compteurs `nbArtistes / 500` et `nbSalles / 200` (depuis `GET /api/user/stats`).

### Import

Formulaire multipart (`POST /api/preferences/importer`) :

- Champ fichier `.json`
- Sélecteur mode (Fusionner / Écraser) — avertissement affiché si "Écraser"
- Checkbox "Importer la configuration"

Réponse 200 → toast `"X artistes et Y salles importés"`.

### Suppression de compte

`<dialog>` HTML natif. Confirmation via saisie du mot "supprimer". Bouton activé uniquement si le texte saisi correspond exactement. `DELETE /api/user` → redirect `/login`.

**Garde dernier admin** : si l'utilisateur est le seul administrateur de l'instance, `DELETE /api/user` retourne 409 et affiche un message d'erreur — la suppression est bloquée.

## Page TOTP enrollment (`/parametres/totp`)

**Chargement** : `GET /api/totp/setup` → affiche QR code SVG + code Base32 (saisie manuelle) + lien `otpauth://`.

**Étape 1** : Scanner le QR code.
**Étape 2** : Confirmer avec le premier code à 6 chiffres → `POST /api/totp/confirmer`.

- Code correct → redirect `/parametres?succes=totp-active#compte` + toast "TOTP activé"
- Code incorrect → toast erreur + possibilité de regénérer (nouveau GET setup)
- Session expirée → retour sur la page (GET setup auto-relancé)

Bouton "Annuler" → retour `/parametres#compte`.

## Endpoints REST implémentés (v2.2.0)

**`ParametresRestController`** (`/api/parametres`) :

- `GET /api/parametres/stats` → compteurs artistes + salles
- `POST /api/parametres/email-change` → flux de confirmation email
- `GET /api/parametres/confirmer-email?token=...` → valide + redirige vers `/parametres?succes=email-confirme#compte`

**`TotpEnrollmentController`** (`/api/totp`) :

- `GET /api/totp/setup` → génère secret + QR code SVG
- `POST /api/totp/confirmer` → confirme enrollment
- `POST /api/totp/desactiver` → désactive TOTP

## Tests E2E

Fichier : `e2e/tests/e2e/parametres.e2e.ts`

Scénarios couverts (173 tests, 5 navigateurs) :

- Navigation entre les 4 onglets via hash (desktop)
- Modification du nom d'affichage (avec restauration)
- Identifiant : trop court, caractères invalides, valide (API)
- Mot de passe : mauvais actuel, nouveau trop court (API — le succès invaliderait la session)
- Changement de thème (sombre → auto, clair → auto)
- Départements : code inconnu → toast avertissement, code valide (API)
- Toggle filtre disponibles (UI + API)
- Export préférences (content-type, content-disposition, structure JSON)
- Import préférences : JSON invalide, sans session
- Suppression de compte : dialog désactivé sans texte, actif avec "supprimer", annulation
- Page TOTP enrollment : formulaire + QR code visibles, bouton annuler
- API TOTP : setup (secret + QR), code invalide → 400
- API push : disponibilité VAPID, endpoint vide → 400, sans session → 401

## Migration terminée

`ParametresViewController` supprimé (2026-06-05). `GET /parametres` servi par `SpaFallbackController` → `index.html` → Vue Router.
