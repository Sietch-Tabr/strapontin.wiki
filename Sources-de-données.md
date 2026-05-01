# Sources de données

## Tableau des sources

| Source                    | Méthode                         | Statut                                                                                                  |
| ------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Ticketmaster Discovery v2 | API officielle (clé `.env`)     | Actif — Core                                                                                            |
| Eventim France            | API publique reverse-engineered | Actif — Core                                                                                            |
| Shotgun.live              | Playwright + API interne JSON   | Phase 2                                                                                                 |
| Dice.fm                   | Scraping Playwright             | Phase 3                                                                                                 |
| Bandsintown               | API gratuite (app_id `.env`)    | Abandonné — HTTP 401 depuis 2026-04-10. API free tier inaccessible sans contrat partenaire. (issue #65) |
| Fnac Spectacles           | —                               | Abandonné — Cloudflare JS challenge, timeout même Playwright                                            |

## Ticketmaster Discovery v2

- Clé API dans `app_config` (configurable depuis `/admin`) : `TICKETMASTER_API_KEY`
- Classifications envoyées à l'API : `music`, `theatre`, `opera`, `musical`
- **Normalisation** : avec `locale=fr`, TM retourne les segments en français (`"musique"`, `"arts et théâtre"`, `"opéra"`, `"comédie musicale"`). `normaliserClassification()` dans `ticketmaster.ts` les remapppe vers leurs équivalents anglais avant persistance en base.
- Fetch par artiste (`attractionId`) et par région (département)
- Batching : lots de 20 `attractionId` pour `fetch:artistes:batch`
- Cache Redis des `attractionId` : `strapontin:tm:attraction:{artisteNorm}` — TTL 7 jours

### Centroïdes des départements (CENTRES_DEPT)

La table `CENTRES_DEPT` dans `packages/sources/src/ticketmaster.ts` contient la latitude/longitude du centroïde de chaque département métropolitain (01–95 + 20 pour la Corse). Ces coordonnées servent de point d'ancrage pour les appels `fetchRegion` (radius TM).

Les coordonnées ont été générées par le script one-shot `scripts/generer-centres-dept.ts` qui calcule la moyenne des centres de communes de chaque département via `geo.api.gouv.fr`. Le code `"20"` est la moyenne de 2A et 2B (les codes corses sont normalisés en `"20"` à la saisie utilisateur).

La table est statique dans le code — pas besoin de relancer le script sauf création d'un nouveau département.

### Casse des noms de salles

L'API TM Events (et Venues) retourne les noms de salles en TOUT MAJUSCULE pour les événements France. Deux couches corrigent ce problème :

**Couche 1 — déduplication** : quand TM et Eventim couvrent le même concert, le nom de salle **et le nom d'artiste** retenus sont ceux avec le plus de diacritiques — Eventim retourne les noms avec accents et casse correcte. L'artiste est désormais choisi indépendamment du gagnant global (comme la salle), évitant la perte d'accent quand TM est plus complet qu'Eventim.

**Couche 2 — source TM** : `mapEvenement()` applique un title-case français (`normaliserCasse`) sur les noms tout-majuscule avant de retourner le concert. Les articles courants (de, du, le, la, les…) restent en minuscules. La lettre suivant une apostrophe (droite `'` ou typographique `'`) est également capitalisée (`L'OLYMPIA` → `L'Olympia`). Les accents ne sont pas restaurés pour les concerts couverts uniquement par TM (information perdue dans le tout-majuscule).

**Couche 3 — resolver MusicBrainz/Deezer** : pour tous les noms d'artistes après déduplication, le worker résout le nom canonique via MusicBrainz (score ≥ 90) puis Deezer en fallback (résultat validé par similitude ≥ 0.7 pour éviter un résultat hors-sujet). Timeout réseau 8 s sur chaque requête. Les résultats sont toujours mis en cache Redis (`strapontin:nom:canonique:artiste:{norm}`, TTL 7 jours), y compris quand le nom n'a pas changé (évite les appels répétés à chaque cron). Appliquée dans les jobs `fetch:artiste`, `fetch:artistes:batch`, `fetch:region` et `fetch:salle`. Limite : si Deezer lui-même retourne un nom en tout-majuscule (ex. certains artistes indexés en caps sur Deezer), le résultat est mis en cache tel quel.

### Pagination et taille de page

| Appel                                 | Taille de page | Pagination                                 |
| ------------------------------------- | -------------- | ------------------------------------------ |
| `fetchArtiste` (1 artiste)            | 20             | Non (rarement > 20 concerts FR)            |
| `fetchSalle` (1 salle)                | 20             | Non (rarement > 20 concerts FR)            |
| `fetchArtistesBatch` (lots de 20 IDs) | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) |
| `fetchRegion` (par département)       | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) |

La pagination boucle sur les pages suivantes si `total > size`, avec un délai de 250ms entre chaque page pour respecter le rate limit TM (5 req/s).

### Guard quota

Avant chaque `fetch:artistes:batch` et `fetch:region`, le quota TM est lu depuis Redis (`strapontin:tm:quota`) :

- `dispo < 200` → log `warn` (quota faible)
- `dispo < 10` → log `error` + annulation du job (quota épuisé)

Le quota se réinitialise toutes les 24h côté TM.

## Eventim France

- API publique, aucune clé nécessaire
- Recherche artiste en 2 étapes :
  1. `/attractions?search_term=nom` → récupère l'`attractionId`
  2. `/products?attraction_ids=id` → récupère les événements
- Fetch région également supporté

## Dédoublonnage inter-sources (`packages/core`)

Les concerts issus de sources différentes sont fusionnés en deux passes :

### Passe 1 — exacte

Clé : `(artiste_normalisé, date, ville_normalisée)`

### Passe 2 — fuzzy

Clé : `(date, ville_normalisée)` avec similarité artiste ≥ 0.85 (SequenceMatcher)

### Fallback salle

Index secondaire sur `(date, salle_normalisée)` pour les cas où TM et Eventim donnent des villes différentes (ex. Stade de France, Arkea Arena, LDLC Arena).

### Normalisation

`normaliserVille()` supprime les accents et normalise les tirets avant comparaison.

### Sélection du meilleur représentant (`fusionner`)

Quand plusieurs doublons sont fusionnés, le concert retenu est celui avec le meilleur score de complétude (prix, heure, ville renseignés). L'artiste et la salle sont ensuite choisis **indépendamment** parmi tous les candidats du groupe : la valeur avec le plus de diacritiques est préférée dans les deux cas. Cela évite la perte d'accent lorsque TM est plus complet qu'Eventim pour un concert donné.

## Persistance en base (`apps/worker/persister.ts`)

### Nom d'artiste TM — résolution du fallback

TM retourne parfois des événements sans `_embedded.attractions`. `mapEvenement()` résout le nom d'artiste dans l'ordre :

1. `_embedded.attractions[0].name` (toujours préféré)
2. `artisteFallback` passé par l'appelant (`fetchArtiste(nom)`) — utilisé seulement si le titre de l'événement contient le nom de l'artiste (insensible à la casse). Sinon → `null` (faux positif rejeté). La recherche keyword TM est peu précise et peut retourner des événements sans rapport.
3. Sans attraction ni fallback (fetch:region, fetchArtistesBatch) → `null`. L'heuristique `split(" - ")` a été supprimée car elle produisait des faux artistes en base (mots français, titres de spectacles, noms de compétitions mal classifiés par TM).

Les concerts légitimes sans attractions dans les contextes sans fallback (batch, région) sont capturés par `fetchArtiste` et `fetchArtistesBatch` avec les données correctes.

### Réconciliation inter-jobs (`reconcilierSalles`)

Avant chaque lot d'upsert, `persisterConcerts()` interroge la base pour tous les concerts ayant le même `(artiste_norm, date)` que les concerts entrants. Si un concert entrant a un `salle_norm` différent mais sémantiquement identique à un existant (similarité ≥ 0.5 **ou** containment — l'un contient l'autre, longueur ≥ 4), son `salle_norm` est réécrit pour correspondre à l'existant. L'upsert frappe alors le conflict attendu et met à jour le row au lieu d'en créer un nouveau.

Exemple : `fetch:artiste` a inséré `salle_norm = "galaxie"` ; `fetch:region` apporte `"le galaxie amne ville"`. Le containment détecte que `"galaxie"` ⊂ `"le galaxie amne ville"` → `salle_norm` réécrit en `"galaxie"` avant l'upsert.

Seul `salle_norm` (clé de conflit) est réécrit ; `salle` (nom d'affichage) est conservé, laissant la règle casse-mixte de l'upsert choisir le meilleur libellé.

### Upsert — préférences en cas de conflit

Clé de conflit : `(artiste_norm, date, salle_norm)`. En cas de doublon :

- **`artiste`** : version avec diacritiques préférée (ex. "Julien Doré" conservé face à "Julien Dore")
- **`salle`** : casse mixte préférée sur tout-majuscule (ex. "Accor Arena" remplace "ACCOR ARENA")

### `recalculerMatches` — matching salle normalisé

Le matching des salles suivies utilise `concerts.salle_norm` (insensible à la casse et aux accents) et non `concerts.salle`. TM retourne le même lieu avec des casses différentes selon le type d'appel ; le matching sur `salle_norm` évite les faux doublons dans `user_matches`.
