# Routes applicatives

Toutes les routes sont sous `apps/web/src/routes/(app)/` (layout avec sidebar + bottom nav).
Les routes publiques (hors garde d'auth) sont `/login`, `/setup` et `/health`.

## Routes principales

| Route         | Description                                                                                                                                                                                             |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/`           | **Accueil** — prochains concerts des artistes suivis (JOIN `user_artistes`), groupés en tournées. Badge "Tournée · N dates" si ≥ 2 concerts à venir pour un artiste.                                    |
| `/spectacles` | **Mes spectacles** — concerts issus de `user_matches` (artistes + salles suivis). Chips : Mes artistes / Mes salles / 15 prochains jours / tri. Filtres : classification, genre, artiste, mois, budget. |
| `/decouverte` | **Découverte** — tous les concerts en base. Chips département, catégories, genres, tri. Filtres mois, budget. Bannière si dept hors prefs (timestamp Redis + actions Actualiser / Ajouter aux prefs).   |
| `/artistes`   | Recherche MusicBrainz + DB → suggestions avec nom canonique → suivre / supprimer. Déclenche `fetch:artiste` immédiatement à l'ajout.                                                                    |
| `/salles`     | Recherche DB (ILIKE) + Ticketmaster Venues → suggestions → suivre / supprimer + saisie libre. Déclenche `fetch:salle` si `tmVenueId` présent.                                                           |
| `/parametres` | Préférences (`user_config` : depts, rayon, filtreDisponibles), thème, nom + mot de passe. Export JSON. Import JSON (fusionner / écraser).                                                               |
| `/admin`      | Création de comptes (mot de passe temporaire généré) + liste + suppression. Quota API Ticketmaster. Réservé `role=admin`.                                                                               |
| `/setup`      | Création du premier compte admin. Accessible uniquement si 0 users en base — redirige vers `/login` sinon.                                                                                              |
| `/login`      | Authentification email / password.                                                                                                                                                                      |
| `/health`     | `GET` — vérifie la DB (`SELECT 1`). Retourne `{"status":"ok"}` (200) ou 503. Hors garde d'auth.                                                                                                         |

## API routes

| Route              | Méthode | Description                                                               |
| ------------------ | ------- | ------------------------------------------------------------------------- |
| `/api/preferences` | `GET`   | Télécharge `strapontin-preferences-YYYY-MM-DD.json`. Protégé par session. |

## Affichage tournées (`/`)

Les concerts sont regroupés par artiste côté `+page.server.ts` (pas de table dédiée). Si un artiste a ≥ 2 concerts à venir, un badge "Tournée · N dates" s'affiche. Chaque ligne de concert conserve son propre lien "Billets" (si `url` disponible).

## Densité d'affichage

- **Vue cartes** (défaut, mobile + desktop) — artiste + date + salle, aérée
- **Vue tableau** (desktop uniquement, `lg:`) — disponible sur `/spectacles` et `/decouverte`
