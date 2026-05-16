# Routes applicatives

Toutes les routes applicatives sont gérées par des contrôleurs Spring Boot (suffixe `ViewController` pour les vues Thymeleaf, `Controller` pour l'API REST). Les templates sont dans `java/web/src/main/resources/templates/`.

Routes publiques (hors garde d'auth) : `/login`, `/forgot-password`, `/reset-password`, `/setup`, `/actuator/health`. La route `/first-login` requiert une session mais est accessible même si `must_change_credentials = true`.

## Routes principales

| Route          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/`            | **Accueil** — prochains concerts des artistes suivis (JOIN `user_artistes`), groupés en tournées. Badge "Tournée · N dates" si ≥ 2 concerts à venir pour un artiste. Bouton "Masquer" sur chaque concert : pose `masque_le` dans `user_matches`, le concert disparaît de l'Accueil mais reste visible dans `/spectacles`. État vide contextuel : si aucun artiste ni salle n'est suivi, message de bienvenue + boutons vers `/artistes` et `/salles` ; sinon message indiquant le prochain rafraîchissement. |
| `/spectacles`  | **Mes spectacles** — concerts issus de `user_matches` (artistes + salles suivis). Chips : Mes artistes / Mes salles / 15 prochains jours / **Indisponibles** / tri. Filtres : classification, genre, artiste, mois, budget. Chip "Indisponibles" (`?indisponibles=1`) affiche les concerts complets/annulés. Chip "Masqués" affiche les concerts masqués depuis l'Accueil avec bouton "Réafficher" (remet `masque_le` à `NULL`). |
| `/decouverte`  | **Découverte** — tous les concerts en base. Chips département, catégories, genres, tri. Filtres mois, budget. Bannière si dept non fetchée récemment : tooltip avec timestamp issu de `concerts.updated_at`, actions Actualiser / Ajouter aux prefs. |
| `/artistes`    | Recherche Deezer + DB → suggestions avec nom canonique → suivre / supprimer. Déclenche `FetchArtisteJob` immédiatement à l'ajout. |
| `/salles`      | Recherche DB (ILIKE) + Ticketmaster Venues → suggestions → suivre / supprimer + saisie libre. Déclenche `FetchSalleJob` si `tmVenueId` présent. |
| `/parametres`  | Préférences en 4 sections : Préférences (depts, filtre disponibles, thème), Notifications (email + types), Compte (nom, email, identifiant, mot de passe), Données (export JSON / import JSON, suppression de compte). |
| `/aide`        | Guide d'utilisation, RGPD, licence MIT, formulaire "Signaler un problème" (bug / suggestion / question — envoi email via Resend). Accessible depuis la sidebar desktop. Lien vers `/changelog`. |
| `/changelog`   | Page statique : liste des nouveautés par version. Accessible depuis la sidebar et le bas de `/aide`. |
| `/admin`       | Invitation par email (username + mdp temporaires générés, flag `must_change_credentials = true`) + liste + suppression + modification (nom, email) + réinitialisation mot de passe (lien reset envoyé par email via Resend). Badge "premier login en attente". Quota TM. **Section Configuration** : modification des clés (`TICKETMASTER_API_KEY`, `RESEND_API_KEY`, `CONTACT_EMAIL`, `PUBLIC_BASE_URL`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`) — chiffrées en base. `CONTACT_EMAIL` et `PUBLIC_BASE_URL` affichées en clair ; les autres masquées. Bouton **Générer** sur `VAPID_PUBLIC_KEY`. **Logs système** : table `logs_admin` (200 dernières entrées). Stats jobs Quartz. Réservé `role=admin`. |
| `/setup`       | Création du premier compte admin (nom, identifiant, email, mot de passe 12 chars min). Accessible uniquement si 0 users en base — redirige vers `/login` sinon. |
| `/login`       | Authentification par identifiant (username) / password — insensible à la casse. |
| `/first-login` | Première connexion : choix du nom, identifiant et nouveau mot de passe (12 chars min). Redirection automatique si `must_change_credentials = true`. Flag → `false` après validation. |
| `/actuator/health` | `GET` — vérifie la DB (`SELECT 1`). Retourne `{"status":"UP"}` (200) ou 503. Hors garde d'auth. |

## API routes

| Route                          | Méthode | Description                                                                                    |
| ------------------------------ | ------- | ---------------------------------------------------------------------------------------------- |
| `/api/preferences`             | `GET`   | Télécharge `strapontin-preferences-YYYY-MM-DD.json`. Protégé par session.                     |
| `/api/preferences/importer`    | `POST`  | Import multipart JSON. Params : `fichier`, `mode` (fusionner/ecraser), `importerConfig`.      |
| `/api/push`                    | `GET`   | Retourne `{ disponible, clePublique }`. Public (clé VAPID pour le service worker).            |
| `/api/push`                    | `POST`  | Enregistre un abonnement push. Requiert session. Cap 10 par utilisateur.                      |
| `/api/push`                    | `DELETE`| Supprime un abonnement push par endpoint.                                                      |
| `/api/auth/login`              | `POST`  | Auth REST (JSON). Identique au form login — retourne cookie SESSION.                          |
| `/api/auth/forgot-password`    | `POST`  | Demande de reset mot de passe.                                                                 |
| `/api/auth/reset-password`     | `POST`  | Réinitialisation du mot de passe via token.                                                   |
| `/api/admin/**`                | —       | Endpoints admin (voir `AdminController`). Réservé `role=admin`.                               |

## Affichage tournées (`/`)

Les concerts sont regroupés par artiste dans `AccueilController`. Si un artiste a ≥ 2 concerts à venir, un badge "Tournée · N dates" s'affiche. Chaque ligne de concert conserve son propre lien "Billets" (si `url` disponible).

## Densité d'affichage

- **Vue cartes** (défaut) — artiste + date + salle
- **Vue tableau** (desktop) — disponible sur `/spectacles` et `/decouverte`
