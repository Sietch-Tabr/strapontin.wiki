# Architecture

## Structure du monorepo

```
strapontin/
├── java/
│   ├── pom.xml          ← parent BOM (Java 25, Spring Boot 4.1.0)
│   ├── core/            ← normalisation, dédoublonnage, types partagés
│   ├── sources/         ← clients Ticketmaster, Eventim, Deezer
│   ├── web/             ← Spring Boot REST API + Vue 3 SPA (port 8080)
│   └── worker/          ← Spring Boot + Quartz (port 8081)
├── front/               ← sources Vue 3 + Vite (build → java/web/src/main/resources/static/)
└── scripts/
    ├── provision.sh         ← provisionnement LXC (Proxmox)
    └── update.sh            ← restart services + healthcheck (Woodpecker sur prod, manuel sur dev)
```

## Flux de données

```mermaid
flowchart LR
    TM[Ticketmaster API] -->|fetch| W
    EV[Eventim France] -->|fetch| W
    DT[web.digitick.com] -->|scraping HTML| W
    W["Worker (Quartz)\nnormalisation · dédoublonnage\nrecalcul matches"] --> DB[(PostgreSQL)]
    DB --> API["API REST (Spring Boot)"]
    API --> FE["Frontend Vue 3 SPA\njamais d'appel API tiers direct"]
```

**Principe fondamental** : pré-fetch en arrière-plan, jamais d'appel API depuis le browser. Le frontend lit uniquement la base de données.

## Jobs Quartz

| Job                         | Déclenchement                         | Description                                                                                                                                                                             |
| --------------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `FetchArtistesBatchJob`     | Ajout artiste + cron adaptatif (H:00) | Fetch TM en lots de 20 attractionIds — l'ajout d'un artiste (`POST /trigger/artiste`) déclenche ce **même** job batch générique, pas un job dédié par artiste (voir section ci-dessous) |
| `FetchRegionJob`            | Cron adaptatif (H:30) + manuel        | Fetch TM + Eventim par département                                                                                                                                                      |
| `FetchSallesAllJob`         | Cron adaptatif (H:30)                 | Fetch périodique de **toutes** les salles avec sources configurées (v2.4.0, #720)                                                                                                       |
| `FetchSalleJob`             | Ajout salle + déclenchement API       | Fetch TM par `venueId` + Digitick par slug (source-agnostique via `SourceConcerts`)                                                                                                     |
| `RecalculerMatchesJob`      | Cron adaptatif (H:00)                 | Recalcule `user_matches` en parallèle (threads virtuels, 1 transaction par user)                                                                                                        |
| `PurgerConcertsJob`         | Cron quotidien (minuit)               | Supprime concerts passés depuis > 7 jours                                                                                                                                               |
| `PurgerSallesJob`           | Cron quotidien (0h05)                 | Supprime salles orphelines (sans concerts futurs, sans users, sans slug Digitick)                                                                                                       |
| `PurgerArtistesJob`         | Cron quotidien (0h06)                 | Supprime artistes orphelins (sans concerts futurs ni users)                                                                                                                             |
| `ReconciliationNocturneJob` | Cron quotidien (3h)                   | Health-check/redécouverte des IDs TM suspects + enrichissement Wikidata/OSM/Deezer (v2.6.0, #706)                                                                                       |

**Cron adaptatif (v2.4.0, #721)** — expression Quartz : `0 0 1,5,7,9,11,13,15,17,19,21,23 * * ?`

- **Nuit (00h-07h)** : 01h, 05h — 2 cycles (~4h d'intervalle)
- **Journée (07h-23h)** : toutes les 2h (07h, 09h, 11h, 13h, 15h, 17h, 19h, 21h, 23h)

Total : 11 cycles/jour (vs 12 en rythme fixe 2h). Aligné sur les heures de publication TM/Eventim.

```mermaid
flowchart TD
    UA[Ajout artiste] --> FABJ[FetchArtistesBatchJob]
    US[Ajout salle] --> FSJ[FetchSalleJob]
    CADAPT["Cron adaptatif\n(11 cycles/jour)"] -->|H:00| FABJ
    CADAPT -->|H:30| FRJ[FetchRegionJob]
    CADAPT -->|H:30| FSAJ[FetchSallesAllJob]
    CADAPT -->|H:00| RMJ[RecalculerMatchesJob]
    MAN[Manuel] --> FRJ
    CMIN[Cron minuit] --> PCJ[PurgerConcertsJob]
    PCJ --> PSJ[PurgerSallesJob]
    PSJ --> PAJ[PurgerArtistesJob]
    FABJ --> RMJ
    FSJ --> RMJ
    FRJ --> RMJ
    FSAJ --> RMJ
```

### Concurrence

Max 2 jobs simultanés configuré dans le ThreadPool Quartz — 3 provoquait des 429 TM lors de la collision `FetchRegionJob` + `FetchSalleJob` (burst > 5 req/s malgré les délais internes de 250 ms).

### Paramètres du Worker

| Paramètre                        | Valeur | Raison                                                                                                                                                                                            |
| -------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `concurrency` (ThreadPool)       | 2      | Traitement de 2 jobs en parallèle ; 3 provoquait des 429 TM lors de la collision region + salle                                                                                                   |
| `TAILLE_LOT` (persisterConcerts) | 500    | Découpe en lots de 500 ; chaque lot fait **un** upsert multi-lignes `INSERT … VALUES (…),(…),… ON CONFLICT … RETURNING` — soit ~3 requêtes d'upsert pour 1 400 concerts (au lieu d'une par ligne) |

### Fetch déclenché à l'ajout d'un artiste

`ArtisteService.ajouter` (module web) appelle `POST http://localhost:8081/trigger/artiste` (asynchrone, après commit de la transaction — voir #786/#788). `TriggerController./trigger/artiste` (module worker) déclenche **le même** `FetchArtistesBatchJob` générique que le cron adaptatif (11 cycles/jour) : celui-ci refetch **tous** les artistes suivis du système, pas seulement celui qui vient d'être ajouté.

Pas de vérification de fraîcheur (`updated_at`) avant déclenchement, pas de déduplication par artiste — uniquement la garde `@DisallowConcurrentExecution` du job batch entier (deux déclenchements rapprochés ne lancent pas deux exécutions concurrentes, mais n'évitent pas un refetch complet à chaque ajout).

### Quota Ticketmaster

Persisté dans `app_config` (clé `TM_QUOTA_JSON`, JSON brut non chiffré — contrairement aux autres clés). Survit aux redémarrages.

Seuils de protection dans le worker :

| Seuil                              | Effet                                                                                                                                                                                                                                                           |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dispo < 500` (`SEUIL_QUOTA_CRON`) | Jobs cron (`FetchArtistesBatchJob`, `FetchRegionJob`) suspendus à la planification — l'action utilisateur `FetchSalleJob` continue ; le déclenchement `FetchArtistesBatchJob` à l'ajout d'un artiste est soumis à la même garde de quota que son exécution cron |
| `dispo < 200` (`SEUIL_QUOTA_WARN`) | Avertissement jaune dans `/admin`, log warn                                                                                                                                                                                                                     |
| `dispo < 50` (`SEUIL_QUOTA_ABORT`) | Tous les jobs TM annulés à l'exécution, alerte rouge dans `/admin`                                                                                                                                                                                              |

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Normal
    Normal --> CronSuspendu : dispo < 500
    CronSuspendu --> Normal : dispo ≥ 500
    CronSuspendu --> Warn : dispo < 200
    Warn --> CronSuspendu : dispo ≥ 200
    Warn --> Abort : dispo < 50
    Abort --> Warn : dispo ≥ 50

    Normal : Normal
    CronSuspendu : CRON_SUSPENDED\nJobs cron suspendus
    Warn : WARN\nAvertissement jaune /admin
    Abort : ABORT\nTous les jobs TM annulés
```

## Persistance des stats de jobs

Chaque exécution de job enregistre ses stats dans la table `fetch_jobs` :

| Colonne         | Description                                |
| --------------- | ------------------------------------------ |
| `type_job`      | Identifiant du type de job                 |
| `derniere_exec` | Timestamp de la dernière exécution         |
| `duree_ms`      | Durée en millisecondes                     |
| `nb_inseres`    | Concerts nouvellement insérés              |
| `nb_mis_a_jour` | Concerts mis à jour                        |
| `erreur`        | Message d'erreur si échec (null si succès) |

## Interface sources (`sources`) — v2.3.1 / ticket #612

> **Note (v2.7.0 lot 6, #915)** : `WorkerService` (939L) a été scindé en `WorkerStatsService` (stats + bilans de panne, dont `enregistrerStatJob`/`remonterBilan*`), `WorkerFetchService` (`executerFetchArtistesBatch`/`executerFetchRegion`/`executerFetchSalle`/`executerFetchSallesAll`), `WorkerPurgeService` (`executerPurgerConcerts`/`Salles`/`Artistes`/`LogsAdmin`) et `WorkerRevocationService` (`executerRevoquerAdmins`). `WorkerService` ne porte plus que le recalcul de matches et la réconciliation nocturne. Les méthodes citées ci-dessous par leur ancien nom de classe restent comportementalement identiques, seule leur localisation a changé.

`WorkerService` est source-agnostique depuis v2.3.1 : ajouter une source = créer une classe + déclarer un bean Spring, sans toucher l'orchestrateur.

```java
// contrat minimal — toutes les méthodes ont une implémentation default vide
interface SourceConcerts {
    String nom();                                                     // ex. "ticketmaster"
    default List<ConcertBrut> fetchArtiste(String nom) { … }
    default boolean accepteIdentifiantSalle(String id) { return false; }
    default List<ConcertBrut> fetchSalle(String identifiant) { … }   // identifiant préfixé ex. "tm:rZFSnyZdFvA"
    default List<ConcertBrut> fetchRegion(List<String> depts, List<String> classifs) { … }
}

// extension pour le fetch groupé TM (×20 d'économie de quota)
interface SourceAvecFetchLot extends SourceConcerts {
    List<ConcertBrut> fetchArtistesLot(List<String> attractionIds);
}
```

Implémentations :

| Classe               | Interface            | Préfixe identifiant salle  |
| -------------------- | -------------------- | -------------------------- |
| `TicketmasterSource` | `SourceAvecFetchLot` | `"tm:"`                    |
| `EventimSource`      | `SourceConcerts`     | aucun (pas de fetch salle) |

Les identifiants de salle sont préfixés par la source (`"tm:rZFSnyZdFvA"`). `FetchSalleJob` reçoit une liste virgule-séparée (`CLE_IDENTIFIANTS`) et `WorkerService.executerFetchSalle` dispatche par `accepteIdentifiantSalle`.

⚠️ **Mismatch de préfixe TM corrigé en v2.7.1 (#966)** : `TicketmasterSource.accepteIdentifiantSalle`/`fetchSalle` n'ont toujours accepté que le préfixe abrégé `"tm:"` (`TicketmasterSource.PREFIXE_IDENTIFIANT`), mais les deux endroits qui construisaient l'identifiant à partir de `salle_sources.source` — `SalleRepository.lireIdentifiantsSources` (déclenchement à l'ajout d'une salle) et la requête SQL de `WorkerFetchService.executerFetchSallesAll` (job périodique) — utilisaient la valeur canonique brute de la colonne, `"ticketmaster:"`. Résultat : `TicketmasterSource.fetchSalle` n'était **jamais** invoqué, ni par le cron `fetch:salles:all` (11×/jour) ni à l'ajout d'une salle TM — confirmé en prod (chaque cycle retournait `bruts=0` pour la quasi-totalité des lots de 20 salles) et par `salle_sources` (256 lignes `ticketmaster`, `nb_zero_consecutifs` figé à 0 car jamais incrémenté — le suivi de santé n'entrait jamais dans la branche concernée). `EventimSource` n'implémente de toute façon pas `fetchSalle` (pas d'endpoint par venue) ; `DigitickSource` n'était pas affecté car son `nom()` ("digitick") égale déjà son préfixe attendu, coïncidence qui masquait le bug depuis son introduction. Corrigé en traduisant `"ticketmaster:"` → `"tm:"` aux deux points de construction plutôt qu'en changeant le contrat de `TicketmasterSource` (déjà documenté et testé ailleurs). C'était la vraie cause du figeage de concerts suivi sous #966 (voir Roadmap), pas un simple plafond de pagination.

`ConcertBrut` est défini dans `core`. `SourceConcerts` / `SourceAvecFetchLot` sont définis dans `sources`.

### Résilience réseau

Tous les appels vers TM et Eventim portent un timeout de 15 s. Un appel suspendu sine die est interrompu au bout de 15 s.

## Identité stable salle/artiste (v2.3.0 — ticket #621)

### Problème

`salles.id` était une clé textuelle dérivée du nom (`normaliserSalleCle`). Un renommage de salle (ex. Paris La Défense Arena → Plenitude Arena) génère une clé différente : les abonnements des utilisateurs ne matchent plus silencieusement.

### Solution : UUID stables + tables de correspondance

Chaque salle reçoit un `salle_uuid uuid` stable, jamais modifié. Les artistes sont centralisés dans une table `artistes`. Les correspondances sources externes → internes sont stockées dans `salle_sources` et `artiste_sources`.

```
ticketmaster → venueId="KovZp..."                    ─┐
                                                         ├─ salle_sources → salles.id (UUID stable)
eventim → "eventim:internal:<nom_norm>" (synthétique) ─┘

ticketmaster → attractionId="K8vZ..." ─┐
                                        ├─ artiste_sources → artistes.id (UUID stable)
eventim → attractionId="12345"        ─┘
```

### Flux de persistance (UUID-first)

`PersisterConcerts.persisterConcerts` :

1. Convertit `List<ConcertBrut>` → `List<ValeurConcert>` (avec `salleSourceId`/`artisteSourceId`)
2. **`resoudreIdentitesSources`** : consulte `salle_sources`/`artiste_sources`, enrichit les `ValeurConcert` avec `salleUuid`/`artisteId`. Absorbe les renommages (`UPDATE salles SET nom = :nom` si UUID connu). Pour les salles TM dont le `venueId` est absent de `salle_sources`, effectue un upsert automatique dans `salles` + `salle_sources` (ticket #633) — un UUID stable est attribué dès le premier fetch, indépendamment du suivi utilisateur.
   - **Lookup `nom_norm` (ticket #658, étendu #739)** : pour les concerts sans `artisteId` après résolution via `artiste_sources`, `resoudreArtisteParNomNorm` effectue un batch lookup `SELECT id, nom_norm FROM artistes WHERE nom_norm IN (...)`. Couvre Eventim (IDs absents de la table) et Digitick (aucun identifiant artiste externe fourni). Les mappings trouvés sont persistés dans `artiste_sources` (ON CONFLICT DO NOTHING, ticket #662) pour que les fetches suivants résolvent directement par UUID.
   - **`upsertSalleSource` + détection Jaccard (#659)** : avant de créer une nouvelle salle, cherche d'abord par égalité exacte `unaccent(lower(nom))`, puis par le premier token significatif (≥ 3 chars) dans `nom_norm` et applique `estDoublonSalle` pour détecter les doublons inter-sources avec réordonnancement de mots. Évite la création de doublons comme "Zénith de Nantes Métropole" (Eventim) / "Zenith Nantes Metropole" (TM).
   - **Identifiant interne Eventim (#689)** : l'API Eventim ne fournissant pas de venueId stable, `EventimSource` génère un `salleSourceId` synthétique de la forme `"eventim:internal:<nom_norm>"`. Cet identifiant déclenche `upsertSalleSource` normalement ; en cas de collision (même `nom_norm`) il est ignoré (`ON CONFLICT DO NOTHING`) et la salle existante est réutilisée. S'il existe un vrai identifiant Eventim ultérieurement, le champ `identifiant_externe` est écrasable via `ON CONFLICT DO UPDATE`. Les salles TM sans venueId restent orphelines de source.
     2b. **`resoudreParUrl` (#719)** : pour les pages festival Eventim dont l'artiste exposé varie selon le fetch (ex. "Yael Naim" au cycle H:00, "Solidays 2026" au cycle H:30 pour la même URL), recherche en base les concerts partageant `(source, url, date, heure)` et propage l'`artiste_norm` + `artiste_id` existants au concert entrant. Ainsi l'ON CONFLICT met à jour la ligne existante au lieu d'en créer une nouvelle. Élimine le cycle de suppression dans `supprimerDoublonsParUrl` et les notifications répétées qui en découlaient.
3. `reconcilierSalles` (1re passe) / `reconcilierArtistes` / `reconcilierSalles` (2e passe) : fallback flou pour les nouvelles entrées. Les `salleUuid`/`artisteId` déjà résolus sont propagés dans ces passes (ticket #632). `reconcilierUnArtiste` propage également l'`artiste_id` de l'existant DB vers l'entrant null quand les deux sont réconciliés (#670). La 2e passe salle couvre le cas où artiste_norm et salle_norm varient simultanément. Les remplacements intra-lot suivent les chaînes transitives via `resoudreChaines`. `absorberRenommagesSalles` détermine le meilleur nom par UUID (score basé sur les diacritiques et la casse).
4. **`raccrocherSallesParNomNorm` (#691)** : après les deux passes de réconciliation, les concerts dont `salle_uuid` est encore null malgré une salle existante avec le même `nom_norm` sont rattachés via un batch SELECT. Couvre les concerts Eventim dont le `salleSourceId` interne n'a pas encore été enregistré dans `salle_sources` (premier fetch avant V30).
5. `upsertLot` : INSERT avec `salle_uuid`, `artiste_id` inclus ; ON CONFLICT préserve les UUID existants via `COALESCE`
6. **`supprimerDoublonsParSalleUuid` (#690)** : en fin de `persisterConcerts`, supprime les doublons TM+Eventim partageant le même `(artiste_id, date, heure, salle_uuid)` — conserve TM, supprime Eventim. Couvre les cas où les `salle_norm` diffèrent légèrement (ex. "zenith d auvergne" TM vs "zenith dauvergne clermont ferrand" Eventim) mais pointent vers la même `salle_uuid` après résolution.

### Clé de conflit concerts (v2.5.2 — migration V37)

La contrainte UNIQUE est `uq_concerts_artiste_date_heure_salle` :

```sql
UNIQUE NULLS NOT DISTINCT (artiste_norm, date, heure, salle_uuid)
```

`salle_norm` a été remplacé par `salle_uuid` en v2.5.2 (migration V37, ticket #738).

- **Deux séances distinctes** (même artiste, date, salle — heures différentes) : pas de conflit → deux lignes coexistent (ex. matinée + soirée, comédie musicale en résidence).
- **Deux concerts sans heure** (heure = NULL) : `NULLS NOT DISTINCT` → NULL = NULL → conflit → fusion. Évite les doublons inter-sources quand aucune source ne fournit l'heure.
- **Deux concerts sans salle_uuid** (null + null) : `NULLS NOT DISTINCT` → NULL = NULL → conflit → fusion sur `(artiste_norm, date, heure)`. Évite les doublons quand la salle n'est pas encore résolue.
- **Normalisation des heures "00:00"** : Eventim et Ticketmaster retournent minuit (`T00:00:00` / `"00:00:00"`) pour les événements sans heure précise. Les deux sources normalisent cette valeur en `null` (`parseDateEventim`, `parseDateTM`).
- **Déduplication applicative** : `deduplicerParCleConflit` utilise `(artiste_norm, date, heure, salle_norm)` (avant résolution UUID) ; `deduplicerLotReconcilie` utilise `(artiste_norm, date, heure, salle_uuid)` avec fallback sur `salle_norm` si null (#759). `deduplicerLotReconcilie` est appelé **après** `raccrocherSallesParNomNorm` pour que tous les `salle_uuid` soient résolus avant déduplication, évitant `ON CONFLICT DO UPDATE command cannot affect row a second time` (bug prod 2026-07-01).
- `supprimerDoublonsParUrl` utilise `heure IS NOT DISTINCT FROM` pour comparer les heures, cohérent avec la contrainte.

### Flux de matching (UUID + fallback texte)

`RecalculerMatchesService.rechercherConcertsParSalles` :

```sql
SELECT DISTINCT id::text FROM concerts
WHERE (salle_uuid::text IN (:salleUuids) OR salle_cle IN (:salleNorms))
  AND date >= :aujourdhui
```

La condition OR garantit la continuité pendant la période de transition (avant backfill complet).

### Backfill

`scripts/backfill-621.sql` — à exécuter en dry-run puis COMMIT après vérification du rapport de couverture.
Le ticket #628 planifie le nettoyage post-backfill (suppression des colonnes transitoires).

## Enrichissement Wikidata/OSM/Deezer et réconciliation nocturne (v2.6.0 — #706/#711/#716)

### Contexte

Aucune source (TM, Eventim, Digitick) ne fournit d'IDs externes stables ni de noms canoniques. Le référentiel interne (`salles`/`artistes`, UUID stables depuis #621) est enrichi par des sources tierces faisant autorité — Wikidata (SPARQL) et OSM (Overpass) — plutôt que par du matching flou sur les noms bruts des sources de concerts.

**Décision d'architecture** : Wikidata fait autorité pour l'identité d'un artiste, indépendamment de TM. La découverte du Q-ID se fait par recherche de nom + types intrinsèques Wikidata (`P31`/`P106`), jamais validée contre l'attractionId TM existant. Le P6262 (attractionId TM porté par le Q-ID) sert ensuite à corriger notre lien vers TM — jamais l'inverse : absent → insertion automatique, présent et différent → log seul (pas d'écrasement d'un lien déjà établi, correction manuelle via l'admin).

### Interfaces d'enrichissement (module `sources`)

Même pattern extensible que `SourceConcerts` (#612) : ajouter une source d'enrichissement = créer une implémentation + un bean Spring, sans modifier l'orchestrateur.

```java
interface SourceEnrichissementSalle {
    String nom();                                                        // "overpass", "wikidata"
    Map<UUID, EnrichissementSalle> enrichirLot(List<SalleAEnrichir> salles);
}

interface SourceEnrichissementArtiste {
    String nom();                                                        // "wikidata", "deezer"
    Map<UUID, EnrichissementArtiste> enrichirLot(List<ArtisteAEnrichir> artistes);
}
```

| Classe                  | Interface                     | Rôle                                                                                                                                                                                                                                                                                                           |
| ----------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OverpassSalleSource`   | `SourceEnrichissementSalle`   | Découverte initiale par nom (`overpass.osm.ch` depuis v2.7.3 #990, tags `amenity=music_venue\|arts_centre\|theatre`), fournit le Q-ID via le tag `wikidata=` si présent                                                                                                                                        |
| `WikidataSalleSource`   | `SourceEnrichissementSalle`   | Batch par Q-ID connu (SPARQL `VALUES`, labels.fr, P131 commune) **ou**, si Overpass n'a rien trouvé, découverte par nom via `SERVICE wikibase:mwapi` — **sans filtre de type** (voir note ci-dessous), désambiguïsation par `CorrespondanceSalle.estDoublonSalle` (libellé principal ou alias `skos:altLabel`) |
| `WikidataArtisteSource` | `SourceEnrichissementArtiste` | Batch par Q-ID connu (P2722, P6262) **ou** découverte par nom via `SERVICE wikibase:mwapi` + filtre type (`P31/P106` musicien ou groupe)                                                                                                                                                                       |
| `DeezerArtisteSource`   | `SourceEnrichissementArtiste` | Confirmation du nom canonique par `deezerId` (GET direct) **ou**, si absent, découverte par nom (`/search/artist?q=`, correspondance exacte de nom normalisé) — indépendant du P2722 Wikidata, fréquemment absent en pratique (constaté sur Yelle, Mademoiselle K, Ycare)                                      |

`ClientSparqlWikidata` (package-private, `sources`) : client SPARQL partagé — User-Agent obligatoire (`Strapontin/2.6.0 (...)`), timeout 60s, retry 429 (Retry-After + backoff exponentiel) et 503 (×3).

⚠️ **Filtre de type transitif obligatoire pour la découverte artiste** : le filtre de désambiguïsation groupe utilise `?item wdt:P31/wdt:P279* wd:Q215380` (fermeture transitive des sous-classes), pas `?item wdt:P31 wd:Q215380` (égalité stricte). Un groupe Wikidata est presque toujours instance d'une sous-classe précise de « groupe musical » (ex. Muse est P31=`Q5741069` « groupe de rock », pas directement `Q215380`) — le filtre strict élimine silencieusement la quasi-totalité des groupes réels. Bug constaté en production (dev) sur Muse et Feu! Chatterton (deezerId resté vide) avant correction.

⚠️ **Pas de filtre de type pour la découverte salle** (contrairement aux artistes) : l'ontologie Wikidata des salles de spectacle est hétérogène (ex. « salle de spectacles polyvalente » `Q1763828` est sous-classe P279 de « gymnase » `Q14092`) — un filtre transitif y risquerait de faire correspondre des équipements sportifs. La requête exige `wdt:P625` (coordonnées géographiques) pour écarter les œuvres culturelles homonymes (constaté en production : pour « L'Olympia », le premier candidat mwapi est un _album_ d'Émilie Simon, pas la salle — un album n'a pas de coordonnées). `WikidataSalleSource.decouvrir` retient une correspondance **floue** (`CorrespondanceSalle.estDoublonSalle`, voir section [Unification du dédoublonnage](#unification-du-dédoublonnage-salleartiste-v260) ci-dessous) sur le libellé principal ou l'un des alias (`skos:altLabel` — les grandes salles changent de nom commercial et Wikidata garde souvent l'ancien nom comme libellé principal, ex. Accor Arena = alias de « Palais Omnisports de Paris-Bercy », Q537720).

⚠️ **Filtre pays obligatoire (`wdt:P17 wd:Q142`, France)** : un nom propre français perd son identité après suppression des accents et peut coïncider exactement avec un nom anglais sans rapport — constaté en production à deux reprises : « Orléans Arena » (salle française) normalisé en « orleans arena », strictement identique à « Orleans Arena » (Q3356467, salle de Las Vegas, Nevada, P17=États-Unis) ; « Opéra-Comique » (Paris) associé à une entité à Oslo. Ces cas sont des correspondances **exactes** (`a.equals(b)` dans `estDoublonTexte`), aucun seuil flou n'est en cause — seul un filtre structurel (pays de l'entité) peut les exclure. Toutes les salles suivies par Strapontin étant françaises par construction (TM/Eventim/Digitick France), toute entité candidate hors de ce périmètre est nécessairement une fausse correspondance. Ce risque ne concerne **pas** la découverte artiste : un artiste international jouant en France est légitime (Adele, Beyoncé…), aucun filtre pays n'y est donc appliqué.

⚠️ **Overpass est une infrastructure publique instable en 2026** (trafic de scraping IA signalé, cf. wiki.openstreetmap.org/wiki/Overpass_API) : 504/timeouts fréquents et attendus sur l'instance officielle `overpass-api.de` comme sur les miroirs (`overpass.kumi.systems`/`overpass.private.coffee`, tous deux inaccessibles lors des tests de juillet 2026). `OverpassSalleSource` utilise une bounding box (`41.0,-5.5,51.5,10.0`, France métropolitaine) plutôt que `area["ISO3166-1"="FR"][admin_level=2]` : le calcul de polygone administratif exact est l'une des opérations les plus coûteuses d'Overpass et reste bloqué bien au-delà de son propre timeout déclaré sous la charge actuelle, alors qu'une bbox échoue proprement dans les temps. `OverpassSalleSource` n'implémente **pas** de retry (l'étiquette Overpass demande de la retenue, pas plus de sollicitations sur un service déjà saturé) — un lot en échec revient vide sans bloquer le reste du job, et la salle reste candidate pour les cycles suivants (ainsi que pour la découverte Wikidata directe par nom, indépendante d'Overpass). Pour cette raison, `ReconciliationNocturneService.executer()` traite l'enrichissement **artistes avant salles** : un Overpass indisponible ne doit pas retarder l'enrichissement Wikidata/Deezer des artistes, indépendant d'Overpass.

⚠️ **Apostrophe droite vs typographique (#783)** : le filtre `["name"~"regex"]` est appliqué côté serveur Overpass, sur le nom brut de la salle — avant toute normalisation applicative (`Normalisation.normaliserTexte`, qui n'intervient qu'après réception de la réponse dans `mapperReponse`). OSM tague fréquemment ses lieux avec l'apostrophe typographique courbe (`’`, U+2019), alors que les noms Strapontin (issus de TM/Eventim/Digitick) utilisent l'apostrophe droite (`'`, U+0027) — deux caractères Unicode distincts, non équivalents pour une regex littérale. `OverpassSalleSource.echapperRegex` remplace donc chaque apostrophe droite par la classe de caractères `['’]` avant l'envoi de la requête, pour matcher les deux formes.

Orchestration côté worker (package `enrichissement`) : `EnrichissementSallesService`/`EnrichissementArtistesService` bouclent sur `List<SourceEnrichissementSalle>`/`List<SourceEnrichissementArtiste>` injectées, sur le sous-ensemble du jour (`jour_batch = EXTRACT(ISODOW FROM CURRENT_DATE)`, rotation hebdomadaire remplaçant l'ancien plafond fixe de 500/nuit depuis v2.7.3 #994 — détail complet dans [wiki Sources-de-données](Sources-de-données#rotation-hebdomadaire-jour_batch-v273-994)), priorisé par nb concerts à l'intérieur de ce sous-ensemble. L'ordre de déclaration des beans dans `EnrichissementConfiguration` importe : Overpass avant Wikidata (le Q-ID découvert est propagé aux sources suivantes dans la même passe), Wikidata avant Deezer (le `deezerId` P2722 est propagé de même). `nom_affiche` n'est jamais écrasé s'il est déjà présent (`COALESCE` — override manuel admin prioritaire).

⚠️ **Persistance par lot de 25, pas en un seul bloc final** : avec Overpass en incident de surcharge, un cycle complet peut prendre plusieurs dizaines de minutes — persister uniquement à la toute fin perdrait tout le travail déjà résolu en cas d'interruption (redéploiement, crash, arrêt du job) avant la fin du cycle. `EnrichissementSallesService.enrichir()`/`EnrichissementArtistesService.enrichir()` découpent `candidats` en lots de 25, persistent après chaque lot et **attendent 2s entre deux lots** (en plus du délai intra-source de 1750ms/appel côté Overpass depuis #990) pour laisser Overpass/Wikidata respirer entre deux lots plutôt que d'enchaîner immédiatement. Le même motif de persistance par lot s'applique aux jobs de fetch existants (`WorkerService.executerFetchArtistesBatch` — lots de 20 artistes, `executerFetchRegion` — lots de 5 départements, `executerFetchSallesAll` — lots de 20 salles) : le dédoublonnage cross-sources (`Dedoublonner`, fuzzy sur l'ensemble passé en paramètre) reste correct à cette granularité, un même concert n'étant jamais rapporté par deux sources pour deux artistes/départements/salles différents.

⚠️ **Conflit sur `idx_salles_wikidata_id`/`idx_artistes_wikidata_id` rattrapé par entité** : bug constaté en production (dev, 2 juillet 2026, cycle 06h25) — deux salles distinctes matchées par erreur sur le même Q-ID Wikidata ont fait remonter une `DuplicateKeyException` qui a tué tout le cycle de réconciliation nocturne avant le traitement des lots suivants (l'enrichissement salles suit l'enrichissement artistes dans `ReconciliationNocturneService.executer()`, donc seule la phase salles était perdue, mais entièrement). `EnrichissementSallesService.mettreAJourSalle`/`EnrichissementArtistesService.mettreAJourArtiste` attrapent désormais cette exception, loggent le conflit (`enrichissement-wikidata`, avec l'identifiant de l'entité et le Q-ID en cause) et continuent avec les entités suivantes du lot puis les lots suivants — un faux positif de correspondance ou un doublon non encore fusionné (#710) ne doit jamais interrompre le reste du cycle. Côté artistes, la cross-validation P6262 associée est également sautée si la mise à jour échoue (basée sur le même enrichissement rejeté).

### Unification du dédoublonnage salle/artiste (v2.6.0)

Trois couches distinctes déterminent historiquement « est-ce la même salle/le même artiste ? », avec trois algorithmes différents :

| Couche                                              | Salles                                 | Artistes                                          |
| --------------------------------------------------- | -------------------------------------- | ------------------------------------------------- |
| Ajout utilisateur (« Mes salles »/« Mes artistes ») | `SalleService.resoudreSalleUuid`       | `ArtisteService.resoudreArtisteId`                |
| Fetch automatique (worker)                          | `ReconciliateurSalles.estDoublonSalle` | `ReconciliateurArtistes.estDoublonArtiste`        |
| Enrichissement nocturne                             | `WikidataSalleSource.decouvrir`        | _(non applicable — P6262 exact par construction)_ |

Avant le jalon 2.6.0, ces trois couches utilisaient des algorithmes **différents** : `SalleService`/`ArtisteService` ne faisaient aucune vérification floue à la persistance réelle (seulement pour dédupliquer l'affichage des suggestions côté salle), `ReconciliateurSalles`/`ReconciliateurArtistes` avaient leur propre implémentation Levenshtein/Jaro, et `WikidataSalleSource` utilisait une simple égalité de chaîne. Conséquence observée : des doublons d'UUID pouvaient être créés dès l'ajout (cas réel historique "Krash Karma"/"KrashKarma", nécessitant `V28__fusionner_doublon_artiste_krashkarma.sql`), et l'enrichissement nocturne ratait de grandes salles connues (ex. "Zenith Paris - la Villette" côté TM/Eventim vs "Zénith Paris" côté Wikidata — 36% d'échec sur les 25 salles les plus suivies avant correction).

**Après unification** : `core.CorrespondanceSalle.estDoublonSalle` (Levenshtein ≥0.75 + Jaccard tokens + critère pivot) et `core.CorrespondanceArtiste.estDoublonArtiste` (Jaro ≥0.95 + containment) sont désormais le **seul** algorithme de référence, utilisé par les trois couches :

- `ReconciliateurSalles`/`ReconciliateurArtistes` (worker) délèguent à `core` (méthodes statiques conservées pour compatibilité ascendante avec `PersisterConcerts.estDoublonSalle`/`estDoublonArtiste`, déjà exposées et testées).
- `WikidataSalleSource` (sources) compare le nom Strapontin (`Normalisation.normaliserTexte`) au libellé Wikidata ou à l'un de ses alias via `CorrespondanceSalle.estDoublonSalle` — absorbe à la fois l'article défini français (containment) et les suffixes descriptifs absents du libellé Wikidata (Jaccard tokens), sans traitement spécial.
- `ArtisteService.resoudreArtisteId` (web) : avant `upsertArtiste`, recherche des candidats par tokens (`ArtisteRepository.chercherCandidatsParTokens`, pré-filtre SQL `LIKE`) puis applique `CorrespondanceArtiste.estDoublonArtiste`. Correspondance exacte de `nom_norm` → passe quand même par `upsertArtiste` (conserve la mise à jour du nom affiché global) ; correspondance floue seulement → réutilise l'UUID existant sans toucher au nom déjà établi.
- `SalleService.resoudreSalleUuid` (web) : même principe via `SalleRepository.chercherCandidatsParCle` (pré-filtre sur `salle_cle`), mais la comparaison floue elle-même se fait sur `nom` (`Normalisation.normaliserTexte`), pas sur `salle_cle` — `salle_cle` concatène tous les caractères alphanumériques sans espace (ex. `"zenithparislavillette"`), ce qui rend le Jaccard sur tokens inopérant. `estMemeSalle` (Levenshtein simple sur `salle_cle`, existant depuis v2.1.0) reste utilisé uniquement pour le dédoublonnage d'affichage des suggestions de recherche, pas pour la persistance réelle.

### Santé des sources et réconciliation nocturne (package `sante`, worker)

`SuiviSanteSourcesService` : chaque fetch (salle ou lot d'artistes TM) enregistre son résultat — 0 concert incrémente `nb_zero_consecutifs`, un résultat positif le remet à 0. Au 3e échec consécutif (~6h à la cadence 11 fetch/jour), `suspect_depuis = now()`.

`ReconciliationNocturneService` (job `ReconciliationNocturneJob`, 3h, `@DisallowConcurrentExecution`) :

1. **Health-check** : pour chaque identifiant TM `suspect_depuis IS NOT NULL`, `GET /venues/{id}.json` ou `/attractions/{id}.json` — 404 = mort. Si l'ID est confirmé **vivant**, le compteur passif est réinitialisé (`nb_zero_consecutifs = 0, suspect_depuis = NULL`) plutôt que simplement ignoré : le compteur passif seul ne peut pas distinguer un ID mort d'une salle/artiste simplement sans concert à venir (situation courante, non problématique) — seule la vérification active fait autorité.
2. **Redécouverte active** (salles) : `rechercherVenuesParNom` + validation `compterEventsVenue > 0` + anti-doublon (candidat absent de `salle_sources` pour une autre salle). 1 candidat valide → update auto ; 0 ou ≥2 → log `logs_admin` (source `reconciliation-nocturne`) pour correction manuelle via l'admin. Pour les artistes, réutilise `TicketmasterSource.rechercherAttractionId` (déjà exact-match, #715).
3. **Digitick** : alerte agrégée seule (pas de redécouverte auto, slugs gérés manuellement). **Eventim** : ignoré (IDs synthétiques).
4. Phase 2 : délègue à `EnrichissementSallesService`/`EnrichissementArtistesService`.
5. **Cohérence wikidata/ville** (v2.7.5, #1005) : `CoherenceWikidataSalleService.verifier()` — pour chaque salle ayant déjà un `wikidata_id` **et** une `ville` connus, récupère la commune associée via le mode batch de `WikidataSalleSource` (`enrichirLot`, requête `VALUES` ≤ 50, pas de coût SPARQL supplémentaire) et journalise (`logs_admin`, source `coherence-wikidata`) toute incohérence. Contrôle _a posteriori_ uniquement — ne change rien au matching (`villeIncompatible`, #1002, reste actif au moment de la découverte). Motivé par #1004 : 7 salles sur 12 avaient un `wikidata_id` rattaché à une entité totalement étrangère, jamais détecté faute de contrôle après coup.
6. **Health-check du nom TM** (v2.7.5, #1012) : `healthCheckNomsArtistesTM` — pour **tous** les artistes liés TM (pas seulement `suspect_depuis IS NOT NULL`), `TicketmasterSource.recupererNomAttraction` récupère le nom actuel de l'attraction et le compare au nom de l'artiste suivi ; une divergence pose `necessite_intervention_le = now()` et journalise (`logs_admin`, source `reconciliation-nocturne`). Distinct du point 1 (vivacité HTTP seule) : un tribute/homonyme (ex. « U2 » rattaché à « U2 Experience ») a des événements à venir, donc ne déclenche jamais `nb_zero_consecutifs` et resterait invisible indéfiniment sans cette comparaison de nom — 11 des 113 artistes suivis (~10%) étaient dans ce cas au moment de l'investigation, TM triant les résultats de recherche par popularité et non par exactitude (même phénomène que #654, Shy/Shy'm). **Comparaison floue depuis v2.8.1 (#1077)** : `CorrespondanceArtiste.estDoublonArtiste` (même algorithme que la réconciliation) remplace une égalité stricte post-normalisation, qui posait indéfiniment le flag sur un écart purement cosmétique (espace : Krash Karma/KrashKarma, ou article : Chemical Brothers/The Chemical Brothers). Pour un écart réel jugé acceptable par un admin (nom de scène, ex. `-M-`/Matthieu Chédid) : `artiste_sources.nom_tm_incoherent` (rafraîchi à chaque détection, y compris quand le flag était déjà posé) mémorise le dernier nom TM divergent, `nom_tm_ignore` (copié depuis `nom_tm_incoherent` par `ignorerIntervention`) le dernier accepté par un admin — la comparaison ne resignale que si le nom TM courant diffère de `nom_tm_ignore`.

**Salles** : statut exposé `a_jour`/`a_verifier`/`invalide` (admin, #710, renommé depuis `vivant`/`suspect`/`mort` en v2.6.2 #778 — plus autoporteur pour un admin qui ne connaît pas le mécanisme interne), dérivé sans nouvelle colonne : `suspect_depuis IS NULL` → à jour ; `< now() - 24h` → invalide ; sinon → à vérifier. Le compteur passif seul (`nb_zero_consecutifs`, seuil 3) reste jugé fiable pour les salles — une salle sans aucun concert (toutes sources confondues) pendant plusieurs heures est un signal fort.

**Artistes — statut binaire depuis v2.7.0 (#888)** : le même seuil passif (`SEUIL_SUSPECT = 3`, ~6h30) appliqué aux artistes TM générait jusqu'à 65% de faux positifs (constaté le 06/07/2026 : Harry Styles, Rihanna, Radiohead marqués "suspect" simultanément) — un artiste sans date annoncée peut légitimement rester des mois sans que son ID TM soit mort, contrairement à une salle. Le signal fiable existait déjà (log `warn` sur échec de redécouverte, jamais persisté) : `artiste_sources.necessite_intervention_le` (colonne dédiée, migration V44 web/V19 worker) n'est posée par `ReconciliationNocturneService.redecouvrirArtiste` que lorsque la vérification active (point 1) a confirmé l'ID mort ET qu'aucun remplaçant n'a été trouvé par recherche du nom — jamais sur le seul compteur passif. `SuiviSanteSourcesService.mettreAJourCompteur` l'efface sur un fetch redevenu positif, mais seulement si le nom TM revérifié (`recupererNomAttraction`) reste cohérent avec l'artiste suivi (v2.7.7, #1026) — un simple retour de concerts ne suffit pas à confirmer l'identité : un tribute/homonyme mal rattaché pouvait sinon effacer silencieusement le signal dès qu'il recommençait à programmer des événements, sans que le mauvais rapprochement soit corrigé. L'appel TM n'a lieu que si le flag est déjà posé (pas de coût quota sur le cas nominal, où `necessite_intervention_le` est déjà `NULL`). `ReferentielArtistesService.fusionner` l'efface à la fusion admin (résolution manuelle) ; deux actions admin dédiées (v2.7.7, #1026), distinctes de la fusion, couvrent le cas d'un simple mauvais lien sans doublon de référentiel : `ignorerIntervention` (efface le flag, l'admin juge la divergence acceptable) et `corrigerIdentifiantTm` (corrige directement `identifiant_externe` pour la source `ticketmaster`, réinitialise `nb_zero_consecutifs`/`suspect_depuis`). Le statut affiché pour un artiste devient binaire : `a_jour` (`necessite_intervention_le IS NULL`) ou `invalide` — `a_verifier` n'est plus jamais retourné (retiré du filtre `AdminArtistes.vue`), la mécanique interne (`suspect_depuis`/`nb_zero_consecutifs`) restant inchangée pour piloter la vérification active elle-même.

**Redécouverte passive non implémentée** : le pipeline temps réel existant (`ReconciliateurSalles.upsertSalleSource`, exécuté à chaque fetch) réalise déjà l'association par correspondance de nom ; `concerts` ne conserve pas l'identifiant brut une fois résolu — un scan nocturne dédié ne découvrirait rien de plus.

`LogsAdminWorker` : petit service dédié aux nouveaux appelants du jalon 2.6.0 (le worker écrit déjà directement en SQL dans `logs_admin` ailleurs, pattern non refactoré). Sources : `enrichissement-wikidata` (discordance P6262), `reconciliation-nocturne` (redécouverte, alerte Digitick), `coherence-wikidata` (v2.7.5, #1005 — incohérence wikidata_id/ville détectée a posteriori).

### Admin référentiel (web, #710)

`ReferentielSallesService`/`ReferentielArtistesService` (package `admin`) : liste paginée (CTE d'agrégation par salle/artiste — nb concerts, sources liées, statut), édition `nom_affiche`, fusion de doublons.

Fusion (`@Transactional`) — porte en service runtime le gabarit historique (`V27__fusionner_doublons_salles_eventim_tm.sql`, `V28__fusionner_doublon_artiste_krashkarma.sql`) : réassignation des concerts (avec dédoublonnage préalable des conflits pour les salles — la contrainte unique porte sur `salle_uuid`), puis des abonnements utilisateurs (suppression des doublons avant réassignation), puis des sources externes, récupération des métadonnées #711 par `COALESCE`, puis suppression de l'entité source. Pas de dédoublonnage préalable nécessaire pour les artistes : la contrainte unique porte sur `artiste_norm`, jamais en conflit lors d'un remapping `artiste_id`.

**Dédoublonnage des sources externes (v2.7.6, #1019)** : la réassignation `UPDATE salle_sources/artiste_sources SET salle_id/artiste_id = :cible WHERE ... = :source` ne pouvait jamais violer sa PK (`(source, identifiant_externe)`, indépendante de `salle_id`/`artiste_id`) mais ne fusionnait pas non plus les doublons qu'elle créait silencieusement — cible et source pouvaient chacune avoir une ligne pour le même `source` (ex. deux identifiants `ticketmaster` différents pour la même salle réelle), les deux coexistant indéfiniment après fusion. Cas réel confirmé en prod (fusion #972, Plénitude Arena/Paris La Défense Arena) : un identifiant TM mort laissé en place a fini par faire passer à tort la salle en statut « à vérifier » trois jours plus tard. Les deux méthodes `fusionner` détectent désormais ces conflits par colonne `source` avant la réassignation en masse (JOIN cible/source sur `source`) et ne gardent que la ligne la plus saine (`suspect_depuis IS NULL` prioritaire, puis `nb_zero_consecutifs` le plus bas), supprimant l'autre.

`/admin` > Sources affiche désormais Wikidata comme source de métadonnées à part entière (nb de salles et d'artistes avec `wikidata_id` renseigné), au même titre que Ticketmaster/Eventim/Deezer/Digitick — Overpass n'y est pas listé séparément : c'est un mécanisme d'assistance interne à la découverte Wikidata des salles, pas une source de vérité indépendante pour l'utilisateur admin.

Filtre « Sans Wikidata » (`?wikidataManquant=true` sur `GET /api/admin/salles`/`/artistes`) : repère les candidats à corriger manuellement sans parcourir toute la pagination (retour terrain : plusieurs centaines de salles rendent le parcours page par page impraticable).

Bouton « Réinitialiser » (`POST /api/admin/salles/{uuid}/reinitialiser-enrichissement`, idem `/artistes`) : efface `wikidata_id`/`nom_affiche`/`ville` (ou `deezer_id` pour les artistes) pour remettre l'entité candidate à une nouvelle découverte au prochain cycle. Nécessaire car l'enrichissement automatique ne peut jamais s'auto-corriger via `COALESCE` — corrige notamment les faux positifs par homonyme international (voir filtre pays ci-dessus).

## Jalon 2.6.1 — recherche interactive, correctifs qualité et observabilité (#717/#718/#761/#762/#765/#766/#767–772)

### Recherche interactive à l'ajout (#717/#718)

`ArtisteService.rechercherWikidata`/`SalleService.rechercherNominatim` (module `web`) sont volontairement **indépendants** des interfaces `SourceEnrichissementSalle`/`SourceEnrichissementArtiste` du job nocturne (section précédente) : recherche synchrone déclenchée par une action utilisateur (bouton « Rechercher »), pas un candidat de lot batché la nuit. Détail des endpoints, filtres et fusion des suggestions : voir [wiki Sources-de-données § Wikidata Search + Nominatim](Sources-de-données#wikidata-search--nominatim--recherche-interactive-v261).

Persistance immédiate à la sélection, réutilisant les repositories existants : `enregistrerArtisteSource`/`enregistrerSalleSource` (déjà utilisés côté `salle_sources` depuis v2.1.0), plus deux nouvelles méthodes `mettreAJourIdsWikidata`/`mettreAJourWikidataId` (`UPDATE ... COALESCE`, jamais d'écrasement d'une valeur déjà résolue par le job nocturne). Le même garde-fou `DuplicateKeyException` que `EnrichissementArtistesService`/`EnrichissementSallesService` (jalon 2.6.0) protège contre un Q-ID déjà attribué à une autre entité — logué, sans faire échouer l'ajout.

⚠️ **Ce garde-fou seul ne suffit pas si l'appel partage la transaction de l'appelant** (bug réel trouvé en E2E pendant la session 2.7.0 lot 4, `salles_ajouterEtSupprimer_fluxComplet_toastSuccesAuDeux`, échec reproductible à 100% sur les 5 navigateurs) : `SalleService.ajouter` (`@Transactional`) appelait `mettreAJourWikidataId` puis, dans la **même** transaction, `ajouterPourUtilisateur` — la violation de contrainte marque toute la transaction PostgreSQL « annulée », faisant échouer l'`INSERT` suivant même si l'exception est capturée côté Java (invisible en test unitaire, `salleRepository` y étant mocké, pas de vraie transaction Postgres). `ArtisteService` n'a jamais eu ce problème : `resoudreEtPersisterWikidata` s'exécute délibérément **après le commit** de la transaction principale (`executerApresCommit`, #786/#788 — motivé par un tout autre souci de connexion HikariCP retenue trop longtemps, mais qui protège aussi de cet effet de bord). Corrigé côté `SalleService` par `Propagation.NESTED` (savepoint sur la connexion existante) via le pattern d'auto-injection par setter déjà utilisé pour `AdminService`/`PushService` — l'exception doit être capturée par l'**appelant**, pas dans la méthode `NESTED` elle-même (sinon Spring tente de _libérer_ le savepoint au lieu de le _rollback_, provoquant un second échec en cascade).

**Choix de conception** : le P2722 (Deezer ID) n'est résolu qu'à la sélection (`wbgetentities`, un seul appel), jamais pendant la frappe (`wbsearchentities` seul) — un appel supplémentaire par candidat pour de l'autocomplete interactif serait disproportionné. `ArtisteService.resoudreDeezerId` est délibérément package-private (pas `private`) pour permettre un test par substitution (`Mockito.spy`) sans appel réseau réel en test unitaire — même contrainte que `rechercherDeezer`/`rechercherSallesTM`, jamais mockés directement faute d'injection du `HttpClient`.

### `core.FiltreArtiste` — filtre tribute/hommage (#768)

Nouvelle petite classe utilitaire dans `core` (pas dans `Normalisation`, dédiée à la normalisation de chaînes, pas aux règles métier de détection sémantique) : `estTribute(String nom)`, regex `tribute to`/`hommage à`/`cover of` avec `Pattern.UNICODE_CHARACTER_CLASS` (sans ce flag, `\b` ne reconnaît pas les caractères accentués comme caractères de mot — piège rencontré en test sur « Hommage à Piaf »). Appelée aux deux points de création manuelle d'un artiste : `ArtisteService.ajouter` et l'import de préférences (`PreferencesService.importerArtistes`). Le worker (`ReconciliateurArtistes.resoudreArtisteParNomNorm`) ne crée **jamais** de nouvel artiste automatiquement — seule la résolution par nom déjà existant en base, donc pas de point d'insertion côté fetch automatique à filtrer.

### Correctifs découverte Wikidata artiste/salle (#767/#772/#769)

Détail des trois correctifs (filtre humoriste, ambiguïté groupe/personne, containment de tokens asymétrique) : voir [wiki Sources-de-données](Sources-de-données#wikidata--osm--enrichissement-v260), section mise à jour en place plutôt que dupliquée ici.

### `AlerteLogsAdminService` — digest email erreurs (#765)

Même pattern que `WatchdogWorkerService` (`@Scheduled`, module `web`), mais curseur persisté dans `app_config` (`ALERTE_LOGS_ADMIN_CURSEUR`) plutôt qu'en mémoire — nécessaire pour survivre aux redéploiements fréquents du projet (contrairement au watchdog, où une alerte manquée après redéploiement est sans conséquence). `LogAdminService.lireErreursDepuis(tsDepuis)` complète `lireLogs` existant. Le curseur n'avance qu'après confirmation d'envoi réussi par `EmailService.envoyerAlerteLogsAdmin` (retourne `false` sur absence de `RESEND_API_KEY` **ou** échec d'envoi Resend — les deux cas laissent les erreurs disponibles pour le cycle suivant, pas de perte silencieuse).

### Admin Jobs — jobs jamais exécutés (#761/#762)

`AdminService.completerAvecJobsJamaisExecutes` (méthode statique extraite, testable sans mock JDBC) complète `statsJobs` avec une entrée synthétique (`derniereExec=null`) pour tout `typeJob` connu de `WorkerProxyService.obtenirProchainesExec()` (source de vérité du worker sur les jobs planifiés) mais absent de `fetch_jobs` — le template Vue gérait déjà l'état « pas encore exécuté », il manquait seulement que la carte existe pour afficher le bouton « Relancer ».

### PWA — filet de secours hors-ligne (#766)

`front/public/offline-fallback.js` (fichier statique, copié tel quel par Vite via `public/`) affiche un message si `#app` reste vide 4s après le chargement de `index.html` — couvre le cas où le service worker n'a pas encore eu l'occasion de précacher les assets (premier lancement hors-ligne juste après l'installation PWA). **Piège découvert en testant sur le LXC dev** : un script inline dans `index.html` est bloqué par la CSP `script-src 'self'` de l'application (`SecurityConfiguration`, pas d'`unsafe-inline`) — de même pour un attribut `onclick` inline sur le bouton « Réessayer », également soumis à `script-src`. Le script doit être un fichier externe same-origin, et le bouton doit être câblé via `addEventListener` (construit avec `createElement`, jamais `innerHTML` + `onclick`). `index.html` et `offline-fallback.js` sont désormais tous deux précachés par Workbox (`injectManifest.globPatterns` dans `front/vite.config.js`) avec une révision basée sur le contenu, distincte du hash du bundle JS principal.

⚠️ **`/offline-fallback.js` inaccessible sans session jusqu'en v2.7.2 (#983)** : absent de la liste `permitAll` de `SecurityConfiguration`, ce filet de secours était donc lui-même redirigé vers `/login` (302) pour tout visiteur non authentifié — cassé précisément au premier lancement hors-ligne avant toute connexion, le cas qu'il est censé couvrir. Détail complet dans [Authentification.md](Authentification#routes-protégées).

## Jalon 2.9.0 — modèle événement canonique et matching (v2.9.0)

Release majeure issue d'une exploration matching salles/artistes/concerts. Détail du nouveau modèle `evenements`/`observations` : [wiki Schéma-de-base-de-données](Schéma-de-base-de-données#evenements--observations-v61-webv42-worker-v290--refonte-complète).

### Signalements de matching unifiés (`SignalementMatchingService`, worker.sante)

Point d'entrée unique idempotent (`signaler(type, entiteType, entiteId, confiance, details)`) vers la table `signalements_matching` — `ON CONFLICT DO NOTHING` sur l'index unique partiel `(type, entite_id) WHERE resolu_le IS NULL`, même pattern debounce que `salles.coherence_wikidata_signalee`. Alimenté par :

- **Collision `wikidata_id` salle** (`EnrichissementSallesService`) : fusion automatique via `FusionSallesClePorteeService.fusionnerUnePaire` si les deux salles ont des coordonnées GPS connues et proches (<500 m, réutilise le garde-fou déjà en place pour la fusion par clé forte), sinon signalement seul (type `collision_wikidata_salle`).
- **Collision `wikidata_id` artiste** (`EnrichissementArtistesService`) : toujours signalement seul (type `collision_wikidata_artiste`) — aucun signal géographique de cross-validation fiable côté artiste, contrairement aux salles.
- **Réattribution TM artiste** (`ReconciliateurArtistes`) : un conflit réel sur la PK `(source, identifiant_externe)` d'`artiste_sources` (l'identifiant TM est déjà attribué à un autre artiste) est désormais détecté (`INSERT ... ON CONFLICT DO NOTHING` suivi d'un contrôle du nombre de lignes affectées) et signalé (type `reattribution_tm_artiste`) plutôt que silencieusement absorbé.
- **Ambiguïté de découverte Wikidata** (`SourceAvecAmbiguitesDecouverte`, implémentée par `WikidataArtisteSource`) : une homonymie groupe/personne détectée pendant `decouvrir` (ex. « Van Halen ») est prélevée en fin de cycle par `EnrichissementArtistesService.remonterAmbiguites` et signalée (type `wikidata_ambiguite`) plutôt que silencieusement abandonnée.
- **Mot-type de salle générique suggéré** (`SuggestionMotsGenericsService`, cycle nocturne) : fréquence brute des tokens spécifiques de `salles.nom_norm`, hors mots déjà connus de `CorrespondanceSalle.MOTS_GENERIQUES_SALLE` (désormais publique) — seuil en occurrences brutes, pas en pourcentage (volume total peu variable jalon après jalon). Jamais d'ajout automatique à cette liste : un faux positif dégraderait le dédoublonnage pour toutes les salles. Pas d'entité unique naturelle à rattacher à ce signalement, donc journalisé dans `logs_admin` plutôt que `signalements_matching`, avec une liste des mots déjà suggérés persistée dans `app_config` (même mécanisme que `SuiviChroniciteService`) pour ne jamais resignaler indéfiniment le même mot.
- **`ControleIntegriteService`** (4 invariants généralistes, journalisation seule, cycle nocturne) :
  - cycles `salle_parent_id` — réutilise `core.SalleHierarchie.creeraitCycle` (fonction pure partagée web/worker, sans dépendance JDBC) appliqué au lien de parenté déjà en base (au lieu d'un candidat hypothétique) pour détecter un cycle déjà présent dans les données ;
  - cohérence `salles.dept` vs le département majoritaire des `evenements` rattachés à la salle ;
  - `evenements` sans `salle_id` ni `artiste_id`, futurs, non mis à jour depuis 14 jours — signal précoce avant la purge à 30 jours de `WorkerPurgeService.executerPurgerConcertsHorsPortee` ;
  - `artiste_sources`/`salle_sources` référençant une entité sans le moindre `evenement` associé (jamais un seul, pas seulement une absence récente).

Onglet admin « Signalements » (`SignalementsAdminService`) agrège en lecture cette table et les mécanismes déjà établis (`necessite_intervention_le`, `contamination_signalee`, `doublon_signale`).

### Anti-cycle `salle_parent_id` (`core.SalleHierarchie`)

`creeraitCycle(candidatParentId, salleId, lecteurParent)` remonte la chaîne de parenté du candidat en lui passant une `Function<UUID, UUID>` de lecture — fonction pure, aucune dépendance JDBC, réutilisable web/worker sur le modèle de `CorrespondanceSalle`. Appelée avant les 3 points d'écriture de `salle_parent_id` (`ResolveurSalleParConcert.resoudreSousSalle`, `FusionSallesClePorteeService.fusionnerUnePaire`, `ReferentielSallesService.fusionner`) pour refuser l'écriture (log warn) si elle créerait un cycle, et réutilisée telle quelle par `ControleIntegriteService` en contrôle périodique indépendant.

### Résolution de salle GPS-first (`sources.ClientNominatim`)

Nouveau client de géocodage Nominatim (module `sources`, public — contrairement à `ClientSparqlWikidata`, interne à `sources`), cadencé 1 req/s en interne (`CadenceurAppelsMemoire`, politique d'usage Nominatim). `ResolveurSalleParConcert` l'appelle en tout dernier recours, uniquement quand aucune des étapes de résolution existantes (nom exact, tokens, sous-salle, clé forte) n'a trouvé de salle : géocode le nom entrant, cherche alors une salle déjà connue à proximité (`FusionSallesClePorteeService.coordonneesConnuesEtProches`, seuil 500 m déjà établi pour la fusion, réutilisé tel quel) avant de conclure à une création réelle. La salle nouvellement créée persiste aussi les coordonnées géocodées quand disponibles, pour les futures comparaisons GPS — jamais d'appel Nominatim sur le chemin courant de résolution (seulement ce dernier recours rare).

### Observabilité des jobs multi-lots (`fetch:artistes:batch`/`fetch:region`/`fetch:salles:all`)

`DeriveVolumeFetchService` compare, après chaque cycle réussi, son volume (insertions + mises à jour) à la moyenne de ses 5 dernières exécutions réussies (`fetch_jobs_historique`, requête bornée dans le temps par `exec_le < :avant` pour exclure structurellement le cycle courant qu'il compare) — warn `logs_admin` si repli > 30%, jamais en dessous d'un volume moyen trop faible pour être discriminant.

`RetryLotsService` planifie, sur échec partiel d'un cycle, un trigger Quartz ponctuel (+15 min) portant uniquement les identifiants du ou des lots en échec via sa `JobDataMap` — le trigger cible la `JobKey` **déjà enregistrée** (`storeDurably`) du job cron normal, jamais un nouveau `JobDetail` : un `JobDetail` sous une identité distincte contournerait `@DisallowConcurrentExecution` et pourrait s'exécuter en parallèle du prochain cycle cron normal. Chaque job (`FetchArtistesBatchJob`/`FetchRegionJob`/`FetchSallesAllJob`) lit sa `JobDataMap` fusionnée (`getMergedJobDataMap`) pour distinguer un déclenchement de retry ciblé (liste d'identifiants CSV) d'un cycle cron normal complet. Abandon après 2 tentatives (streak `SuiviChroniciteService` ≥ `SEUIL_CYCLES_CHRONIQUE`, log « chronique »), compteur remis à zéro dès qu'un cycle est propre.

### Rejeu des webhooks Resend en échec (`ResendWebhooksAdminService`, web)

Exposé par le SDK `resend-java` 4.23.0 (vérifié sur les sources réelles téléchargées, jamais deviné) : `Webhooks.listEvents(webhookId)`/`replayEvent(webhookId, eventId)`. Le `webhookId` n'est jamais configuré explicitement — résolu à chaque appel en filtrant `webhooks().list()` sur l'endpoint déjà connu (`PUBLIC_BASE_URL + "/api/webhooks/resend"`) plutôt que d'ajouter une clé `app_config` de plus à maintenir en cohérence avec le dashboard Resend. `ResendWebhookController.traiterIncidentEmail` mémorise désormais `svixId` dans le `meta` `logs_admin`, seul identifiant permettant de retrouver puis rejouer un événement précis. Onglet admin dédié listant les événements récents, bouton « Rejouer » visible pour le statut `failed`.

## Architecture module web — couche service/repository (v2.1.0)

### Pattern 3-couches

```
XxxController (HTTP pur)
        ↓
XxxService (@Transactional, logique métier)
        ↓
XxxRepository (SQL pur, package-private)
```

Les contrôleurs ne contiennent plus aucun `NamedParameterJdbcTemplate` direct.

### Services notables du module web

| Service                | Responsabilité                                                                                                                                  |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `AdminService`         | Gestion utilisateurs uniquement depuis #916 (config → `ConfigAdminService`, jobs → `JobsAdminService`)                                          |
| `ConfigAdminService`   | Configuration applicative admin (extrait d'`AdminService`, #916)                                                                                |
| `JobsAdminService`     | Statistiques et relance de jobs Quartz côté admin (extrait d'`AdminService`, #916)                                                              |
| `SourcesService`       | Onglet admin « Sources » — statut TM/Eventim/Deezer/Digitick, quota TM, config slugs Digitick par salle                                         |
| `VapidService`         | Génération clés VAPID EC P-256 (extrait d'`AdminService` en v2.2.0)                                                                             |
| `TotpChallengeService` | Vérification TOTP au login, compteur d'échecs/verrouillage (extrait d'`AuthController`, #917)                                                   |
| `SpectacleService`     | Liste paginée des concerts avec filtres — COUNT et filtres disponibles en parallèle (`CompletableFuture`)                                       |
| `ParametresService`    | Logique métier des paramètres utilisateur : stats, flux changement email avec confirmation (v2.5.4, #744)                                       |
| `EmailService`         | Envoi emails transactionnels uniquement depuis #925 (Resend)                                                                                    |
| `EmailAlerteService`   | Alertes système (bounce/spam/backup/watchdog/logs-admin), throttling anti-boucle (extrait d'`EmailService`, #925)                               |
| `EmailSender`          | Plomberie Resend partagée (contexte expéditeur, résolution destinataire d'alerte) entre `EmailService`/`EmailAlerteService` (#925)              |
| `ConfigService`        | Config chiffrée AES-256-GCM avec cache Caffeine 5 min — délègue le chiffrement à `core.ConfigCipher` (#922, partagé avec `ConfigServiceWorker`) |

### Conventions

| Couche            | Annotation        | Accès                                                               |
| ----------------- | ----------------- | ------------------------------------------------------------------- |
| Repository        | `@Repository`     | Package-private — uniquement injecté par le service du même domaine |
| Service           | `@Service`        | Public — injecté par les contrôleurs REST                           |
| Controller (REST) | `@RestController` | Public                                                              |

`@Transactional` est posé sur les méthodes de service qui orchestrent ≥ 2 opérations JDBC. Exemples :

| Méthode                                     | Opérations                                                     |
| ------------------------------------------- | -------------------------------------------------------------- |
| `AdminService.creerUtilisateur`             | INSERT users + INSERT accounts + INSERT verifications          |
| `AuthService.motDePasseOublie`              | DELETE verifications + INSERT verifications + envoi email      |
| `AuthService.reinitialiserMotDePasse`       | SELECT + UPDATE accounts + UPDATE users + DELETE verifications |
| `ArtisteService.ajouter`                    | SELECT (cap check) + INSERT user_artistes                      |
| `SalleService.ajouter`                      | SELECT (cap check) + INSERT salles + INSERT user_salles        |
| `PreferencesService.importer`               | DELETE + INSERT artistes + INSERT salles + INSERT config       |
| `SetupService.initialiser`                  | INSERT users + INSERT accounts + config VAPID                  |
| `ParametresService.demanderChangementEmail` | DELETE verifications + INSERT verifications + UPDATE users     |
| `ParametresService.confirmerEmail`          | SELECT + UPDATE users + DELETE verifications                   |

### Gestion des exceptions

`GlobalExceptionHandler` (`@RestControllerAdvice`) retourne systématiquement `{"erreur": "..."}` :

| Exception                         | HTTP | Message                                 |
| --------------------------------- | ---- | --------------------------------------- |
| `MethodArgumentNotValidException` | 400  | Premier message de validation Bean      |
| `DuplicateKeyException`           | 409  | "Cette ressource existe déjà."          |
| `DataAccessException`             | 500  | "Erreur de base de données."            |
| `Exception` (fallback)            | 500  | "Une erreur inattendue s'est produite." |

### Records (DTOs/requêtes)

Les records sont des classes top-level dans le package domaine (plus d'inner classes dans les contrôleurs). Exemples : `ArtisteUtilisateur`, `RequeteAjouter`, `ReponseSpectacles`, `UtilisateurDto`.

`FiltreConcerts` (v2.5.4, `fr.strapontin.web.concert`, #743) — record partagé entre `SpectacleService` et `DecouverteService` regroupant tous les critères de filtrage (q, mois, genre, classification, tri, page, quinzaine, masques, sources, indisponibles, depts). Remplace les signatures à 11 et 8 paramètres.

## Tests

| Suite                    | Commande                            | Couverture                                                         |
| ------------------------ | ----------------------------------- | ------------------------------------------------------------------ |
| Unitaires (core/sources) | `mvn -pl core,sources test`         | Normalisation, clients API                                         |
| Unitaires web            | `mvn -pl core,sources,web -am test` | Services, contrôleurs, templates email                             |
| Worker (Testcontainers)  | `mvn -pl worker test -am`           | Jobs Quartz, `RecalculerMatchesService` (PostgreSQL Docker requis) |
| E2E Playwright           | `e2e/` (LXC dev requis)             | Parcours utilisateur complets                                      |

```bash
mvn -pl core,sources test   # unitaires sans Docker
```

## Stack technique

| Couche          | Technologie v2 (actuelle)                                  | ~~v1 (Node.js)~~              |
| --------------- | ---------------------------------------------------------- | ----------------------------- |
| Runtime         | Java 25 (OpenJDK)                                          | ~~Node.js 24~~                |
| Framework       | Spring Boot 4.0.6                                          | ~~SvelteKit~~                 |
| UI              | Vue 3 + Vite (SPA, code-splitting par route, lazy loading) | ~~SvelteKit + shadcn-svelte~~ |
| CSS             | CSS vanilla — variables CSS, thème clair/sombre            | ~~Tailwind CSS v4~~           |
| Base de données | PostgreSQL 18 (Spring Data JDBC)                           | ~~Drizzle ORM~~               |
| Jobs background | Quartz Scheduler                                           | ~~BullMQ + Redis~~            |
| Migrations DB   | Flyway 12 (`java/web/src/main/resources/db/migration/`)    | ~~Drizzle Kit~~               |
| Auth            | Spring Security 7 (form login, sessions JDBC)              | ~~Better-Auth~~               |
| Email           | Resend (SDK Java)                                          | Resend                        |
| Push            | Web Push VAPID (java-vapid)                                | Web Push VAPID                |
| Build           | Maven (monorepo multi-modules)                             | ~~pnpm workspaces~~           |
