# Routes applicatives

Toutes les routes sont sous `apps/web/src/routes/(app)/` (layout avec sidebar + bottom nav).
Les routes publiques (hors garde d'auth) sont `/login`, `/setup` et `/health`. La route `/first-login` requiert une session mais est accessible même si `must_change_credentials = true`.

## Routes principales

| Route          | Description                                                                                                                                                                                                                                                                                                                                             |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/`            | **Accueil** — prochains concerts des artistes suivis (JOIN `user_artistes`), groupés en tournées. Badge "Tournée · N dates" si ≥ 2 concerts à venir pour un artiste. État vide contextuel : si aucun artiste ni salle n'est suivi, message de bienvenue + boutons vers `/artistes` et `/salles` ; sinon message indiquant le prochain rafraîchissement. |
| `/spectacles`  | **Mes spectacles** — concerts issus de `user_matches` (artistes + salles suivis). Chips : Mes artistes / Mes salles / 15 prochains jours / tri. Filtres : classification, genre, artiste, mois, budget.                                                                                                                                                 |
| `/decouverte`  | **Découverte** — tous les concerts en base. Chips département, catégories, genres, tri. Filtres mois, budget. Bannière si dept hors prefs (timestamp Redis + actions Actualiser / Ajouter aux prefs).                                                                                                                                                   |
| `/artistes`    | Recherche MusicBrainz + DB → suggestions avec nom canonique → suivre / supprimer. Déclenche `fetch:artiste` immédiatement à l'ajout.                                                                                                                                                                                                                    |
| `/salles`      | Recherche DB (ILIKE) + Ticketmaster Venues → suggestions → suivre / supprimer + saisie libre. Déclenche `fetch:salle` si `tmVenueId` présent.                                                                                                                                                                                                           |
| `/parametres`  | Préférences en 5 sections (cards) : Mon compte (nom, email, identifiant, mot de passe), Recherche de concerts (depts, rayon, filtres), Notifications, Apparence (thème), Export / Import (JSON fusionner / écraser). Section "Zone de danger" : suppression du compte (RGPD art. 17, confirmation requise, suppression en cascade toutes données).                                                                                                                                                          |
| `/aide`        | Page statique : guide d'utilisation, RGPD (Règlement Général sur la Protection des Données), licence MIT. Accessible depuis la sidebar desktop et le drawer mobile. Lien vers `/changelog` en bas de page.                                                                                                                                              |
| `/changelog`   | Page statique : liste des nouveautés par version. Accessible depuis la sidebar desktop, le drawer mobile "···" et le bas de `/aide`.                                                                                                                                                                                                                    |
| `/admin`       | Invitation par email (username + mdp temporaires générés, flag `must_change_credentials = true`) + liste + suppression + modification (nom, email) + réinitialisation mot de passe (lien reset envoyé par email via Resend). Badge "premier login en attente". Quota TM. Réservé `role=admin`.                                                                                                                                                               |
| `/setup`       | Création du premier compte admin (nom, identifiant, email, mot de passe 12 chars min). Accessible uniquement si 0 users en base — redirige vers `/login` sinon.                                                                                                                                                                                         |
| `/login`       | Authentification par identifiant (username) / password — insensible à la casse.                                                                                                                                                                                                                                                                         |
| `/first-login` | Première connexion : choix du nom, identifiant et nouveau mot de passe (12 chars min). Redirection automatique si `must_change_credentials = true`. Flag → `false` après validation.                                                                                                                                                                    |
| `/health`      | `GET` — vérifie la DB (`SELECT 1`). Retourne `{"status":"ok"}` (200) ou 503. Hors garde d'auth.                                                                                                                                                                                                                                                         |

## API routes

| Route              | Méthode | Description                                                               |
| ------------------ | ------- | ------------------------------------------------------------------------- |
| `/api/preferences` | `GET`   | Télécharge `strapontin-preferences-YYYY-MM-DD.json`. Protégé par session. |

## Affichage tournées (`/`)

Les concerts sont regroupés par artiste côté `+page.server.ts` (pas de table dédiée). Si un artiste a ≥ 2 concerts à venir, un badge "Tournée · N dates" s'affiche. Chaque ligne de concert conserve son propre lien "Billets" (si `url` disponible).

## Densité d'affichage

- **Vue cartes** (défaut, mobile + desktop) — artiste + date + salle, aérée
- **Vue tableau** (desktop uniquement, `lg:`) — disponible sur `/spectacles` et `/decouverte`
