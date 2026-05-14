# Sources de données

## Tableau des sources

| Source                    | Méthode                         | Statut                                                                                                                                                      |
| ------------------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ticketmaster Discovery v2 | API officielle (clé `.env`)     | Actif — Core                                                                                                                                                |
| Eventim France            | API publique reverse-engineered | Actif — Core                                                                                                                                                |
| Deezer Search API         | API publique, sans clé          | Actif — autocomplete artiste (`/artistes`), classement par `nb_fan`                                                                                         |
| MusicBrainz               | API officielle                  | Bloqué — IP SFR (`109.7.245.24`) blacklistée par Cloudflare depuis avril 2026 (dommage collatéral bots IA). Utilisé dans le resolver worker mais inopérant. |
| Bandsintown               | API gratuite (app_id `.env`)    | Abandonné — HTTP 401 depuis 2026-04-10. API free tier inaccessible sans contrat partenaire. (issue #65)                                                     |
| Fnac Spectacles           | —                               | Abandonné — Cloudflare JS challenge, timeout même Playwright                                                                                                |
| Shotgun.live              | —                               | Abandonné — hors scope. Décision #19 : TM + Eventim suffisants, pas de nouvelle source.                                                                     |
| Dice.fm                   | —                               | Abandonné — hors scope. Décision #19 : TM + Eventim suffisants, pas de nouvelle source.                                                                     |

## Ticketmaster Discovery v2

- Clé API dans `app_config` (configurable depuis `/admin`) : `TICKETMASTER_API_KEY`
- Classifications envoyées à l'API : `music`, `opera`, `musical` — `theatre` exclu (spectacles sans artiste TM, inflatent les totaux de `fetchRegion` sans produire de concerts utilisables)
- **Normalisation** : avec `locale=fr`, TM retourne les segments en français (`"musique"`, `"arts et théâtre"`, `"opéra"`, `"comédie musicale"`). `normaliserClassification()` dans `ticketmaster.ts` les remapppe vers leurs équivalents anglais avant persistance en base.
- Fetch par artiste (`attractionId`) et par région (département)
- Batching : lots de 20 `attractionId` pour `fetch:artistes:batch`
- Cache Redis des `attractionId` : `strapontin:tm:attraction:{artisteNorm}` — TTL 7 jours

### Centroïdes et rayons des départements (CENTRES_DEPT)

La table `CENTRES_DEPT` dans `packages/sources/src/ticketmaster.ts` contient la latitude/longitude du centroïde **et le rayon de recherche** de chacun des 95 départements métropolitains (01–95, y compris `"20"` pour la Corse). Ces données servent de paramètre `geoPoint` + `radius` pour les appels `fetchRegion`.

**Génération** : script one-shot `scripts/fetch-bboxes-depts.mjs` — interroge Nominatim (`nominatim.openstreetmap.org`) pour obtenir la bounding box OSM de chaque département (`class=boundary && type=administrative`). Le centroïde est le centre du bbox ; le rayon est la demi-diagonale (`Math.ceil(√(dLat² + dLng²) / 2)` en km), ce qui garantit que les coins du département restent dans le rayon.

Le code `"20"` représente la Corse entière (bbox union de 2A + 2B). Les codes corses sont normalisés en `"20"` à la saisie utilisateur.

La table est statique dans le code — pas besoin de relancer le script sauf modification des limites administratives d'un département.

### Casse des noms de salles

L'API TM Events (et Venues) retourne les noms de salles en TOUT MAJUSCULE pour les événements France. Deux couches corrigent ce problème :

**Couche 1 — déduplication** : quand TM et Eventim couvrent le même concert, le nom de salle **et le nom d'artiste** retenus sont ceux avec le plus de diacritiques — Eventim retourne les noms avec accents et casse correcte. L'artiste est désormais choisi indépendamment du gagnant global (comme la salle), évitant la perte d'accent quand TM est plus complet qu'Eventim.

**Couche 2 — source TM** : `mapEvenement()` applique un title-case français (`normaliserCasse`) sur les noms tout-majuscule avant de retourner le concert. Les articles courants (de, du, le, la, les…) restent en minuscules. La lettre suivant une apostrophe (droite `'` ou typographique `'`) est également capitalisée (`L'OLYMPIA` → `L'Olympia`). Les accents ne sont pas restaurés pour les concerts couverts uniquement par TM (information perdue dans le tout-majuscule).

**Couche 3 — resolver MusicBrainz/Deezer** : pour tous les noms d'artistes après déduplication, le worker résout le nom canonique via MusicBrainz (score ≥ 90) puis Deezer en fallback (résultat validé par similitude ≥ 0.7 pour éviter un résultat hors-sujet). Timeout réseau 8 s sur chaque requête. Les résultats sont toujours mis en cache Redis (`strapontin:nom:canonique:artiste:{norm}`, TTL 7 jours), y compris quand le nom n'a pas changé (évite les appels répétés à chaque cron). Appliquée dans les jobs `fetch:artiste`, `fetch:artistes:batch`, `fetch:region` et `fetch:salle`. Limite : si Deezer lui-même retourne un nom en tout-majuscule (ex. certains artistes indexés en caps sur Deezer), le résultat est mis en cache tel quel.

### Pagination et taille de page

| Appel                                 | Taille de page | Pagination                                                     |
| ------------------------------------- | -------------- | -------------------------------------------------------------- |
| `fetchArtiste` (1 artiste)            | 200 (max TM)   | Non (rarement > 200 concerts FR)                               |
| `fetchSalle` (1 salle)                | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) — limite TM offset |
| `fetchArtistesBatch` (lots de 20 IDs) | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) — limite TM offset |
| `fetchRegion` (par département)       | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) — limite TM offset |

La limite est 5 pages (offset max 1 000 = 5 × 200) : l'API TM retourne HTTP 400 au-delà de cet offset. `fetchToutesPages` lit `totalPages` depuis la première réponse et ajuste dynamiquement la borne (`min(totalPages, NB_PAGES_MAX)`). Un log `warn` est émis si `totalElements` dépasse la capacité (> 1 000 concerts).

La pagination boucle sur les pages suivantes si `total > size`, avec un délai de 250ms entre chaque page pour respecter le rate limit TM (5 req/s). `fetchSalle` ajoute un délai supplémentaire de 200ms après chaque salle pour éviter le burst rate limit lors de l'exécution séquentielle de plusieurs `fetch:salle`.

`fetchArtiste` et `fetchSalle` sont passés de `size=20` à `size=200` pour éviter de rater des concerts lorsqu'un artiste ou une salle a plus de 20 événements à venir en France.

### Fenêtre temporelle

`fetchRegion` et `fetchSalle` limitent les résultats aux **6 prochains mois** via les paramètres `startDateTime` (maintenant) et `endDateTime` (maintenant + 6 mois). Cela réduit le volume de réponses TM et évite de stocker des événements trop lointains pour des recherches géographiques ou par lieu.

`fetchArtiste` et `fetchArtistesBatch` n'ont **pas de limite de date** : un concert à 18 mois pour un artiste explicitement suivi reste pertinent pour l'utilisateur.

### Guard quota

Avant chaque `fetch:artistes:batch` et `fetch:region`, le quota TM est lu depuis Redis (`strapontin:tm:quota`) :

- `dispo < 200` → log `warn` (quota faible)
- `dispo < 10` → log `error` + annulation du job (quota épuisé)

Le quota se réinitialise toutes les 24h côté TM.

Les réponses HTTP **429** de TM correspondent à un rate-limit par seconde (5 req/s) et retournent un header `Rate-Limit: 5`. Ces valeurs sont distinctes du quota quotidien (5 000 requêtes/jour) et ne doivent pas être stockées comme quota journalier. Le worker ignore les headers de réponse 429 : seules les réponses 200 mettent à jour `strapontin:tm:quota`.

### Paramètre de géolocalisation (`geoPoint`)

L'API TM accepte deux paramètres pour les recherches géographiques :

- `latlong` (déprécié) — ancienne syntaxe `lat,lng`
- `geoPoint` (actif) — nouvelle syntaxe recommandée

`fetchRegion` utilise `geoPoint` depuis le ticket **#230** (migration depuis `latlong`).

## Eventim France

- API publique, aucune clé nécessaire
- Recherche artiste en 2 étapes :
  1. `/attractions?search_term=nom` → récupère l'`attractionId` — correspondance exacte via `normaliserTexte()` (accent-insensible), fallback sur le premier résultat
  2. `/products?attraction_ids=id` → récupère les événements
- Fetch région également supporté
- Timeout réseau : `AbortSignal.timeout(15_000)` sur chaque appel `fetch` (attractions, products par attraction, products par région)

### Nom d'artiste Eventim — extraction depuis le titre

Le champ `produit["name"]` retourné par l'API Eventim est le **titre de l'événement** (ex : `"Coldplay - Music Of The Spheres World Tour"`), pas le nom de l'artiste. Dans `mapProduit()` :

- Pour `fetchArtiste` : `artisteFallback = nom` (le nom recherché) est passé par l'appelant — utilisé directement comme nom d'artiste.
- Pour `fetchRegion` : pas de fallback disponible — `extraireNomArtiste(titre)` tronque le titre avant le premier séparateur ` - ` ou ` : `. Si aucun séparateur n'est trouvé, le titre entier est utilisé (heuristique de dernier recours).

Cette approche réduit les doublons inter-sources lors de la fusion TM/Eventim : l'artiste Eventim correspond désormais mieux à l'`artiste_norm` TM.

## Deezer Search API — autocomplete artiste

Utilisé exclusivement dans la page `/artistes` pour proposer des suggestions lors de la saisie (≥ 2 caractères).

- API publique, sans clé, sans auth : `https://api.deezer.com/search/artist?q={terme}&limit=6`
- Résultats triés par `nb_fan` décroissant — les artistes les plus populaires apparaissent en premier
- Déduplication via `normaliserTexte()` — évite les doublons accent/sans-accent dans les suggestions
- Timeout 5 s, erreurs loggées (pino `warn`) — dégradation gracieuse si Deezer est indisponible
- Complémente la recherche en base : si la base retourne moins de 3 résultats, Deezer est interrogé pour compléter

### Recherche en base accent-insensible

La recherche en base utilise `concerts.artiste_norm` (colonne pré-normalisée) avec `like('%terme_normalisé%')` — `normaliserTexte()` est appliquée sur le terme de recherche avant la requête. Cela garantit que « Etienne Daho » trouve « Étienne Daho » et vice-versa.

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

Les événements dont le nom d'artiste produit un `artiste_norm` vide après normalisation (scripts non-latins comme l'arabe ou le cyrillique, ou séparateurs typographiques comme `– – –`) sont rejetés dans `persisterConcerts` avec un log `warn` — ils ne sont pas insérés en base.

### Réconciliation des salles (`reconcilierSalles`)

`persisterConcerts()` exécute deux passes avant chaque lot d'upsert pour éviter les doublons de salle.

**Passe 1 — intra-lot** : TM peut retourner le même événement avec deux noms de salle légèrement différents dans un même lot (ex. `"salle pleyel"` / `"salle pleyel paris 08"`). Pour chaque groupe `(artiste_norm, date)`, si deux `salle_norm` distincts vérifient `estDoublonSalle` (similarité ≥ 0.5 ou containment ≥ 4 chars), le plus long est retenu comme canonique. Les deux concerts sont alors fusionnés à l'étape d'upsert.

**Passe 2 — contre la base** : interroge la base pour tous les concerts ayant le même `(artiste_norm, date)` que les concerts entrants. Si un concert entrant a un `salle_norm` sémantiquement identique à un existant, son `salle_norm` est réécrit pour correspondre à l'existant. L'upsert frappe alors le conflict attendu et met à jour le row au lieu d'en créer un nouveau.

Exemple : `fetch:artiste` a inséré `salle_norm = "galaxie"` ; `fetch:region` apporte `"le galaxie amne ville"`. Le containment détecte que `"galaxie"` ⊂ `"le galaxie amne ville"` → `salle_norm` réécrit en `"galaxie"` avant l'upsert.

Seul `salle_norm` (clé de conflit) est réécrit ; `salle` (nom d'affichage) est conservé, laissant la règle casse-mixte de l'upsert choisir le meilleur libellé.

### Upsert — préférences en cas de conflit

Clé de conflit : `(artiste_norm, date, salle_norm)`. En cas de doublon :

- **`artiste`** : version avec diacritiques préférée (ex. "Julien Doré" conservé face à "Julien Dore")
- **`salle`** : casse mixte préférée sur tout-majuscule (ex. "Accor Arena" remplace "ACCOR ARENA")

### `recalculerMatches` — matching salle normalisé

Le matching des salles suivies utilise `concerts.salle_norm` (insensible à la casse et aux accents) et non `concerts.salle`. TM retourne le même lieu avec des casses différentes selon le type d'appel ; le matching sur `salle_norm` évite les faux doublons dans `user_matches`.
