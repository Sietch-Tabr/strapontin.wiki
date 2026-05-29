# Sources de données

## Tableau des sources

| Source                    | Méthode                           | Statut                                                                                                                                                               |
| ------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ticketmaster Discovery v2 | API officielle (clé `app_config`) | Actif — Core                                                                                                                                                         |
| Eventim France            | API publique reverse-engineered   | Actif — Core                                                                                                                                                         |
| Deezer Search API         | API publique, sans clé            | Actif — autocomplete artiste (`/artistes`), classement par `nb_fan`                                                                                                  |
| MusicBrainz               | API officielle                    | Bloqué — IP SFR (`109.7.245.24`) blacklistée par Cloudflare depuis avril 2026 (dommage collatéral bots IA). Présent dans le code du module `sources` mais inopérant. |
| Bandsintown               | API gratuite                      | Abandonné — HTTP 401 depuis 2026-04-10. API free tier inaccessible sans contrat partenaire. (issue #65)                                                              |
| Fnac Spectacles           | —                                 | Abandonné — Cloudflare JS challenge, timeout même Playwright                                                                                                         |
| Shotgun.live              | —                                 | Abandonné — hors scope. Décision #19 : TM + Eventim suffisants, pas de nouvelle source.                                                                              |

## Ticketmaster Discovery v2

- Clé API dans `app_config` (configurable depuis `/admin`) : `TICKETMASTER_API_KEY`
- Classifications envoyées à l'API : `music`, `opera`, `musical` — `theatre` exclu
- **Normalisation** : avec `locale=fr`, TM retourne les segments en français. `normaliserClassification()` dans le module `sources` les remappe avant persistance en base
- Fetch par artiste (`attractionId`) et par région (département)
- Batching : lots de 20 `attractionId` pour `FetchArtistesBatchJob`
- Clé `app_config` `TM_QUOTA_JSON` : quota TM persisté en JSON brut (non chiffré)

**Classe Java** : `fr.strapontin.sources.ticketmaster.TicketmasterClient`

### Centroïdes et rayons des départements

La table `CENTRES_DEPT` dans le module `sources` contient la latitude/longitude du centroïde et le rayon de recherche de chacun des 95 départements métropolitains. Ces données servent de paramètre `geoPoint` + `radius` pour les appels `fetchRegion`.

**Génération** : script one-shot `scripts/fetch-bboxes-depts.mjs`. La table est statique dans le code.

### Casse des noms de salles

TM retourne les noms de salles en TOUT MAJUSCULE pour les événements France. Deux couches corrigent ce problème :

**Couche 1 — déduplication** : quand TM et Eventim couvrent le même concert, le nom de salle avec le plus de diacritiques est retenu (Eventim retourne les noms avec casse correcte).

**Couche 2 — source TM** : `mapEvenement()` applique un title-case français (`normaliserCasse`) sur les noms tout-majuscule. Les articles courants (de, du, le, la…) restent en minuscules. La lettre suivant une apostrophe est capitalisée (`L'OLYMPIA` → `L'Olympia`).

### Pagination et taille de page

| Appel                         | Taille de page | Pagination                                 |
| ----------------------------- | -------------- | ------------------------------------------ |
| `fetchArtiste` (1 artiste)    | 200 (max TM)   | Non (rarement > 200 concerts FR)           |
| `fetchSalle` (1 salle)        | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) |
| `fetchArtistesBatch` (20 IDs) | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) |
| `fetchRegion` (par dept)      | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) |

### Fenêtre temporelle

`fetchRegion` et `fetchSalle` limitent les résultats aux **6 prochains mois**. `fetchArtiste` et `fetchArtistesBatch` n'ont **pas de limite de date**.

### Guard quota

Avant chaque `FetchArtistesBatchJob` et `FetchRegionJob`, le quota TM est lu depuis `app_config` (`TM_QUOTA_JSON`) via `GestionQuotaTM`.

## Eventim France

- API publique, aucune clé nécessaire
- Recherche artiste en 2 étapes :
  1. `/attractions?search_term=nom` → récupère l'`attractionId`
  2. `/products?attraction_ids=id` → récupère les événements
- Fetch région également supporté
- Timeout réseau : 15 s par appel

**Classe Java** : `fr.strapontin.sources.eventim.EventimClient`

### Nom d'artiste Eventim — extraction depuis le titre

Le champ `name` retourné par Eventim est le **titre de l'événement** (ex. `"Coldplay - Music Of The Spheres World Tour"`). Dans `mapProduit()` :

- Pour `fetchArtiste` : le nom recherché est utilisé directement
- Pour `fetchRegion` : `extraireNomArtiste(titre)` tronque le titre avant le premier séparateur `-` ou `:`

## Deezer Search API — autocomplete artiste

Utilisé exclusivement dans la page `/artistes` pour proposer des suggestions lors de la saisie (≥ 2 caractères).

- API publique, sans clé, sans auth
- Résultats triés par `nb_fan` décroissant
- Timeout 5 s — dégradation gracieuse si Deezer est indisponible
- Complémente la recherche en base : si la base retourne moins de 3 résultats, Deezer est interrogé pour compléter

**Classe Java** : `fr.strapontin.sources.deezer.DeezerClient`

## Dédoublonnage inter-sources (`java/core`)

Les concerts issus de sources différentes sont fusionnés en deux passes.

### Passe 1 — exacte

Clé : `(artiste_normalisé, date, salle_normalisée)` — contrainte unique en base.

### Passe 2 — fuzzy

Clé : `(date, salle_normalisée)` avec similarité artiste ≥ 0.85 (SequenceMatcher).

### Fallback salle

Index secondaire sur `(date, salle_normalisée)` pour les cas où TM et Eventim donnent des villes différentes.

### Sélection du meilleur représentant

Quand plusieurs doublons sont fusionnés, le concert retenu est celui avec le meilleur score de complétude (prix, heure, ville renseignés). L'artiste et la salle sont choisis **indépendamment** parmi tous les candidats du groupe : la valeur avec le plus de diacritiques est préférée dans les deux cas.

**Classe Java** : `fr.strapontin.core.dedup.Deduplicateur`

```mermaid
flowchart LR
    TM[Ticketmaster] --> CB[ConcertBrut]
    EV[Eventim] --> CB
    CB --> PE["Passe exacte\n(artiste_norm, date, salle_norm)"]
    PE --> PF["Passe fuzzy\n(date, salle_norm)\nartiste ≥ 0.85"]
    PF --> MR["Sélection\nmeilleur représentant"]
    MR --> PC[PersisterConcerts\nupsert en base]
    PC --> RMJ[RecalculerMatchesJob]
```

## Persistance en base (`java/worker`)

### Upsert — préférences en cas de conflit

Clé de conflit : `(artiste_norm, date, salle_norm)`. En cas de doublon :

- **`artiste`** : version avec diacritiques préférée
- **`salle`** : casse mixte préférée sur tout-majuscule

### Nettoyage des doublons par URL

Après chaque upsert, `supprimerDoublonsParUrl` élimine les doublons créés par un renommage canonique d'artiste : si le même concert existe deux fois avec des `artiste_norm` différents mais la même `(source, url, date, heure)`, l'entrée la plus ancienne est supprimée.

**Attention — concerts de résidence TM** : Ticketmaster assigne la même URL à toutes les dates d'une résidence (ex. Slimane à la Salle Pleyel — 20 dates, 2 URLs). La condition `c1.date = c2.date AND c1.heure IS NOT DISTINCT FROM c2.heure` dans la requête garantit que seuls de vrais doublons (même date) sont supprimés, pas des dates distinctes d'une même série.

### `recalculerMatches` — matching salle normalisé

Le matching des salles suivies utilise `concerts.salle_norm` (insensible à la casse et aux accents) et non `concerts.salle`.

**Classe Java** : `fr.strapontin.worker.persister.PersisterConcerts` + `RecalculerMatchesService`
