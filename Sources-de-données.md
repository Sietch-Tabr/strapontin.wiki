# Sources de données

## Tableau des sources

| Source                             | Méthode                           | Statut                                                                                                                                                                                                                           |
| ---------------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ticketmaster Discovery v2          | API officielle (clé `app_config`) | Actif — Core                                                                                                                                                                                                                     |
| Eventim France                     | API publique reverse-engineered   | Actif — Core                                                                                                                                                                                                                     |
| Deezer Search API                  | API publique, sans clé            | Actif — autocomplete artiste (`/artistes`), classement par `nb_fan`                                                                                                                                                              |
| MusicBrainz                        | API officielle                    | Bloqué — IP SFR (`109.7.245.24`) blacklistée par Cloudflare depuis avril 2026 (dommage collatéral bots IA). Code supprimé en v2.3.2 (#667).                                                                                      |
| Bandsintown                        | API gratuite                      | Abandonné — HTTP 401 depuis 2026-04-10. API free tier inaccessible sans contrat partenaire. (issue #65)                                                                                                                          |
| Fnac Spectacles                    | —                                 | Abandonné — Cloudflare JS challenge, timeout même Playwright                                                                                                                                                                     |
| Shotgun.live                       | —                                 | Abandonné — hors scope. Décision #19 : TM + Eventim suffisants, pas de nouvelle source.                                                                                                                                          |
| SeeTickets / Digitick              | —                                 | Évalué juin 2026 — voir [section dédiée](#seetickets--infoconcert)                                                                                                                                                               |
| Infoconcert                        | —                                 | Évalué juin 2026 — voir [section dédiée](#seetickets--infoconcert)                                                                                                                                                               |
| Digitick direct                    | Scraping `web.digitick.com`       | **Retiré (v3.0.1, #1263)** — plus aucune salle exploitable, voir [retrait](#retrait-v301-1263) ; actif de v2.4.0 (#610) à v3.0.0 |
| Wikidata (SPARQL) + OSM (Overpass) | API publique, sans clé            | **Actif — Enrichissement nocturne (v2.6.0, #711/#716)** — voir [section dédiée](#wikidata--osm--enrichissement-v260)                                                                                                             |
| Wikidata Search (REST) + Nominatim | API publique, sans clé            | **Actif — Recherche interactive à l'ajout (v2.6.1, #717/#718) + résolution de salle GPS-first côté worker (v2.9.0, `sources.ClientNominatim`)** — voir [section dédiée](#wikidata-search--nominatim--recherche-interactive-v261) |
| AgendaCulturel.fr                  | RSS sans auth                     | Validé juin 2026 — flux RSS par salle fonctionnel, limitation : date concert dans description texte (non structurée)                                                                                                             |
| Sowprog                            | API REST OAuth2                   | Documenté, non testé — auth requise, contact `contact@sowprog.com`                                                                                                                                                               |
| Songkick                           | API officielle                    | Écarté — payant, accord partenariat obligatoire, refus explicite projets non-commerciaux                                                                                                                                         |
| OpenAgenda                         | API REST gratuite                 | Écarté pour l'instant — couvre événements culturels publics (musées, patrimoine), pas billetterie commerciale                                                                                                                    |
| Spotify                            | —                                 | Écarté — pas d'endpoint concerts public dans l'API Web (feature présente dans l'app mais non exposée)                                                                                                                            |
| Last.fm                            | —                                 | Écarté — endpoints events supprimés de l'API                                                                                                                                                                                     |
| Setlist.fm                         | API REST gratuite (clé)           | Hors scope — données rétrospectives uniquement (setlists passées), pas d'agenda à venir                                                                                                                                          |

## Ticketmaster Discovery v2

- Clé API dans `app_config` (configurable depuis `/admin`) : `TICKETMASTER_API_KEY`
- Classifications envoyées à l'API : `music`, `opera`, `musical` — `theatre` exclu
- **Normalisation** : avec `locale=fr`, TM retourne les segments en français. `normaliserClassification()` dans le module `sources` les remappe avant persistance en base
- Fetch par artiste (`attractionId`) et par région (département)
- Batching : lots de 20 `attractionId` pour `FetchArtistesBatchJob`
- Clé `app_config` `TM_QUOTA_JSON` : quota TM persisté en JSON brut (non chiffré)

**Classe Java** : `fr.strapontin.sources.TicketmasterSource`

**Timeout HTTP (v2.7.0, #887)** : connexion 10s/lecture 30s via `sources.ClientHttpFactory` — seule source du module (avec Eventim) sans timeout jusqu'ici, ce qui risquait de faire pendre indéfiniment un thread Quartz sur un hoquet réseau. Nécessaire pour activer `wait-for-jobs-to-complete-on-shutdown` côté worker sans risquer de bloquer un déploiement (voir wiki Déploiement).

### Centroïdes et rayons des départements

La table `CENTRES_DEPT` dans le module `sources` contient la latitude/longitude du centroïde et le rayon de recherche de chacun des 95 départements métropolitains. Ces données servent de paramètre `geoPoint` + `radius` pour les appels `fetchRegion`.

**Génération** : script one-shot `scripts/fetch-bboxes-depts.mjs`. La table est statique dans le code.

### Département : jamais posé pour une salle hors de France (v2.8.4, #1100)

`MapeurEvenementTM.extraireInfosVenueTM` tronquait aveuglément les 2 premiers chiffres du code postal reçu de TM en département français (`Normalisation.extraireDeptFrancais`), sans jamais vérifier le pays de la salle. Constaté en prod : « Rockhal » (Esch-sur-Alzette, Luxembourg, code postal `4351`) portait `dept='43'` — Haute-Loire, département français dont c'était l'unique occurrence en base. `dept` n'est désormais posé que si `venue.country.countryCode` (champ TM confirmé via la doc officielle) vaut `FR` ou est absent (comportement historique conservé par défaut, aucun cas contraire connu). Scope volontairement restreint à TM : Eventim (France uniquement) et Digitick n'exposent aucun champ pays comparable et n'ont montré aucun cas similaire.

### Statut de vente : protection cross-source et prévente (v2.8.4, #1101-#1104)

Quatre bugs distincts de la même famille, tous trouvés au même check de fiabilité :

- **Écrasement silencieux par une source qui ne connaît pas le statut (#1102)** : `PersisteurConcertsDb.SQL_UPSERT_CONFLIT` protégeait `statut` via une condition sur `concerts.source = 'ticketmaster' AND EXCLUDED.source = 'eventim'` — mais `source` elle-même est écrasée sans condition à chaque upsert, la protection ne survivant donc pas à deux cycles Eventim/Digitick consécutifs sur le même concert (le second cycle voit déjà `concerts.source='eventim'`, la condition ne matche plus). Remplacé par `statut = COALESCE(EXCLUDED.statut, concerts.statut)` (hors `cancelled`/`rescheduled`/`postponed`, toujours protégés) — indépendant de la source, protège tant qu'aucune source n'envoie explicitement un statut différent.
- **Perte en mémoire lors de la fusion intra-lot (#1104)** : `Dedoublonner.choisirMeilleur` (module `core`) départage deux concerts en conflit du même cycle de fetch (TM+Eventim combinés) par `scoreCompletude` (heure/ville/dept/url), sans compter le statut — en cas d'égalité, le départage tombe sur la richesse diacritique du nom d'artiste, sans rapport avec la fiabilité de l'information de vente. `scoreCompletude` compte désormais aussi la présence d'un statut connu.
- **Prévente jamais réévaluée quand la fenêtre est dépassée (#1103)** : `MapeurEvenementTM.extraireInfosVenteTM` requalifiait un event `offsale` en `presale` dès qu'une date de prévente était connue (`sales.presales[0].startDateTime`), sans vérifier qu'elle était encore dans le futur — contrairement à la branche `sales.public` (`ouverturePublique`), qui vérifiait déjà `estDansLeFutur`. Un concert dont TM renvoie toujours `offsale` avec une prévente déjà passée sans confirmation de vente publique restait indéfiniment affiché « en prévente ».
- **Notification prévente sur un event TM de type package (#1101)** : un event TM « package » (offre VIP/bundle, ex. `ticketmaster.fr/fr/pack/package-angele-.../idpack/...`) est mappé et persisté comme un event standard, avec le même traitement de statut — un utilisateur reçoit une notification « prévente » pour un pack, sans accès à un achat de billetterie standard. TM n'expose aucun champ documenté distinguant un package d'un event standard ; seul le motif d'URL `/pack/` (constant sur tous les cas observés en prod) permet de le détecter. `MapeurEvenementTM` neutralise le statut de vente (`null`) pour ces events, sans les exclure de la persistance (le concert reste visible).

### Casse des noms de salles

TM retourne les noms de salles en TOUT MAJUSCULE pour les événements France. Deux couches corrigent ce problème :

**Couche 1 — déduplication** : quand TM et Eventim couvrent le même concert, le nom de salle avec le plus de diacritiques est retenu (Eventim retourne les noms avec casse correcte).

**Couche 2 — source TM** : `mapEvenement()` applique un title-case français (`core.Normalisation.normaliserCasse`, mutualisé avec Eventim depuis v2.7.0 lot 6 #921) sur les noms tout-majuscule. Les articles courants (de, du, le, la…) restent en minuscules. La lettre suivant une apostrophe est capitalisée (`L'OLYMPIA` → `L'Olympia`).

### Pagination et taille de page

| Appel                         | Taille de page | Pagination                                 |
| ----------------------------- | -------------- | ------------------------------------------ |
| `fetchArtiste` (1 artiste)    | 200 (max TM)   | Non (rarement > 200 concerts FR)           |
| `fetchSalle` (1 salle)        | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) |
| `fetchArtistesBatch` (20 IDs) | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) |
| `fetchRegion` (par dept)      | 200 (max TM)   | Oui — jusqu'à 5 pages (1 000 concerts max) |

### Fenêtre temporelle

`fetchRegion` et `fetchSalle` limitent les résultats aux **6 prochains mois**. `fetchArtiste` et `fetchArtistesBatch` n'ont **pas de limite de date**.

### Plafonnement de pagination — observabilité (v2.7.3, #995)

Le log `NB_PAGES_MAX atteint` (émis par `fetchToutesPages` quand un centre de recherche dépasse les 5 pages/1000 concerts disponibles) inclut désormais un champ `contexte` identifiant la requête en cause : `dept=NN` pour `fetchRegion`, `salle=venueId` pour `fetchSalle`, `lot` pour `fetchArtistesBatch`. Avant ce correctif, impossible de distinguer quel département était chroniquement plafonné (369 occurrences/7j observées le 19/07/2026, au moins 10 valeurs `total=` distinctes et récurrentes — le département 75/Paris ressortait avec quasi-certitude, les autres non identifiables faute de ce contexte).

### Guard quota et cadence (v2.7.3, #996)

Avant chaque `FetchArtistesBatchJob` et `FetchRegionJob`, le quota TM est lu depuis `app_config` (`TM_QUOTA_JSON`) via `GestionQuotaTM`.

**Incident du 18/07/2026** : le quota (5000 requêtes/jour) est tombé à `dispo=25` dès 19h00, suspendant tous les fetchs TM le reste de la soirée. Cause : #966 (correctif du mismatch de préfixe `tm:`/`ticketmaster:`, déployé le 17/07) tournait pour la première fois à pleine échelle, débloquant `FetchSallesAllJob` pour de vrai — celui-ci refetchait individuellement les **255 salles** ayant une source TM configurée, à chaque cycle du cron adaptatif (11x/jour), soit ~2800-3300 requêtes/jour rien que pour ce job.

**Correctifs** :

- `FetchSallesAllJob` restreint aux salles **suivies** (`user_salles`, ~19 salles en prod) — les salles non suivies n'apportent aucune valeur : un artiste suivi qui y jouerait est de toute façon déjà détecté par `FetchArtistesBatchJob` (recherche nationale par nom, indépendante du département).
- `FetchRegionJob` passe du cron adaptatif (11x/jour) à **1 seul batch nocturne** (02h) — `DecouverteService` en est l'unique consommateur (`WHERE dept = ANY(:depts)`, aucune jointure `user_artistes`/`user_salles`), browse-only, sans notification associée. Les matches d'artistes/salles suivis restent couverts par `FetchArtistesBatchJob`/`FetchSallesAllJob`, indépendants de cette fréquence.

Le plafond de pagination TM (ci-dessus, #995) reste un problème structurel séparé, non résolu par ce changement de cadence.

### Identifiant `identifiant_externe` ambigu (v2.7.8, #1041)

`WorkerFetchService.fetchTMParArtistes` détecte désormais le cas où un même artiste suivi possède plusieurs `artiste_sources.identifiant_externe` distincts pour la source `ticketmaster` (`COUNT(DISTINCT ...)` dans la requête de lot) — signe d'un rattachement TM ambigu ou concurrent, jamais résolu automatiquement. Le fetch TM est ignoré pour cet artiste sur le cycle en cours (plutôt que d'interroger un identifiant potentiellement faux) et `necessite_intervention_le` est posé, orientant vers une résolution manuelle admin (`corrigerIdentifiantTm`, voir CLAUDE.md section Référentiel). Un log diagnostique liste les `attractionId` réellement envoyés à TM par lot, pour faciliter l'investigation d'un futur cas similaire.

### Échec HTTP distingué d'un résultat vide (v2.7.8, #1043)

`TicketmasterSource`/`EventimSource` ne distinguaient pas, dans leurs logs, un échec HTTP réel (timeout, 5xx, erreur réseau) d'un résultat légitimement vide (aucun concert programmé) — les deux produisaient la même ligne INFO trompeuse `total=0`. `ResultatMultiPage` (TM) et `ResultatArtisteEventim` (Eventim) portent désormais un flag `succes`, agrégé sur toutes les pages/appels d'un fetch ; un échec réel est loggé en WARN, distinct d'un `total=0` légitime resté en INFO. `DigitickSource` n'a pas eu besoin du même correctif : sa ligne de log équivalente est structurellement inatteignable après un échec déjà catché en amont.

## Eventim France

- API publique, aucune clé nécessaire — `webId=web__eventim-fr`
- Endpoint base : `https://public-api.eventim.com/websearch/search/api/exploration`
- Recherche artiste en 2 étapes :
  1. `/v1/attractions?search_term=nom` → récupère l'`attractionId` (correspondance exacte normalisée obligatoire — pas de fallback sur le premier résultat)
  2. `/v1/products?attraction_ids=id` → récupère les événements
- Fetch par lieu/villes (v3.0.1, #1261/#1262) : voir [section dédiée](#fetch-par-lieu-et-par-villes-v301-1261-1262). L'ancien fetch région `/v1/products?query=dept&in_stock=true` ne couvrait en réalité que les 2-3 prochains jours : `query` est ignoré par l'API, et la pagination plafonnée ne laissait voir que les premiers concerts nationaux triés par date.
- **Statut des concerts Eventim** : l'API ne distingue pas « prévente non ouverte » et « complet » — les deux cas renvoient `inStock=false`. Aucun statut n'est donc stocké pour les concerts Eventim (`statut=null`). Les badges Prévente/Complet viennent uniquement de Ticketmaster.
- **Timeout HTTP (v2.7.0, #887)** : connexion 10s/lecture 30s via `sources.ClientHttpFactory` — corrige une documentation obsolète (« 15s par appel ») : `EventimSource` n'avait en réalité aucun timeout configuré avant #887.

**Classe Java** : `fr.strapontin.sources.EventimSource`

### Paramètres API Eventim testés et validés

| Paramètre               | Valeurs                                          | Fonctionnel                                                    |
| ----------------------- | ------------------------------------------------ | -------------------------------------------------------------- |
| `categories`            | `"Concerts & Festivals"`, `"Classique & Danse"`  | ✅ — les libellés TM (`music`, `opera`) retournent 0 résultats |
| `city_names`            | ex. `Lyon`, `Paris` (10 valeurs max)             | ✅ — vrai filtre géo par ville, insensible à la casse, orthographe Eventim exacte ; sans effet sur les villes sans slug (« Paris 07 ») |
| `venue_names`           | ex. `LEMPREINTE SAVIGNY LE TEMPLE CEDEX`         | ✅ — filtre exact par lieu (v3.0.1)                            |
| `query`                 | ex. `75`                                         | ❌ — ignoré pour un département (résultats nationaux)          |
| `postal_code`           | ex. `75007`                                      | ✅ — code postal exact, une seule valeur (v3.0.1)              |
| `top`                   | 1 à 50                                           | ⚠️ obligatoire avec `attraction_ids` et `postal_code` (400 « Insufficient parameter given » sans), facultatif avec `city_names`/`venue_names` ; au-delà de 50 : 400 ; fait ignorer `page` (mesuré le 28/09/2026) |
| `page`                  | 1 à `totalPages` (≤ 103)                         | ✅ sans `top` — ❌ ignoré dès que `top` est présent (première page toujours renvoyée), aucun paramètre de décalage (`skip`, `offset`, `start`… sans effet) ; au-delà de 103 pages : 400 ; ~20 produits par page, taille imposée (`size`/`pageSize`/`limit` sans effet) ; `totalResults` compte des produits qu'aucune page n'expose (Lyon : 2267 annoncés, 26 pages couvrant pourtant toute la période), seul `totalPages` borne la pagination (mesuré le 28/09/2026). Plafond observé 103 pages, pages vides) |
| `in_stock`              | `true` / `false`                                 | ✅ — filtre billetterie ouverte                                |
| `time_from` / `time_to` | `HH:mm`                                          | ✅ — filtre par heure de début                                 |
| `date_from` / `date_to` | `yyyy-MM-dd`                                     | ✅ — déjà utilisé                                              |
| `sort`                  | `DateAsc`, `Recommendation`, `Rating`, `NameAsc` | ✅ — déjà utilisé                                              |

`categories=music` (valeur Ticketmaster) retourne systématiquement 0 résultats — les catégories Eventim sont des libellés français (`EventimSource.CATEGORIES_REGION`).

### Format `startDate` — heure et timezone

`liveEntertainment.startDate` : `"2026-06-28T16:00:00+02:00"` — heure locale Paris avec offset timezone.
`parseDateEventim()` extrait les 5 chars après `T` → `"16:00"`. Les concerts sans heure définie retournent `T00:00:00`, mappé à `heure = null`.

### Nom d'artiste Eventim — extraction depuis le titre

Le champ `name` retourné par Eventim est le **titre de l'événement** (ex. `"Coldplay - Music Of The Spheres World Tour"`). Dans `mapProduit()` :

- Pour `fetchArtiste` : le nom recherché est utilisé directement (`artisteFallback`)
- Pour `fetchRegion` : `extraireNomArtiste(titre)` tronque le titre avant le premier séparateur `-` ou `:`

Les concerts de festival multi-artistes (ex. `name = "POSITIV Lyon Invite la Kermesse Festival"`) ne permettent pas d'extraire un artiste précis depuis le titre — seul le fetch artiste par `attraction_ids` garantit l'attribution correcte.

### ID venue — non disponible

L'objet `location` retourné par `/v1/products` ne contient que `city`, `name`, `postalCode`, et `geoLocation`. Aucun identifiant de salle stable n'est exposé (`venueId`, `locationId`, etc.). `ConcertBrut.salleSourceId` reste `null` côté Eventim — `salle_sources` ne peut pas être peuplée depuis cette source (ticket #629).

### `rechercherAttractionId` — correspondance exacte + containment Eventim

Ticketmaster : la recherche `/attractions.json?keyword=nom&size=10` retourne jusqu'à 10 attractions. La méthode itère sur tous les résultats et retourne l'`id` de la première attraction dont le nom normalisé correspond exactement. Si aucune correspondance n'est trouvée dans les 10 premiers résultats, `null` est retourné et un `WARN` est journalisé (ticket #654 — `size=1` manquait "Shy'm" si TM triait "Shy" en premier par popularité).

Eventim : même logique sur `/v1/attractions?search_term=nom`. Si aucune correspondance exacte n'est trouvée, un second passage cherche une **correspondance par containment** : si `normaliserTexte(résultat).contains(normaliserTexte(terme))` et `terme.length() >= 2` (longueur brute), l'attraction est acceptée (ticket #661 — couvre le cas `-M-` retourné comme `-M- Matthieu Chedid` par Eventim). Si ni l'exact ni le containment ne réussissent, la méthode retourne `null` et un `WARN` est journalisé (ticket #626 — garde contre les faux positifs comme "Shy'm" → "Shy").

**Visibilité des containments acceptés (v2.7.5, #1013)** : le containment n'a qu'un garde-fou minimal (longueur brute du terme) — aucune vérification contre une source indépendante (Deezer/Wikidata déjà disponibles pour l'artiste suivi) avant d'accepter le résultat. Investigation confirmée sur les 113 artistes suivis (9 jours d'historique journalctl) : 3 déclenchements du repli, dont 1 correct (`-M-` → `-M- Matthieu Chedid`) et 2 mauvais matchs — `P!nk` → `Mr P!nk` (dormant, 0 concert actuellement) et surtout `Furies` → `Love & Furies` (**contamination active confirmée**, 2 concerts du festival Starsterre faussement attribués au groupe suivi). Contrairement à TM (`identifiant_externe` persisté, résolu une fois), Eventim ne persiste aucun identifiant — `rechercherAttractionId` est rappelé à chaque cycle (11+/jour), donc le risque n'est pas un lien figé mais une ré-évaluation permanente : dès qu'un nouvel événement apparaît pour l'entité mal appariée, il est inséré silencieusement comme un concert de l'artiste suivi.

Le seul log existant était un `log.info` SLF4J (journalctl uniquement, jamais dans `logs_admin`, invisible pour toute revue admin). `EventimSource` accumule désormais chaque containment accepté depuis le dernier prélèvement (`preleverContainmentsAcceptes`, même pattern que `BilanFetch`/`CompteurBilanFetch`) ; `WorkerStatsService.remonterContainmentsEventim` les journalise en `logs_admin` niveau `warn` à chaque cycle `fetch:*`, visibles dans l'onglet admin Logs pour une vérification manuelle rapide.

**Prévention effective (v2.7.6, #1022)** : la visibilité seule (#1013 ci-dessus) n'empêchait rien — la contamination `Furies` → `Love & Furies` s'est reproduite à chaque cycle nocturne après son nettoyage manuel (jalon 2.7.5 lot 2), défaisant le correctif de données à répétition (confirmé en logs les 22-23/07, réinsertion des 2 mêmes concerts à 23h/01h/05h/07h). `SourceConcerts.fetchArtiste` gagne une variante à 3 paramètres (`nom`, `deezerId`, `wikidataId`, défaut délégué à la variante à 1 paramètre) — `EventimSource` la surcharge : dès que l'artiste a déjà un `deezerId` **ou** un `wikidataId` connu (identité confirmée par une source indépendante), le containment est désactivé et seule une correspondance exacte est acceptée. Il reste autorisé pour un artiste dont l'identité n'est pas encore confirmée (cas `-M-` ci-dessus, ni Deezer ni Wikidata connus à ce stade). `WorkerFetchService.executerFetchArtistesBatch` alimente `deezer_id`/`wikidata_id` depuis `artistes` dans la requête de lot et les transmet à `fetchArtiste`.

### Ville Eventim — correction petite couronne

`dept` est dérivé de manière fiable du code postal (`core.Normalisation.extraireDeptFrancais`, mutualisé TM/Eventim/Digitick depuis v2.7.0 lot 6 #920), mais le champ `city` d'Eventim renvoie parfois `"Paris"` comme libellé régional/marketing pour des salles de la petite couronne (ex. La Seine Musicale à Boulogne-Billancourt, Stade de France à Saint-Denis) alors que le département réel n'est pas 75.

`corrigerVilleEventim(ville, dept, salle)` détecte l'incohérence (`dept != 75` et `ville == "Paris"`) et tente d'extraire la commune depuis le nom de la salle, de forme `"Salle - Commune"` (ex. `"La Seine Musicale - Boulogne Billancourt"` → `"Boulogne Billancourt"`). Si le nom de la salle ne contient pas ce séparateur, la ville reçue est conservée et un avertissement est journalisé.

### Détection de panne source (tickets #901, #909, #912)

Du 2026-07-09 au 16-07-2026, Eventim a été bloqué à 100 % par Akamai. La panne est passée inaperçue 5 jours : les échecs HTTP sont journalisés en `WARN` (jamais `ERROR`), or `AlerteLogsAdminService` ne surveille que `logs_admin` niveau `error`. Un bilan cumulé (appels/erreurs) avec escalade `logs_admin` a d'abord été ajouté à Eventim (#901), dupliqué sur TM, puis factorisé et généralisé à toutes les sources et canaux de notification (#909/#912) — ce qui suit couvre le mécanisme actuel. Le déblocage effectif d'Eventim est documenté plus bas (#904).

`core.BilanFetch` (record, module `core` — sans dépendance Spring) porte le bilan et la logique d'escalade partagée :

```java
public record BilanFetch(int appels, int erreursHttp) {
  public boolean panneTotale(int seuilAppelsMin) { ... }
  public Optional<EntreeLog> evaluer(String typeJob, String nomSource, int seuilAppelsMin) { ... }
}
```

`evaluer()` centralise la décision niveau/message/meta — remplace l'ancienne logique dupliquée entre `remonterBilanTm`/`remonterBilanEventim`. `core.CompteurBilanFetch` (compteur `AtomicInteger` composable, `enregistrerAppel()`/`enregistrerErreur()`/`preleverBilan()` get-and-reset) est composé par chaque source plutôt que dupliqué :

- `TicketmasterSource` — incrémenté dans `fetchPage` (seul point d'appel HTTP réel du chemin fetch)
- `EventimSource` — incrémenté dans `chargerPageProduits` (×2 surcharges) et `rechercherAttractionId` — pas sur le cas « aucune correspondance », résultat légitime, pas un échec
- `DigitickSource` (#909) — incrémenté dans `fetchSalle`
- `ResolveurNomCanonique`/Deezer (#912) — incrémenté dans `rechercherDeezerArtiste`
- `NotificationDigestService.envoyerPush` (#912) — un compteur par cycle de digest, incrémenté par tentative d'envoi push individuelle ; `ABONNEMENT_MORT` (410/404) n'est **pas** compté comme une erreur (nettoyage normal d'un abonnement mort, pas une panne du canal)

`sources.SourceAvecBilanFetch` (interface, méthode unique `preleverBilan()`) est implémentée par `TicketmasterSource`/`EventimSource`/`DigitickSource`/`ResolveurNomCanonique`. `WorkerService.remonterBilan(typeJob, nomSource, bilan)` (méthode générique unique, appelée depuis `enregistrerStatJob` à la fin de chaque job `fetch:*`) itère sur `List<SourceConcerts> sources` via `instanceof SourceAvecBilanFetch` — ajouter une nouvelle source au bilan ne nécessite plus de modifier `WorkerService`. Deezer (`ResolveurNomCanonique`, pas un `SourceConcerts`) est remonté explicitement par nom. `concertsManques` (spécifique à TM, pagination plafonnée à `NB_PAGES_MAX`) reste hors du tronc commun appels/erreurs, remonté séparément (`remonterBilanConcertsManquesTm`, toujours `warn`, jamais d'escalade). `NotificationDigestService` remonte son propre bilan push dans le `finally` d'`executerDigest`, via le même `LogsAdminWorker.inserer` que `WorkerService`.

Seuil d'escalade (`BilanFetch.SEUIL_APPELS_MIN_ALERTE_DEFAUT = 3`, commun à toutes les sources/canaux) :

- 0 appel → rien à signaler.
- 100 % d'échecs sur **au moins 3 appels** → `logs_admin` niveau **`error`** — capté automatiquement par `AlerteLogsAdminService`. Le seuil évite une fausse alerte sur un cycle mono-appel victime d'un aléa réseau isolé.
- échec partiel → niveau `warn` (visibilité seule, non alertant).

### Résolution de nom canonique — `ResolveurNomCanonique` (Deezer, v2.7.10 #1063)

`ResolveurNomCanonique.rechercherDeezerArtiste` (module `sources`) interroge `GET /search/artist?q=<nom>` pour retrouver l'orthographe canonique d'un artiste avant persistance — distinct de l'autocomplete `/artistes` (ci-dessous), utilisé côté fetch worker plutôt que côté UI.

**Comparaison de popularité entre candidats (#1063)** : jusque-là, seul le 1er résultat Deezer (`limit=1`) était retenu s'il passait le seuil de similarité (0.7), sans jamais le comparer aux autres candidats disponibles — Deezer classe ses résultats par pertinence textuelle de recherche, pas par popularité. Confirmé en prod le 14/08 : la recherche `"Young Thug"` renvoyait en 1ère position `"Young T.H.U.G."` (`id=1062315 nb_fan=323`, artiste marginal) avant le vrai rappeur mondialement connu (`id=1590752 nb_fan=1 547 139`), présent en 2e position mais jamais consulté. Corrigé : la recherche interroge désormais 5 résultats (`limit=5`), et retient parmi ceux qui passent le seuil de similarité celui de plus forte popularité (`nb_fan`) plutôt que le premier de la liste. **Limite assumée, non couverte** : le mécanisme ne peut arbitrer que lorsque le bon candidat est réellement le plus populaire des deux — "The 5 Rosies" (groupe hommage AC/DC français, petite notoriété) reste résolu à tort vers "The Posies" (groupe alternatif américain sans rapport, bien plus populaire et passant lui aussi le seuil de similarité ~0.75) : popularité et pertinence pointent ici dans des directions opposées, aucun signal Deezer disponible ne permet de trancher sans deviner (même famille de limite que Van Halen, #770).

**Classifications structurellement non musicales (#1063)** : `WorkerFetchService.estEligibleResolutionDeezer` n'excluait que la classification TM `"theatre"` de la résolution Deezer (Deezer ne référence pas les spectacles d'humour/théâtraux). Confirmé en prod les 15-16/08 : `"Holiday On Ice"` (spectacle sur glace mondialement connu, classification TM `"divers"`) résolu à tort vers `"Holiday Nice"` (`nb_fan=84`, artiste marginal sans rapport, seul résultat Deezer pour cette recherche) — 3 concerts réellement corrompus en base (insertions neuves, pas de ligne existante pour absorber l'écart via la clause `CASE ... unaccent` de l'upsert). `CLASSIFICATIONS_NON_MUSICALES` (`"theatre"`, `"divers"`, `"sports"`) remplace l'exclusion mono-valeur — ces trois classifications TM ne correspondent structurellement à aucun contenu musical référençable sur Deezer.

**Seuil de confiance relevé à 0.85 (v2.8.0, #1069)** : le correctif #1063 ci-dessus protège le cas où le bon artiste ET un homonyme marginal sont tous deux présents dans le top-5 Deezer, mais pas celui où le vrai artiste n'y apparaît pas du tout — seul un homonyme sans rapport mais mieux référencé franchit alors le seuil et est retenu par défaut. Constaté en prod le 18-20/08 : `SEUIL_CONFIANCE_DEEZER=0.7` laissait passer des paires réellement sans rapport (similarité Levenshtein normalisée) — Monolord/Jon Lord=0.750, The Brooks/The Kooks=0.800, Sara Correia/Sara Carreira=0.846 — 13 concerts corrompus en base sur cette seule fenêtre. Relevé à 0.85 (toutes les paires corrompues constatées restent en dessous) ; un vrai rapprochement légitime (accent, casse, article) reste identique après normalisation (similarité 1.0), jamais dans cette zone grise. Remédiation des 14 concerts déjà corrompus (le ticket en comptait 13, un cas supplémentaire trouvé) vérifiée via `concerts.url` (slug TM jamais réécrit par la résolution Deezer) avant toute écriture.

**Correspondance exacte prioritaire sur la popularité (v2.8.5, #1114)** : les correctifs ci-dessus protègent contre un homonyme _marginal_ mieux référencé, mais pas contre un homonyme _approximatif_ franchement plus populaire que le bon artiste. Constaté en prod : « The Halo Effect » (groupe metal suédois réel) réécrit en « The Hall Effect » (homonyme, 20 076 fans contre 10 837, similarité ~0.94 au-dessus du seuil). Un candidat dont le nom normalisé correspond exactement au nom recherché l'emporte désormais toujours sur un homonyme approximatif, même moins populaire — la popularité ne départage plus qu'entre plusieurs candidats eux-mêmes exacts.

### Déblocage Eventim (ticket #904) — le diagnostic TLS/Awin était erroné

Le ticket #904 avait initialement conclu à un fingerprinting TLS Akamai (JA3/JA4) nécessitant le programme d'affiliation payant Awin. **Ce diagnostic était faux**, invalidé par une revérification complète le 15-16/07/2026 : des tests curl répétés (poste hors infra Strapontin **et** IP prod elle-même, TLS/JA3 différents dans les deux cas) montrent que le blocage 403 ne dépend que du header `User-Agent` :

| `User-Agent` envoyé                            | Résultat                                                 |
| ---------------------------------------------- | -------------------------------------------------------- |
| Chrome complet (ancien header `EventimSource`) | 403                                                      |
| Firefox réaliste                               | 403                                                      |
| `Mozilla/5.0` seul                             | 403                                                      |
| Aucun UA custom (défaut curl)                  | 200                                                      |
| `Java/25.0.1` (défaut JDK)                     | 200                                                      |
| UA vide                                        | 403 (nécessite un UA non vide, juste pas « navigateur ») |
| `StrapontinBot/1.0 (...)`                      | 200                                                      |

Stable sur rafale (10 appels rapprochés) et pagination à 200ms d'intervalle (comportement réel du worker). Le JSON retourné sans UA navigateur est complet et exploitable — même structure `typeAttributes.liveEntertainment` qu'attendu par `mapProduit`.

`git log` a montré que les headers Chrome complets de `EventimSource` dataient du 19/05/2026 (commit `231c026`, _"headers navigateur complets (contournement anti-bot)"_) — un contournement d'un tout autre problème, plus simple, qui a fonctionné deux mois. Akamai a manifestement durci sa règle le 09/07 pour cibler spécifiquement les clients qui _prétendent_ être un navigateur sans en avoir la signature réelle, transformant ce contournement en déclencheur du blocage.

**Correctif** : `EventimSource.USER_AGENT` = `"StrapontinBot/1.0 (+https://strapontin.kwaite.fr)"`, identifiant honnête et non-navigateur. Retrait des headers devenus incohérents : `sec-ch-ua`/`sec-ch-ua-mobile`/`sec-ch-ua-platform`/`Sec-Fetch-Dest`/`Sec-Fetch-Mode`/`Sec-Fetch-Site`/`Referer`/`Origin`.

**Second bug latent, découvert en testant le correctif en LXC dev** (pas en tests unitaires mockés) : une fois le 403 levé, les appels échouaient encore — `RestClientException: Error while extracting response`. Cause : `Accept-Encoding: gzip, deflate, br` (même commit de mai, jamais retiré) faisait répondre Eventim en gzip, et `SimpleClientHttpRequestFactory` (JDK `HttpURLConnection`, introduit par #887 le 08/07/2026 — la veille du blocage Akamai) ne décompresse **pas** automatiquement la réponse quand l'appelant fixe lui-même `Accept-Encoding` ; ce comportement transparent du JDK ne s'applique que si ce header est absent (le JDK ajoute alors son propre `Accept-Encoding: gzip` et décompresse seul). Ce bug était donc latent depuis le 08/07 mais totalement masqué par le blocage 403 du 09/07 — sans un test réel en environnement dev, il serait resté invisible après la correction du User-Agent. Corrigé en retirant `Accept-Encoding` des headers par défaut.

Test de régression : `EventimSourceTest` utilise `MockRestServiceServer.bindTo(EventimSource.builderAvecHeadersParDefaut())` — lié à la configuration réelle de production (pas une configuration ad-hoc) — pour vérifier que `User-Agent` vaut `EventimSource.USER_AGENT` et qu'`Accept-Encoding` est absent.

## Deezer Search API — autocomplete artiste

Utilisé exclusivement dans la page `/artistes` pour proposer des suggestions lors de la saisie (≥ 2 caractères).

- API publique, sans clé, sans auth
- Résultats triés par `nb_fan` décroissant
- Timeout 5 s — dégradation gracieuse si Deezer est indisponible
- Complémente la recherche en base : si la base retourne moins de 3 résultats, Deezer est interrogé pour compléter

**Classe Java** : `fr.strapontin.sources.deezer.DeezerClient`

## Wikidata + OSM — enrichissement (v2.6.0)

Enrichissement du référentiel salles/artistes (noms canoniques, IDs tiers) — pas une source de concerts. Voir [Architecture — Enrichissement Wikidata/OSM/Deezer](Architecture#enrichissement-wikidataosmdeezer-et-réconciliation-nocturne-v260--706711716) pour l'architecture complète (interfaces, orchestration, job nocturne).

- **Overpass (OSM)** : `https://overpass-api.de/api/interpreter` (instance de référence officielle — retour depuis v2.7.8 #1035, voir ci-dessous). Découverte initiale des salles par nom, tags `amenity=music_venue|arts_centre|theatre`. Batch 25 salles/requête, 1000ms entre requêtes. Overpass n'est plus un passage obligé : les salles qu'il ne trouve pas restent éligibles à la découverte Wikidata directe par nom (voir ci-dessous). Le filtre `["name"~"regex"]` normalise l'apostrophe droite en classe de caractères `[‘’]` (v2.6.2, #783) pour matcher aussi l'apostrophe typographique courbe fréquente sur OSM (ex. « L'Empreinte » Strapontin ↔ « L'Empreinte » OSM) — le matching se fait côté serveur Overpass sur le nom brut, la normalisation applicative (`Normalisation.normaliserTexte`) n'intervenant qu'après réception de la réponse.
  - **Migration d'instance (v2.7.3, #990)** : `overpass-api.de` (instance de référence officielle, alias `gall`/`lambert.openstreetmap.de`) a traversé un incident de surcharge documenté depuis avril 2026 (wiki.openstreetmap.org/wiki/Overpass_API/status) — 504 systématique pendant plus de 3 mois, aucune contribution du cycle nocturne pendant tout cet incident. `overpass.karte.io` (cité dans le ticket #711 d'origine) n'existe pas (DNS en échec) ; `overpass.openstreetmap.fr`/`kumi.systems`/`private.coffee`/`maps.mail.ru` tous injoignables ou instables au test du 19/07/2026. Seul `overpass.osm.ch` a répondu correctement (HTTP 200 en 1,7s sur une requête représentative). Aucune politique de rate-limit publiée sur cette instance (contrairement à `overpass-api.de`) — délai entre appels porté à 1750ms par prudence.
  - **Retour vers `overpass-api.de`, requête par département (v2.7.8, #1035)** : `overpass.osm.ch` (SOSM, association OSM suisse) s'est révélé de facto limité au territoire suisse pour un usage soutenu — solution de repli non pérenne, contrairement à ce que le test ponctuel du 19/07 laissait supposer. Cause racine du 504 systématique d'`overpass-api.de` : la requête d'origine interrogeait une bounding box France métropolitaine entière (`41.0,-5.5,51.5,10.0`), un volume que l'instance de référence, sous forte charge publique, ne pouvait plus absorber. `enrichirLot` groupe désormais les salles candidates par département et interroge chacune séparément via `around:rayon,lat,lng` (centre + rayon connus par département, réutilisés depuis `TicketmasterSource.CENTRES_DEPT`, marge de 5km) au lieu de la France entière — requête bien plus légère, qui restaure la fiabilité d'`overpass-api.de` en pratique. Retry (2 essais, délai 5s) sur erreur réseau/HTTP uniquement, jamais sur un résultat à 0 candidat légitime. `EnrichissementSallesService` journalise une alerte `logs_admin` si un cycle traite ≥ 20 candidats sans en enrichir aucun (détection d'un cycle structurellement improductif, le même angle mort qu'avait laissé passer la panne de 3+ mois sans alerte).
- **Wikidata SPARQL** : `https://query.wikidata.org/sparql`. User-Agent obligatoire (`Strapontin/2.6.0 (https://codeberg.org/Kwaite/strapontin; kwaite@hotmail.fr) SpringBoot/4.1` — Wikimedia bloque les requêtes sans User-Agent identifiable). Batch `VALUES` ≤ 50 Q-IDs, cache applicatif 24h, timeout 60s, retry 429 (Retry-After + backoff exponentiel) et 503 (×3).
- **Découverte artiste sans Q-ID connu** : `SERVICE wikibase:mwapi` (recherche indexée Elasticsearch, différent du `wbsearchentities` classique qui ne permet pas de contraintes logiques) combiné à un filtre de type SPARQL transitif (`P31/P279*` groupe, `P31=Q5 + P106/P279*` humain+musicien, humoriste (`Q245068`, ajouté en v2.6.1 #767) **ou auteur comique** (`Q12406482`, ajouté en v2.7.6 #1018) — désambiguïsation sans dépendre de Ticketmaster. Le filtre doit être transitif (`P279*`), pas une égalité stricte : un groupe réel est presque toujours instance d'une sous-classe précise de « groupe musical » (Muse est P31=`Q5741069` « groupe de rock »), une égalité stricte élimine silencieusement la quasi-totalité des groupes.
  - **`Q12406482` distinct de `Q245068` (v2.7.6, #1018)** : Pierre-Emmanuel Barré (déjà le cas motivant #767 ci-dessus) porte en réalité P106=`Q12406482` (« auteur comique »), pas `Q245068` directement — vérifié en direct sur l'API Wikidata que la fermeture transitive P279* de `Q12406482` remonte vers `Q482980`/`Q483501` (auteur/artiste), jamais vers `Q245068`, donc le correctif #767 ne couvrait pas réellement ce cas malgré son intention. Vérification de non-récidive avant de coder (demandée par le ticket) : le P106 de 5 humoristes français réels (Blanche Gardin, Florence Foresti, Gad Elmaleh, Kev Adams, Jamel Debbouze) contrôlé en direct sur Wikidata — tous déjà couverts par `Q245068` ou son sous-type transitif `Q18545066` (« humoriste de scène »), aucun autre trou de couverture trouvé dans cet échantillon.
- **Ambiguïté groupe/personne (v2.6.1, #772)** : un groupe nommé du vrai nom de famille de son fondateur (ex. Van Halen — le groupe et Eddie Van Halen, guitariste fondateur, passent tous deux le filtre de découverte) peut faire remonter deux entités distinctes en tête du classement mwapi sans qu'aucun signal ne permette de trancher laquelle est pertinente. `construireRequeteDecouverte` expose désormais un `?typeMatch` (« humain » vs « groupe » — structurellement exclusifs, `wdt:P31 wd:Q5` interdit l'appartenance à `wd:Q215380`) et remonte les 5 meilleurs candidats au lieu d'un seul ; si plusieurs `typeMatch` apparaissent parmi eux, `decouvrir()` ne rattache rien plutôt que de deviner le rang 1. Décision explicite : pas de tie-break via P6262 (ne couvrirait que les artistes ayant déjà un `attractionId` TM connu, retomberait dans la même logique de pari pour les autres) — détection strictement défensive.
- **Découverte salle sans Q-ID connu** : même mécanisme `mwapi`, mais **sans filtre de type positif** — l'ontologie Wikidata des salles est trop hétérogène (« salle de spectacles polyvalente » `Q1763828` est sous-classe de « gymnase »). Un **filtre négatif** exclut en revanche les entités administratives (`FILTER NOT EXISTS`, région `Q3455524`, département français `Q6465`, commune française `Q484170` — v2.7.8, #1037), les infrastructures de transport (gare `Q55488`, arrêt de tram `Q2175765` — v2.7.9, #1051, constaté en production sur une gare à Villepinte et un arrêt de tram à Bordeaux) et, depuis v2.8.2 (#1084), les commerces (bar `Q187456`, restaurant `Q11707` — constaté sur un bar restaurant homonyme du monument accueillant les concerts, Saline Royale d'Arc-et-Senans, même commune donc invisible pour `villeIncompatible`/`deptIncompatible`) : un nom de salle contenant un nom de département/commune, ou coïncidant par hasard avec le nom d'une infrastructure de transport ou d'un commerce, pouvait sinon matcher cette entité plutôt que le lieu de spectacle réel. `TYPES_EXCLUS` (ces 5 Q-IDs, désormais publique) est réutilisée par `CoherenceWikidataSalleService.revaliderTypes()` pour revalider les `wikidata_id` déjà stockés, ci-dessous.

  **Coordonnées obligatoires sauf exception vérifiée (v2.8.2, #1079)** : la requête exige `wdt:P625` (coordonnées géographiques) — sans ce garde-fou, une recherche par nom seul peut retourner en premier résultat une œuvre culturelle homonyme (constaté en production : pour « L'Olympia », le premier candidat `mwapi` est un _album_ d'Émilie Simon sorti en 2007, `Q3576690`, type « album » `Q482994`, sans coordonnées). Mais cette exigence stricte excluait aussi une salle réelle qui n'en a légitimement pas : « salle Paul-Fort » (Nantes, `Q57315616`), laissant un homonyme sans rapport (« salle Paul Bouin », Basse-Goulaine, `Q105714379`, qui a des coordonnées) devenir l'unique candidat retourné et accepté à un score de similarité pile au seuil (Levenshtein 0.75). Exception vérifiée en direct contre l'API Wikidata : un candidat typé `wd:Q1060829` (bâtiment de salle de concert) est accepté même sans coordonnées — `{ ?item wdt:P625 [] . } UNION { ?item wdt:P31 wd:Q1060829 . }`. Volontairement restreinte à ce seul type vérifié plutôt qu'une liste plus large devinée (risque de réintroduire le cas de l'album, qui n'a aucun type de ce genre). Le candidat est aussi confronté au **département** de la salle (v2.7.9, #1051), déduit du code postal Wikidata (`P281`) de sa commune, en complément de la confrontation par ville (`villeIncompatible`, ci-dessous) : `salles.dept` est fiable dès la création de la salle (issu d'un concert réel), contrairement à `salles.ville` qui peut rester vide au moment de l'enrichissement — c'était précisément le cas des salles rattachées à tort à une gare/un arrêt de tram. Désambiguïsation par correspondance exacte de nom normalisé, **complétée par un containment de tokens asymétrique** (v2.6.1, #769) : Wikidata combine parfois l'ancien et le nouveau nom dans un seul alias (constaté sur « Dôme de Paris », dont le libellé principal Wikidata est « Palais des sports » et l'alias le plus proche « Dôme de Paris - Palais des Sports » — trop long pour satisfaire le containment de caractères ou le Jaccard symétrique de `estDoublonSalle`, seuils calibrés pour des variations courtes). Si tous les tokens significatifs du nom Strapontin (généralement court, le nom commercial actuel) sont inclus dans les tokens du candidat (généralement plus long), la correspondance est acceptée — jamais l'inverse, un candidat plus court reste filtré par `estDoublonSalle` seul. Minimum 2 tokens côté cible pour éviter qu'un nom d'un seul mot corresponde à n'importe quel candidat le contenant, même risque de faux positif qu'un Jaccard non borné.

  **Alias (`skos:altLabel`) et périmètre France (v2.9.1)** : la comparaison de nom porte aussi sur les alias Wikidata, pas seulement le libellé principal — les grandes salles changent régulièrement de nom commercial (sponsoring) et Wikidata conserve souvent l'ancien nom comme libellé principal, le nouveau n'étant qu'un alias (constaté en production : « Accor Arena », nom Strapontin actuel, n'est qu'un alias de l'entité dont le libellé principal Wikidata est resté « Palais Omnisports de Paris-Bercy » — sans vérifier les alias, cette salle ne serait jamais enrichie malgré une entrée Wikidata existante). Réutiliser l'algorithme flou du projet reste raisonnablement sûr ici, les candidats `mwapi` étant déjà restreints aux résultats pertinents pour le nom recherché — mais ce calibrage (Jaccard 0.5, pivot ≥7 chars, pensé pour rejeter les homonymes inter-villes comme « zenith bordeaux »/« zenith caen ») ne couvre pas les homonymes internationaux : un nom propre français perd son identité après suppression des accents et peut coïncider avec un nom anglais sans rapport (constaté en production : « Orléans Arena » → `orleans arena`, strictement identique à « Orleans Arena » `Q3356467`, une salle de Las Vegas, Nevada — correspondance exacte immédiate, aucun seuil flou impliqué). La requête exige donc `wdt:P17 wd:Q142` (pays = France) : Strapontin ne suit que des concerts français, toute salle hors de ce périmètre est nécessairement une fausse correspondance.

- **P6262 (Ticketmaster Attraction ID)** : cross-validation indépendante de TM (#716). Absent de `artiste_sources` → insertion automatique ; différent d'un lien existant → log seul, correction manuelle via l'admin (jamais d'écrasement automatique d'un lien déjà établi).
- **Découverte Deezer sans deezerId connu** : `GET /search/artist?q=` avec correspondance exacte de nom normalisé, indépendante du P2722 Wikidata (fréquemment absent en pratique — constaté sur Yelle, Mademoiselle K, Ycare alors que Deezer référence bien ces artistes).
- **Couverture estimée** : Wikidata référence 30-40 grandes salles françaises ; OSM comble une partie des petites salles (couverture locale meilleure, mais noms moins canoniques). Artistes : bonne couverture Top 1000, en dessous le nom brut de la source reste affiché.
- **Visibilité admin** : `/admin` > Sources affiche Wikidata comme source de métadonnées (nb salles + nb artistes avec `wikidata_id`), au même titre que les autres sources. Overpass n'y figure pas séparément (mécanisme d'assistance interne, pas une source de vérité pour l'admin).

**Classes Java** (`fr.strapontin.sources`) : `OverpassSalleSource`, `WikidataSalleSource`, `WikidataArtisteSource`, `DeezerArtisteSource`, `ClientSparqlWikidata` (client SPARQL partagé, package-private).

### Repli sur nom tronqué — recherche mwapi salle (v2.7.3, #991)

`WikidataSalleSource.decouvrir` échouait quasi systématiquement dès que le nom Strapontin porte un suffixe de sous-salle/qualificatif que TM/Eventim ajoutent — vérifié en direct sur `wbsearchentities` le 19/07/2026 : `"Zenith Toulouse Metropole"` → 0 résultat, `"Zenith de Toulouse"` (nom canonique) → trouvé instantanément (Q3576489, qui a bien un P625) ; idem La Seine Musicale, Palais Garnier. L'échec se produit dans l'appel `mwapi:search` lui-même, avant toute comparaison de candidats — `estDoublonSalle`/le containment asymétrique (#769, ci-dessus) n'ont donc jamais la moindre chance de s'appliquer. Cause dominante des salles jamais enrichies : ces grandes salles à suffixe sont justement celles priorisées par `ORDER BY COUNT(concerts) DESC` (voir rotation ci-dessous), exposées en boucle au même échec sans jamais progresser.

**Correctif** : si la recherche `mwapi:search` sur le nom complet ne retourne aucun candidat, une seconde recherche est tentée sur le nom tronqué au premier séparateur significatif (`-`, `/`, `(`). La validation du candidat reste faite contre le nom complet (`salle.nomNorm()`), inchangée — seule la requête envoyée à Wikidata utilise le nom tronqué.

### Repli sur nom sans dernier mot — ville suffixée sans séparateur (v2.7.10, #1062)

Le repli ci-dessus ne couvre pas une autre convention de nommage fréquente côté sources : la ville accolée au nom de salle **sans** séparateur (`"Salle Poirel Nancy"`, `"La Belle Electrique Grenoble"`, `"Le Colisée Chartres"`) — déjà documenté comme limite connue non codée par #1002 ci-dessous. Vérifié en direct sur l'API SPARQL Wikidata le 17/08 : `mwapi:search "La Belle Electrique Grenoble"` → 0 résultat, `mwapi:search "La Belle Electrique"` → `Q61854481` trouvé immédiatement.

**Correctif** : `decouvrirSansDernierMot` — troisième repli, tenté après l'échec des deux recherches précédentes (nom complet, nom tronqué au séparateur). Retire le dernier mot du nom si au moins deux mots subsistent après ponctuation retirée (`Pattern PONCTUATION_FINALE`, évite une recherche mwapi sale du type `"Zenith Toulouse -"`) — un seul mot restant serait trop générique pour être discriminant. Comme le repli au séparateur, ne change que la requête envoyée à Wikidata : la validation finale reste faite contre le nom complet (`estCorrespondanceAsymetrique`/`estDoublonSalle`, mêmes seuils Levenshtein/Jaccard/pivot déjà calibrés pour rejeter les homonymes inter-villes), aucun relâchement du critère d'acceptation.

### Investigation du taux de réussite chronique ~0-15% (v2.7.10, #1062)

Le garde-fou d'alerte livré par #1057 (v2.7.9) détecte correctement le problème (`logs_admin` niveau `warn` chaque nuit depuis le 13/08, ex. `"enrichissement:salles — taux de réussite chronique trop bas (0/35)"`) mais n'apportait aucun correctif fonctionnel aux deux sources elles-mêmes. Investigation en deux temps, sur données réelles :

- **Overpass, genuinement saturé** — testé en direct (hors tout cycle applicatif, en pleine journée) : même une requête minimale (1 seul nom, sans regex, rayon 5km) déclenche 429/504 après seulement 3 appels espacés de 4s, cohérent avec le `Rate limit: 2` annoncé par `/api/status`. Confirmé sur les logs applicatifs du cycle nocturne réel du 17/08 à 3h : `reconciliation:nocturne — Overpass en échec partiel sur ce cycle (32/50 appels HTTP)`, soit 64% d'échecs — la charge externe touche l'instance à toute heure, pas seulement en journée. Ce bilan d'échec était déjà remonté par `SourceAvecBilanFetch` (#993) mais sous `source=worker` (`WorkerStatsService`) et non `source=reconciliation-nocturne`, ce qui l'avait fait passer inaperçu des premières recherches de cette investigation.
- **Wikidata, pas d'erreur HTTP** — `ClientSparqlWikidata` ne remonte aucun bilan d'échec sur la même période (100% de réponses `200 OK`). Les logs applicatifs (`WikidataSalleSource`, niveau INFO) montrent qu'il s'agit presque systématiquement de recherches légitimement vides (`"aucun candidat exact"`) plutôt que d'un défaut de requête — confirmé en épluchant ~35 candidats d'une nuit réelle : la majorité des salles concernées (petites salles régionales, centres des congrès, clubs) n'ont simplement aucune entrée Wikidata, limite de couverture des données dans la même veine que Plenitude Arena (#1057), pas un défaut de l'algorithme de recherche.

**Correctifs apportés** : `decouvrirSansDernierMot` ci-dessus (comble une part du déficit Wikidata identifiée en creusant ces logs) et durcissement du retry Overpass — 429 (rate-limit, potentiellement partagé avec d'autres utilisateurs de l'instance publique) distingué d'une autre erreur réseau/504, backoff 20s au lieu de 5s pour ne pas aggraver une saturation déjà là ; délai minimal entre lots porté de 1000ms à 3000ms. Le taux de réussite nocturne réel reste borné par la disponibilité de l'instance Overpass publique et la couverture Wikidata des petites salles françaises — deux limites externes documentées plutôt que contournées par un correctif inventé.

### Rotation hebdomadaire `jour_batch` (v2.7.3, #994)

`EnrichissementSallesService`/`EnrichissementArtistesService` sélectionnaient leurs candidats via un plafond fixe (`PLAFOND_NOCTURNE = 500`) + `ORDER BY COUNT(concerts) DESC LIMIT :plafond`. Défaut structurel latent : une entité en échec systématique (cf. #991 ci-dessus, avant son correctif) restait éternellement en tête de tri et, si le stock dépassait 500, aurait empêché les entités moins prioritaires d'être ne serait-ce que tentées — jamais matérialisé en pratique (226 candidats salles < 500 le 19/07/2026) mais latent.

**Solution** : chaque salle/artiste reçoit un jour de traitement (`jour_batch smallint`, 1-7) assigné à la création via une séquence Postgres partagée entre les deux tables (`enrichissement_jour_batch_seq`), portée au `DEFAULT` de la colonne (`(((nextval(...) - 1) % 7) + 1)`) — couvre tous les points d'insertion (worker et web) sans changement de code, et backfille les lignes existantes lors de la migration (ALTER TABLE ADD COLUMN avec DEFAULT non constant réévalue l'expression par ligne). Sélection nocturne : `WHERE jour_batch = EXTRACT(ISODOW FROM CURRENT_DATE)` — `ORDER BY COUNT(concerts) DESC` reste le tri secondaire à l'intérieur du sous-ensemble du jour. Garantit un passage toutes les 7 nuits indépendamment du volume, sans curseur de rotation à persister séparément (le calendrier fait le travail). Sur le stock préexistant (221 salles sans `wikidata_id` le 19/07/2026), les 7 nuits suivant le déploiement couvrent l'intégralité du stock, chaque salle recevant exactement une tentative — au-delà, régime stationnaire (succès sortent du pool, échecs retentés chaque semaine).

Migration : `salles.jour_batch`/`artistes.jour_batch` (V46 web / V25 worker) — schéma + backfill uniquement, aucun appel Wikidata/Overpass déclenché par la migration elle-même.

### Bilan de panne (v2.7.3, #993)

`OverpassSalleSource`, `WikidataSalleSource`, `WikidataArtisteSource` et `DeezerArtisteSource` implémentent désormais `SourceAvecBilanFetch` (même mécanisme que TM/Eventim/Digitick, voir section Eventim ci-dessus) — jusqu'ici elles capturaient leurs erreurs en simple `log.warn` (journalctl uniquement), jamais dans `logs_admin`. La panne Overpass de 3+ mois (#990) n'avait ainsi jamais généré la moindre alerte, même angle mort que l'incident #907. `ClientSparqlWikidata` (partagé entre `WikidataSalleSource`/`WikidataArtisteSource`, mais une instance par source — pas de partage du compteur entre les deux) porte le compteur commun aux deux Wikidata ; Overpass et Deezer ont chacun le leur. `EnrichissementSallesService.remonterBilans()`/`EnrichissementArtistesService.remonterBilans()` (méthode générique par service, même principe que `WorkerStatsService.remonterBilan` mais pas de fusion des deux — cohérent avec le principe "pipelines salle/artiste séparés" du projet) câblent la remontée dans `logs_admin` en fin de cycle `reconciliation:nocturne`.

### Contrôle de cohérence _a posteriori_ wikidata_id/ville (v2.7.5, #1005)

Investigation du ticket #1004 (scission de 12 salles fusionnées à tort entre villes incompatibles) : 7 des 12 salles avaient un `wikidata_id` pointant vers une entité **totalement étrangère** — pas juste la mauvaise ville du même type de lieu, une identité sans rapport (ex. « Theatre Municipal » de Béthune rattaché au musée des Beaux-Arts de Nancy, « Le Splendid » de Lille rattaché au théâtre parisien homonyme, « Palais des Congres » de Cannes rattaché au Palais des Congrès de Paris). `villeIncompatible` (#1002, ci-dessus) rejette déjà ce type d'incohérence _au moment du matching_, mais seulement quand `salle.ville()` et la commune du candidat sont toutes les deux connues — les 7 cas ci-dessus avaient justement une `ville`/`dept` vide ou fausse au moment de l'enrichissement historique, exactement le risque résiduel déjà documenté et assumé (réduire la couverture d'enrichissement pour les salles légitimement sans ville n'est pas souhaitable).

`CoherenceWikidataSalleService` (nouveau, package `fr.strapontin.worker.sante`) ajoute un contrôle **après coup**, sans changer le comportement du matching : sélectionne toutes les salles ayant déjà un `wikidata_id` **et** une `ville` connus, appelle `WikidataSalleSource.enrichirLot` en mode batch connu (`enrichirLotConnu`, requête `VALUES` ≤ 50 Q-IDs — aucune requête SPARQL supplémentaire par rapport à un enrichissement classique) pour récupérer la commune associée à chaque `wikidata_id`, et journalise dans `logs_admin` (source `coherence-wikidata`, niveau `warn`) toute salle dont la ville stockée ne correspond pas à la commune retournée. Greffé sur `ReconciliationNocturneService.executer()` (nouveau champ `ResultatReconciliation.incoherencesWikidata`) — s'exécute donc chaque nuit à 3h, sur l'intégralité des salles avec `wikidata_id` connu (pas de rotation `jour_batch`, le mode batch étant peu coûteux comparé à la découverte par nom).

**Faux positifs de granularité administrative (v2.7.5, #1009)** : la première nuit de fonctionnement a produit 9 alertes dont seules 2 étaient de vraies incohérences — une comparaison texte-à-texte stricte ville/commune Wikidata génère du bruit quasi systématique sur toute salle parisienne/lyonnaise/marseillaise (`salles.ville = "1er arrondissement de Paris"` vs commune Wikidata `"Saint-Germain-l'Auxerrois"`, un quartier historique du même lieu, pas une ville différente), en zone urbaine dense (quartiers informels sans commune propre : Bercy, La Défense, Chaussée-d'Antin, Notre-Dame) ou sur une commune fusionnée/intercommunalité (Wikidata référence parfois l'ancien nom d'une des communes d'origine, ou l'intercommunalité plutôt que la commune). `villesCoherentes` canonicalise désormais les deux côtés de la comparaison avant de conclure à une incohérence : (1) un regex reconnaît « N(e/er/eme) arrondissement de Paris/Lyon/Marseille » et le fait équivaloir à la ville mère ; (2) une table de correspondance couvre les quartiers informels connus, certains rattachés à plusieurs communes possibles (La Défense → Nanterre/Puteaux/Courbevoie/Paris, la commune réelle variant selon le côté exact du quartier) ; (3) à défaut, un repli par containment (minimum 5 caractères, dans un sens ou dans l'autre) couvre les communes fusionnées et intercommunalités (« Pierre-Bénite » ⊂ « Oullins-Pierre-Bénite », « Orange » ⊂ « communauté de communes du Pays d'Orange en Provence »). Les 2 vrais signaux de la première nuit (Theatre Municipal Nancy/Béthune — récidive de #1004 sur un nom générique ; Le Bikini Toulouse/Ramonville — `salles.ville` imprécise, pas le rapprochement Wikidata) restent détectés : aucun des trois mécanismes ne rapproche deux noms de commune sans rapport textuel.

**Angle mort sur `salles.ville` corrompue (v2.7.6, #1021)** : la comparaison ne portait que sur `salles.ville` contre la commune Wikidata — aveugle par construction quand le même mauvais rapprochement a corrompu `ville` **en même temps que** `wikidata_id` (la mauvaise entité écrase les deux au même moment). Confirmé sur 3 salles vérifiées en direct sur Wikidata (« Espace Saint-Exupéry » → Rubelles au lieu de Franconville-la-Garenne, « La Rotonde » → Saint-Étienne au lieu de Thaon-les-Vosges, « Le Splendid » → Paris au lieu de Lille), trouvées par échantillonnage aléatoire (1/5 salles avec `wikidata_id` connu tirées au hasard). `CoherenceWikidataSalleService` charge désormais aussi `concerts.ville` (dérivée du code postal brut de la source, jamais touchée par l'enrichissement Wikidata — contrairement à `salles.ville`) pour les salles candidates ; quand des concerts réels avec ville connue existent, cette source sert de référence prioritaire, `salles.ville` restant le repli uniquement pour une salle sans concert avec ville connue (ex. tous ses concerts passés déjà purgés par `PurgerConcertsJob`, 7 jours). Ampleur non chiffrée précisément dans ce ticket : une requête de dépistage grossière a remonté 42 candidats, dont seuls 3 vérifiés individuellement contre l'API Wikidata — le tri du reste (mélange de faux positifs de granularité déjà connus #1009 et de vrais cas potentiellement non distingués) reste à faire séparément, ainsi que la correction de données des 3 cas confirmés.

**Revalidation de type contre un garde-fou introduit après coup (v2.8.2, #1082)** : le contrôle ville/commune ci-dessus ne détecte rien quand `salles.ville` reste correcte par ailleurs (renseignée indépendamment à la création) — constaté sur « Maison De La Culture Clermont Ferrand », `wikidata_id` pointant vers un arrêt de tramway (`Q110597455`, exactement l'un des types exclus par `TYPES_EXCLUS` depuis le 11/08) mais `salles.ville = "Clermont-Ferrand"` toujours correcte, donc invisible pour `evaluerCoherence`. `wikidata_id = COALESCE(wikidata_id, :wikidataId)` (`EnrichissementSallesService.mettreAJourSalle`) ne réécrit jamais un `wikidata_id` déjà posé : un garde-fou de type ajouté après coup ne s'appliquait donc qu'aux nouvelles découvertes, jamais rétroactivement aux erreurs déjà en base. `CoherenceWikidataSalleService.revaliderTypes()` (même cycle nocturne, nouveau champ `ResultatReconciliation.typesWikidataInvalides`) interroge en lot le P31 réel de tous les `wikidata_id` déjà stockés (`WikidataSalleSource.typesInvalides`, requête `VALUES` + `FILTER` sur `TYPES_EXCLUS`) et les remet à `null` (jamais `ville`/`nom_affiche`) dès qu'ils correspondent désormais à un type exclu — contrairement au contrôle ville (qui peut avoir des causes légitimes, donc seulement journalisé), un mauvais type structurel est un signal sûr et sans ambiguïté, la correction automatique est donc directe plutôt qu'un simple signalement.

**Quartier Quinze-Vingts et contamination partielle (v2.7.8, #1038/#1039)** : la table de quartiers informels (#1009 ci-dessus) ne couvrait pas « Quinze-Vingts » (12ème arrondissement de Paris) — ajouté. Plus significatif : la comparaison ne concluait à une incohérence que si **aucune** ville de concert ne correspondait (`anyMatch`), masquant silencieusement une contamination partielle (une partie des concerts d'une salle cohérente avec le `wikidata_id`, une autre non — signe qu'un même `salle_id` mélange en réalité deux lieux distincts, cf. les scissions de salles #971/#1004/#1011). `evaluerCoherence` distingue désormais explicitement `INCOHERENTE_PARTIELLE` (au moins une ville cohérente, au moins une non) d'`INCOHERENTE_TOTALE`, avec un message `logs_admin` propre à chaque cas pour orienter l'examen manuel (une scission de salle plutôt qu'une simple correction de `wikidata_id`).

**Suppression du bruit répété pour un état déjà connu (v2.8.0, #1072)** : le service ne conservait aucune trace d'une divergence déjà investiguée et confirmée légitime (agglomération, imprécision du P131 Wikidata lui-même) — chaque nuit repartait de zéro et re-signalait la même divergence textuelle indéfiniment (Radiant-Bellevue, Le Pin Galant, Château de Courtalain, Summum, Arkéa Arena, Zénith de Nantes Métropole — tous re-déclenchés chaque nuit malgré confirmation manuelle depuis fin juillet). Nouvelle colonne `salles.coherence_wikidata_signalee` mémorise la signature (commune Wikidata + type de contamination) de la dernière incohérence déjà journalisée par salle — ne re-loggue que si elle change, réinitialisée quand la salle redevient cohérente.

### Espacement proactif — Wikidata SPARQL (v2.7.5, #1010)

`ClientSparqlWikidata` ne gérait le rate-limit Wikidata que de façon **réactive** (retry avec `Retry-After`/backoff exponentiel après un 429 constaté), contrairement à `OverpassSalleSource` qui espace **proactivement** ses appels depuis #990. Le cycle nocturne du 20-21/07/2026 a été rate-limité deux fois sur un cycle total de 4min51 — environ 4 des 5 minutes passées à attendre plutôt qu'à travailler, réduisant d'autant le nombre de candidats effectivement traités par nuit.

**Correctif** : `attendreRateLimitGlobal` (même implémentation qu'`OverpassSalleSource`, compteur `AtomicLong` du dernier appel) espace désormais chaque `executer()` d'au moins 2000ms — aucune politique de rate-limit publiée par Wikidata pour l'endpoint SPARQL, valeur calibrée empiriquement (un budget de plusieurs minutes par nuit est acceptable pour le cycle nocturne unique, mieux vaut espacer largement que se faire rate-limiter).

### Retry sur erreurs transitoires et circuit-breaker (v2.8.0, #1070)

Investigation du taux de réussite chronique `enrichissement:salles` (0-11% sur 9 jours) : connectivité réseau du LXC vers `overpass-api.de`/`query.wikidata.org` confirmée saine en direct (aucun blocage IP type MusicBrainz/SFR #293). Deux causes concrètes trouvées dans les logs prod, toutes deux liées à l'absence de retry sur des erreurs pourtant transitoires :

- `ClientSparqlWikidata` abandonnait immédiatement sur 502 Bad Gateway (nginx en amont de l'endpoint SPARQL) et sur un content-type de réponse inattendu (`application/octet-stream` au lieu de `application/sparql-results+json`, proxy intermédiaire) — désormais retentés comme le 503 déjà géré (`RETRY_TRANSITOIRE_MAX=3`).
- `OverpassSalleSource` : les logs montrent des rafales de « Connexion refusée » sur 15-20 lots départementaux consécutifs pendant 1-2 minutes (probablement un redémarrage du dispatcher de l'instance publique) — chaque lot épuisait ses propres retries locaux avant de passer au suivant, sans jamais s'arrêter, brûlant tout le reste du cycle sur un service manifestement indisponible. Circuit-breaker ajouté (`SEUIL_ECHECS_CONSECUTIFS=3`) : après 3 échecs consécutifs, le cycle s'interrompt, les candidats restants retentés au prochain cycle (rotation `jour_batch`).

Un vrai rate-limit par quota IP a aussi été confirmé côté Overpass (« Please check /api/status for the quota of your IP address »), déjà couvert par le backoff 429 existant. Reste non actionnable : la variabilité de latence/disponibilité constatée en test isolé (0.25s à 13s sur des requêtes identiques) est cohérente avec la surcharge déjà documentée de ces instances publiques partagées, gratuites, sans SLA.

### Portée du circuit-breaker Overpass corrigée — cycle entier, pas le lot de persistance (v2.8.1, #1075)

Le disjoncteur ci-dessus (`SEUIL_ECHECS_CONSECUTIFS=3`) était une variable locale d'`OverpassSalleSource.enrichirLot` — `EnrichissementSallesService.enrichir()` rappelant `enrichirLot` une fois par lot de persistance de 25 salles (`TAILLE_LOT_PERSISTANCE`), le compteur repartait de zéro à chaque lot au lieu de couvrir tout le cycle nocturne. Incident réel du 21/08 (03:01-03:05, `Connexion refusée` sur `overpass-api.de`) : le disjoncteur a bien coupé le premier lot après 3 échecs, mais un second lot (2 candidats restants) a rouvert de nouvelles tentatives — 10 appels HTTP cumulés au total (compteur d'essais compris), tous en échec, avant que le cycle ne se termine naturellement (plus de candidats). `echecsConsecutifsCycle` devient un champ d'instance (`AtomicInteger`), réarmé par `preleverBilan()` (déjà appelé une seule fois par cycle, en fin de `remonterBilans()`) — un `enrichirLot` appelé alors que le disjoncteur est déjà ouvert pour ce cycle retourne immédiatement sans le moindre appel HTTP.

Conséquence sur l'alerting : avec le disjoncteur correctement scopé, un seul déclenchement (jusqu'à `SEUIL_ECHECS_CONSECUTIFS × NB_ESSAIS_MAX = 6` appels HTTP) suffit à atteindre `BilanFetch.SEUIL_APPELS_MIN_ALERTE_DEFAUT = 3`, transformant systématiquement toute coupure brève en alerte email "panne totale" — alors que le disjoncteur a déjà journalisé un WARN explicite pour le même incident. `SourceAvecBilanFetch.seuilAppelsMinAlerte()` (méthode par défaut, retourne `SEUIL_APPELS_MIN_ALERTE_DEFAUT` sauf surcharge) permet à une source dotée d'un disjoncteur de relever ce seuil au-dessus de ce qu'un seul déclenchement peut produire — `OverpassSalleSource` le fixe à `SEUIL_ECHECS_CONSECUTIFS × NB_ESSAIS_MAX + 1 = 7`. Une dégradation chronique sur plusieurs cycles reste couverte par `alerterSiCycleImproductif` (mécanisme distinct, déjà existant).

## Cadenceur Ticketmaster partagé inter-processus (v2.8.1, #1076)

Le correctif de marge v2.8.0 (`DELAI_MIN_ENTRE_APPELS_MS` 250→300ms, voir Roadmap) n'a eu aucun effet mesurable sur le taux de `Spike arrest violation` (429) — comptage exhaustif sur deux fenêtres comparables avant/après déploiement : ≈0,45/h avant, ≈0,43/h après. Cause : `TicketmasterSource.cadenceur` (module worker) n'espace que les appels internes à ce bean, mais `SalleService.rechercherSallesTM` et `ConfigAdminService.testerApiTm` (module **web**, processus indépendant) appellent l'API TM directement en HTTP brut sans jamais passer par ce cadenceur — recherche interactive de salle à l'ajout et test de clé API admin. Un verrou en mémoire ne peut par construction pas coordonner deux processus séparés.

`fr.strapontin.sources.CadenceurAppels` devient une interface (`sources` reste volontairement sans dépendance JDBC/DB) : `CadenceurAppelsMemoire` (implémentation historique, verrou `synchronized` sur `AtomicLong`) reste le défaut pour les sources mono-processus (Overpass, Wikidata SPARQL — worker uniquement). `CadenceurAppelsPartage` — implémentation dupliquée dans `web` et `worker` (chacun possède déjà son propre `NamedParameterJdbcTemplate`, cohérent avec le schéma dual de migrations du projet) — réserve atomiquement le prochain instant d'appel autorisé sur la nouvelle table `cadences_appels_externes` (une ligne par service externe cadencé, migration web V55 + worker V33) :

```sql
UPDATE cadences_appels_externes
SET prochain_appel_autorise = GREATEST(prochain_appel_autorise, now())
    + (:delaiMs || ' milliseconds')::interval
WHERE cle = :cle
RETURNING prochain_appel_autorise
```

Le verrou de ligne Postgres sérialise nativement les écritures concurrentes sur la même clé — pas besoin d'une transaction `SERIALIZABLE` (réservée aux opérations sensibles admin/sessions du projet, voir CLAUDE.md). `TicketmasterSource` reçoit son cadenceur par injection (`WorkerConfiguration.cadenceurTicketmaster`, bean `CadenceurAppelsPartage` construit avec `TicketmasterSource.DELAI_MIN_ENTRE_APPELS_MS`, désormais `public` pour rester la seule source de vérité de cette valeur) ; `SalleService`/`ConfigAdminService` reçoivent le même bean côté web (`WebConfiguration.cadenceurTicketmaster`).

## Wikidata Search + Nominatim — recherche interactive (v2.6.1)

Mécanisme **distinct** de l'enrichissement nocturne ci-dessus : recherche synchrone déclenchée par l'utilisateur à l'ajout d'un artiste (`ArtisteService.rechercherWikidata`) ou d'une salle (`SalleService.rechercherNominatim`), pas de SPARQL. Objectif : résoudre les IDs stables (`wikidata_id`, `deezer_id`, `osm_id`) **dès l'ajout**, sans attendre le prochain cycle de réconciliation nocturne (#706).

- **Wikidata Search (artiste, #717)** : API REST `wbsearchentities` (`https://www.wikidata.org/w/api.php?action=wbsearchentities`), pas `SERVICE wikibase:mwapi` — l'autocomplete interactif n'a pas besoin des contraintes logiques SPARQL. Résultats filtrés sur mots-clés musicaux/humoristiques dans la description retournée (`chanteur`, `musicien`, `groupe`, `humoriste`, `singer`, `band`…) ; une description absente n'exclut pas le résultat (mieux vaut montrer une suggestion potentiellement pertinente que la cacher). Le P2722 (Deezer ID) n'est **pas** résolu à ce stade (coût disproportionné d'un `wbgetentities` par candidat pour de l'autocomplete) — seulement à la sélection effective, via un second appel `wbgetentities`. Complète la base locale ; Deezer Search reste le dernier repli si Wikidata retourne moins de 3 résultats.
- **Nominatim (salle, #718, filtre corrigé en v2.6.2 #779)** : `https://nominatim.openstreetmap.org/search`, `User-Agent` obligatoire (politique d'usage Nominatim). Un résultat est pertinent si son `type` de premier niveau **ou** son `extratags.amenity` (tag secondaire) ∈ {`music_venue`, `arts_centre`, `theatre`, `nightclub`, `events_venue`, `concert_hall`, `community_centre`} — `class=amenity` seul n'est plus suffisant : trop large (laissait passer des bornes de recharge électrique), et rejetait à tort une salle taguée `leisure`/`tourism` (ex. un stade) dont `extratags.amenity` confirme pourtant une salle de concert (cas réel : Plenitude Arena, Nanterre). `community_centre` couvre les salles des fêtes/polyvalentes (petites communes). Extrait `osm_id` (`"type/id"`), `extratags.wikidata`, ville (`address.city`/`town`/`village`/`municipality`). Fallback Ticketmaster si Nominatim retourne moins de 2 résultats. Recherche soumise par bouton (pas de saisie en direct) — la cadence manuelle respecte naturellement le rate-limit Nominatim (1 req/s) sans debounce applicatif.
- **Fusion des suggestions (#718, algorithme unifié en v2.6.4 #835)** : si Nominatim et Ticketmaster retournent la même salle, `SalleService.fusionnerOuAjouter` combine `osmId` et `tmVenueId` dans une seule suggestion (comparaison via `core.CorrespondanceSalle.estDoublonSalle` — même algorithme que la résolution d'UUID à l'ajout, `SalleService.resoudreSalleUuid`) plutôt que de créer un doublon. Utilisait auparavant sa propre implémentation Levenshtein locale (`estMemeSalle`) — deux noms passant le seuil Jaccard de `estDoublonSalle` mais pas celui de `estMemeSalle` pouvaient s'afficher comme deux suggestions distinctes alors qu'un clic sur l'une ou l'autre résolvait vers le même UUID.
- **Persistance immédiate** : à la sélection d'une suggestion Wikidata/OSM, `enregistrerArtisteSource`/`enregistrerSalleSource` (`artiste_sources`/`salle_sources`) et `mettreAJourIdsWikidata`/`mettreAJourWikidataId` (`COALESCE` — ne touche jamais une valeur déjà résolue par le job nocturne) sont appelés dans la même transaction que l'ajout. Un conflit sur l'index unique `idx_artistes_wikidata_id`/`idx_salles_wikidata_id` (Q-ID déjà porté par une autre entité) est rattrapé (`DuplicateKeyException`) et loggé plutôt que de faire échouer l'ajout — même pattern que `EnrichissementArtistesService`/`EnrichissementSallesService` (jalon 2.6.0).
- **Filtre tribute/hommage (#768)** : `core.FiltreArtiste.estTribute` (regex `tribute to`, `hommage à`, `cover of`) rejette les attractions distinctes de l'artiste original (ex. « Tribute to Nina Simone », souvent bien classées côté Deezer par nombre de fans) — appliqué à `ArtisteService.ajouter` (ajout manuel) et à l'import de préférences (`PreferencesService`). Ces attractions ne peuvent de toute façon jamais être rapprochées d'une entité Wikidata musicien/groupe/humoriste et polluaient le référentiel admin sans jamais accumuler de concerts légitimes.

**Classes Java** : `fr.strapontin.web.artiste.ArtisteService`, `fr.strapontin.web.salle.SalleService`, `fr.strapontin.core.FiltreArtiste`.

**Résolution de salle GPS-first côté worker (v2.9.0)** : `sources.ClientNominatim` (nouveau, public — contrairement au client SPARQL Wikidata interne à `sources`) cadence les appels Nominatim à 1 req/s en interne (`CadenceurAppelsMemoire`, la politique 1 req/s n'était jusqu'ici appliquée que par la cadence manuelle de l'UI interactive, jamais programmatiquement). `ResolveurSalleParConcert` géocode le nom entrant en tout dernier recours (aucune correspondance par nom ni clé forte trouvée) et cherche une salle déjà connue à proximité GPS avant de créer une salle réellement nouvelle. Coordination web/worker non implémentée (deux processus indépendants, chacun cadencé séparément à 1 req/s) — limite acceptée, ce chemin worker reste rare (dernier recours uniquement).

## SeeTickets / Infoconcert

Exploré en juin 2026 suite au constat que L'Empreinte (Savigny-le-Temple, 77) n'est pas couverte par TM Discovery v2 — ses billets passent par SeeTickets/Digitick.

### Contexte

- **SeeTickets** (ex-Digitick) : billetterie principale pour les salles françaises de taille moyenne. Références : L'Olympia, Vieilles Charrues, Solidays, Accor Arena, ~10 000 organisateurs.
- **Infoconcert** (`infoconcert.com`) : agrégateur de concerts appartenant au groupe Digitick/SeeTickets, hébergé sur `statics-infoconcert.digitick.com`.
- **ticketmaster.fr** : affiche les salles SeeTickets comme agrégateur partenaire grand public, mais ces événements ne remontent **pas** dans l'API TM Discovery v2.

### Ce qui a été testé

| Piste                                                                             | Résultat                                                                                        |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| API TM Discovery v2 venues/events pour L'Empreinte                                | Retourne `venueId=rZFSnyZdFvA` et 11 concerts — salle indexée via **Trium** (système TM France) |
| Page ticketmaster.fr (`/fr/salle/empreinte-savigny-le-temple/idsite/2572`)        | Affiche les concerts, bouton "Informations" uniquement — pas d'achat (Trium = vitrine)          |
| `ep.cd_entity_platform=trium` (analytics TM.fr)                                   | Confirme que L'Empreinte est dans Trium, pas dans la billetterie TM globale                     |
| Page artiste Krashkarma TM (`/fr/manifestation/krashkarma-billet/idmanif/651795`) | Affiché mais sans `attractionId` dans Discovery — `FetchArtisteJob` ne peut pas le détecter     |
| Programme affilié SeeTickets (`seetickets.com/fr/content/affiliation/`)           | Redirige vers Kwanko — programme marketing (commission sur ventes), pas accès données           |
| Endpoints iCal/RSS SeeTickets (6 patterns testés)                                 | HTTP 403 — anti-bot CDN bloque tout curl                                                        |
| Page artiste SeeTickets.com (`/fr/tg/tour/muse/27554`)                            | Bloquée depuis Mac ET depuis LXC prod — "Unusual Traffic Detected", IP blacklistée              |
| Page artiste `web.digitick.com` (slug artiste, param `artiste=`)                  | 404 / "URL ERROR" — **Digitick n'a pas de pages artiste**, strictement par salle                |
| Page salle Digitick (`web.digitick.com/index-css5-lempreinte-pg1.html`)           | **HTTP 200 depuis LXC prod** — 13 concerts extraits, URLs d'achat directes                      |
| Infoconcert (`/salle/lempreinte-a-savigny-le-temple-6027/concerts`)               | HTTP 200 depuis LXC prod — données SSR, API interne non identifiée                              |

### Trium — système TM France

**Trium** est la plateforme de billetterie propre à TM France. Les salles partenaires françaises (dont celles Digitick) y font remonter leurs événements :

- TM Discovery v2 indexe ces événements (venueId accessible, concerts récupérables)
- TM.fr les affiche avec bouton "Informations" uniquement — la transaction reste chez Digitick
- L'URL Discovery pointe vers TM.fr (vitrine), pas vers Digitick (achat réel)

**Conséquence** : pour les salles Trium/Digitick, TM Discovery fournit les données mais pas l'URL d'achat. L'URL d'achat réelle vient de `web.digitick.com/.evenementReserver`.

### Fetch par lieu et par villes (v3.0.1, #1261, #1262)

Seuls `venue_names` et `city_names` filtrent géographiquement. `EventimLieuxFetcher` :

- **par lieu** (`fetch:salles:all`, salle suivie avec lieu Eventim) : `venue_names=<libellé exact>`, 24 mois, toutes catégories, sans `in_stock` (un concert complet reste un concert) ;
- **par villes** (`fetch:region`) : `city_names` par paquets de 10 villes (au-delà, l'API répond `400 Invalid search parameter` : mesuré le 28/09/2026, 10 villes acceptées, 11 refusées), 6 mois, catégories musicales ; villes fournies par `FournisseurVillesEventim` (villes déjà relevées sur les produits Eventim du département, `salle_sources.ville_source`), un concert d'une ville homonyme d'un autre département est écarté ; pour Paris, une requête `postal_code` par arrondissement (75001-75020, 75116) en plus : Eventim classe une partie des lieux parisiens sous des villes « Paris 01 », « Paris 07 »… sans slug, que `city_names` n'atteint pas (`city_names=Paris 07` → 0 résultat ; ≈90 concerts sur 6 mois en catégories musicales le 28/09/2026). `postal_code` n'accepte qu'un code exact et une seule valeur (préfixe `75`, `75*` ou plusieurs valeurs → 0) et exige `top` : 50 produits par requête, reprise par fenêtre de dates tant que la réponse revient pleine ;
- pagination jusqu'à `totalPages` ; si `totalPages` atteint le plafond de 103, reprise par fenêtre de dates à partir du dernier jour reçu (doublons dédoublonnés en aval) ; la dernière date réellement couverte est remontée pour ne compter aucune absence au-delà.

Le libellé du lieu se saisit par salle dans l'onglet admin Sources (bouton Tester : nombre de concerts annoncés par Eventim). L'identifiant `salle_sources` est `internal:` + nom normalisé du libellé, identique à celui qu'attribue l'ingestion d'un concert du lieu : un concert déjà observé s'y rattache sans doublon. `EnregistreurLieuxEventim` persiste libellé, ville et coordonnées relevés sur chaque produit ; `SuiviSanteSourcesService.suivreVolumeSalle` signale (`chute_resultats_salle`) une chute brutale du volume d'un lieu (≥ 5 concerts auparavant, moins de 30 % restants) — la panne de L'Empreinte (#1261) est restée invisible 3 mois faute d'un tel suivi.

### Digitick — scraping direct par salle (v2.4.0, #610, retiré en v3.0.1)

#### Retrait (v3.0.1, #1263)

Retiré le 28/09/2026. État prod au 26/09/2026 : un unique mapping `salle_sources` Digitick (slug `lempreinte`, L'Empreinte, Savigny-le-Temple, suivie par 1 utilisateur), 11 observations, toutes pour cette salle ; le listing Digitick ne contenait plus qu'un pack adhésion (filtré) et un concert annulé (`total=1` à chaque cycle depuis au moins le 01/09/2026). La salle a quitté Digitick pour sa billetterie ; ses concerts sont de nouveau couverts par Eventim via son lieu (`LEMPREINTE SAVIGNY LE TEMPLE CEDEX`). Aucune autre salle n'a jamais été configurée avec un slug Digitick.

Traitement des données (migrations web V71 / worker V54) : mappings `salle_sources`/`artiste_sources` Digitick supprimés, observations Digitick redondantes (événement déjà observé par une autre source) supprimées, observations Digitick seules conservées (l'événement reste affiché jusqu'à sa date, derrière toute observation TM/Eventim). La valeur `digitick` de l'enum `source_concert` reste : PostgreSQL ne sait pas retirer une valeur d'enum. Capacité perdue : une salle vendue uniquement sur Digitick ne peut plus être couverte (Digitick n'expose aucune API de recherche).

La suite de cette section décrit l'implémentation historique.


**Implémenté** — `fr.strapontin.sources.DigitickSource`. Accessible sans authentification depuis le LXC.

**Client HTTP** : `SimpleClientHttpRequestFactory` (HTTP/1.1 forcé via `HttpURLConnection`). Le client JDK par défaut (`JdkClientHttpRequestFactory`, HTTP/2) provoque un EOF immédiat sur le CDN Digitick depuis le LXC — curl confirme que HTTP/1.1 et HTTP/2 passent, mais le client HTTP/2 de la JVM est incompatible.

#### Endpoint

`https://web.digitick.com/ext/billetterie5/index.php?site={slug}&action=ajax&op=1`

Encodage : **ISO-8859-1** (déclaré dans le Content-Type HTTP). Jsoup décode automatiquement les entités HTML (`L&#039;Empreinte` → `L'Empreinte`).

#### Slug et paradigme admin-curé (v2.4.0, #697)

Les salles Digitick sont **gérées exclusivement par l'admin** — elles ne sont pas découvertes par les utilisateurs. L'admin crée, modifie et supprime les salles Digitick depuis l'onglet Sources (`/admin`, vue "Avec Digitick").

Slug : nom normalisé (minuscules, sans apostrophes, sans espaces) — ex. `lempreinte`, `lacigale`. Stocké dans `salle_sources` avec `source = 'digitick'`. Identifiant salle : `"digitick:{slug}"`.

Le formulaire de création accepte une URL Digitick complète — `extraireSlugDepuisUrl()` extrait le slug automatiquement (format `index-css5-{slug}-pg1.html` ou paramètre `?site={slug}`).

**Test avant création** : bouton "Tester" dans le formulaire d'ajout — `POST /api/admin/salles/00000000-.../tester-digitick` fait un GET réel et retourne `{ accessible, nbConcerts }`. Affiche "✓ N concerts" ou "✓ aucun concert" ou "404 ✗".

**Compatibilité TM/Eventim** : si une salle Digitick est ensuite indexée par TM ou Eventim, `upsertSalle` ON CONFLICT sur `salle_cle` retrouve le même UUID et `enregistrerSalleSource` ajoute la nouvelle source — transparent.

**Recherche utilisateur** : les salles Digitick configurées apparaissent dans les résultats de `/salles` même sans concerts en base (UNION avec `salle_sources WHERE source='digitick'`). Badge "Digitick" affiché dans les résultats et dans "Mes salles".

CRUD admin :

- `POST /api/admin/digitick-salles` — créer (nom + slug requis, ville + département optionnels)
- `PATCH /api/admin/digitick-salles/{uuid}` — modifier nom/ville/département
- `DELETE /api/admin/digitick-salles/{uuid}` — supprimer (409 si suivie par un utilisateur ou a des concerts)

#### Filtres appliqués

| Condition                                                 | Raison                                       |
| --------------------------------------------------------- | -------------------------------------------- |
| `genre = 'Concert'` (sélecteur `div[itemprop=eventType]`) | Exclut "Carte Adhésion" (genre='Carte')      |
| `evenementSalleCodePostal` présent                        | Exclut les packs multi-dates sans salle fixe |

#### Structure DOM

| Champ                     | Sélecteur CSS                                            |
| ------------------------- | -------------------------------------------------------- |
| Artiste (ALL CAPS)        | `a.evenementNom` → `normaliserCasse()`                   |
| Date/heure                | `time[datetime]` — attribut ISO 8601                     |
| Heure null si `T00:00:00` | —                                                        |
| Salle                     | `span.evenementSalleNom`                                 |
| Ville                     | `span.evenementSalleVille` (2ème occurrence, sans tiret) |
| Code postal               | `span.evenementSalleCodePostal`                          |
| URL achat                 | `a.evenementReserver`                                    |
| Genre                     | `div[itemprop=eventType]`                                |

#### Normalisation `normaliserCasse`

Digitick retourne les noms en TOUT MAJUSCULE. `DigitickSource.normaliserCasse()` applique un title-case français : minuscules globales + capitalisation après tout caractère non-lettre (espace, tiret, apostrophe, `+`, `:`).

Exemples : `"RONNIE ROMERO + GUS G"` → `"Ronnie Romero + Gus G"`, `"BLACK STAR-RIDERS"` → `"Black Star-Riders"`.

### SeeTickets.com vs web.digitick.com

| Plateforme         | Pages artiste                  | Pages salle                         | Accessibilité LXC          |
| ------------------ | ------------------------------ | ----------------------------------- | -------------------------- |
| `seetickets.com`   | Oui (`/fr/tg/tour/artiste/ID`) | —                                   | ❌ Bloqué (IP blacklistée) |
| `web.digitick.com` | ❌ Inexistantes                | Oui (`/index-css5-[slug]-pg1.html`) | ✅ Accessible              |

### Bugs découverts

- **#609** (jalon 2.2.5) : recherche salle avec apostrophe — `WHERE salle ILIKE '%l''empreinte%'` ne matche pas `LEMPREINTE SAVIGNY LE TEMPLE CEDEX`. Fix : `salle_cle LIKE '%lempreinte%'` avec terme normalisé.

## AgendaCulturel.fr

Agrégateur culturel régional couvrant les 95 départements métropolitains.

- Site : `[dept].agendaculturel.fr` (ex. `77.agendaculturel.fr`)
- Données : concerts Digitick/SeeTickets + autres sources locales
- **Aucune clé, aucune auth**

### Flux RSS disponibles

| URL                                                     | Périmètre          |
| ------------------------------------------------------- | ------------------ |
| `https://[dept].agendaculturel.fr/rss/concert/[ville]/` | Concerts par ville |
| `https://[dept].agendaculturel.fr/[slug-salle]/rss`     | Concerts par salle |

Testé et validé pour L'Empreinte (Savigny-le-Temple, 77) — liste 10+ concerts à venir.

### Structure d'un item RSS

```xml
<item>
  <title>Anvil Killer</title>
  <description><![CDATA[... Ce concert se déroule le vendredi 9 octobre 2026 à 20h00 à l'Empreinte à Savigny-le-Temple.]]></description>
  <pubDate>Wed, 20 May 2026 00:52:53 +0200</pubDate>  <!-- date de publication, PAS date du concert -->
  <link>https://77.agendaculturel.fr/concert/savigny-le-temple/anvil-killer.html</link>
  <enclosure type="image/jpeg" url="..."/>
</item>
```

**Limitation** : la date du concert n'est pas dans un champ XML structuré — elle est dans la description texte ("le vendredi 9 octobre 2026 à 20h00"). `pubDate` est la date d'ajout de l'annonce. Le parsing par regex `le (lundi|mardi|...) (\d{1,2} \w+ \d{4}) à (\d{2}h\d{2})` est faisable mais fragile.

**Cloudflare** : les pages HTML individuelles (`/concert/[ville]/[slug].html`) sont protégées par Cloudflare (challenge JS). Les flux RSS passent sans protection.

### Statut

À évaluer comme source complémentaire pour les salles non couvertes par TM/Eventim. Ticket **#610** (Digitick direct) reste prioritaire car données plus fiables.

## Sowprog

Plateforme de gestion et diffusion d'agenda culturel — ~10 000 salles et festivals partenaires en France.

- Site : `sowprog.com`
- API REST documentée : `https://agenda.sowprog.com/docs/v1_2/`
- Format : JSON ou XML (header `Accept: application/json`)
- **Authentification OAuth2 requise** — pas d'accès public sans credentials
- Endpoints : `ArtistsResource`, `LocationsResource`, `ScheduledEventsResource` (avec `modifiedSince`)
- Contact pour accès : `contact@sowprog.com`

### Statut

API propre et bien documentée, mais l'accès nécessite un partenariat ou une inscription. À contacter si une intégration large des salles françaises est souhaitée.

## Dédoublonnage inter-sources (`java/core`)

Les concerts issus de sources différentes sont fusionnés en trois passes successives, toutes en mémoire, avant tout passage par `PersisterConcerts` (module `worker`).

### Passe 1 — exacte

Clé : `(artiste_normalisé, date, heure, ville_normalisée)`. L'heure fait partie de la clé (#793) : sans elle, deux concerts réellement distincts (matinée + soirée, même artiste/date/ville) fusionnaient à tort dès cette première passe. Une ville absente se replie sur `salle_normalisée` plutôt qu'une chaîne vide partagée par tous les concerts sans ville — sinon deux concerts du même artiste le même jour, dans deux villes réellement différentes mais toutes deux non renseignées, fusionnaient également à tort.

### Passe 2 — fuzzy

Clé : `(date, ville_normalisée)` avec similarité artiste ≥ 0.85 (`Normalisation.similarite`). Un garde-fou d'heure (#793) empêche de refusionner deux concerts que la passe 1 vient de distinguer : deux heures renseignées et différentes bloquent la fusion, une heure absente d'un côté (ou des deux) ne l'empêche pas.

### Fallback salle

Clé : `(date, salle_normalisée)`, pour les cas où les sources donnent des villes différentes pour la même salle. Même garde-fou d'heure que la passe 2.

### Sélection du meilleur représentant

Quand plusieurs doublons sont fusionnés, le concert retenu est celui avec le meilleur score de complétude (heure, ville, dept, url renseignés). L'artiste et la salle sont choisis **indépendamment** parmi tous les candidats du groupe : la valeur avec le plus de diacritiques est préférée dans les deux cas.

**Classe Java** : `fr.strapontin.core.Dedoublonner` (racine du package `core`, pas de sous-package `dedup`)

```mermaid
flowchart LR
    TM[Ticketmaster] --> CB[ConcertBrut]
    EV[Eventim] --> CB
    DG[Digitick] --> CB
    CB --> PE["Passe exacte\n(artiste_norm, date, heure, ville_norm)"]
    PE --> PF["Passe fuzzy\n(date, ville_norm)\nartiste ≥ 0.85 + heures compatibles"]
    PF --> FB["Fallback\n(date, salle_norm)\nmême garde-fou heure"]
    FB --> MR["Sélection\nmeilleur représentant"]
    MR --> PC[PersisterConcerts\nupsert en base]
    PC --> RMJ[RecalculerMatchesJob]
```

## Persistance en base (`java/worker`)

### Upsert — préférences en cas de conflit

Clé de conflit (contrainte `uq_concerts_artiste_date_heure_salle`) : `(artiste_norm, date, heure, salle_uuid)` — `salle_uuid`, pas `salle_norm` : à ce stade, la salle a déjà été résolue en UUID stable (voir Réconciliation inter-fetch ci-dessous), contrairement aux passes textuelles de `Dedoublonner` (module `core`) qui s'exécutent avant cette résolution. En cas de doublon :

- **`artiste`** : version avec diacritiques préférée
- **`salle`** : casse mixte préférée sur tout-majuscule

### Tolérance d'heure et report Ticketmaster (v2.8.5, #1111/#1115)

`core.Dedoublonner.heuresCompatibles` tolère un écart de 3 minutes entre deux heures avant de les considérer comme deux concerts distincts (passe fuzzy intra-fetch) — constaté en prod : deux fiches TM du même évènement réel (types `package`/`prestation`, ex. Baby Keem à L'Olympia) décalées d'exactement 1 minute échappaient à la fusion. La tolérance reste très en dessous de tout écart matinée/soirée réel (toujours de l'ordre de l'heure).

Cette tolérance intra-fetch ne couvre pas un report entre deux cycles de fetch distincts (même idmanif Ticketmaster, heure changée dans l'intervalle) — la clé de conflit d'upsert incluant l'heure, un report crée alors une nouvelle ligne à côté de l'ancienne au lieu de la mettre à jour (constaté : Pussycat Dolls à l'Accor Arena, ancienne ligne `onsale`/20h jamais retouchée depuis juillet coexistant avec la nouvelle `rescheduled`/19h). Un premier correctif (suppression de doublon URL+date pour toute paire Ticketmaster, heure ignorée) s'est révélé dangereux en vérifiant les données prod réelles avant merge : de nombreuses productions à représentations multiples (théâtre, cirque, ballet — ex. _Les Misérables_, _Amadeus_, _Disney sur glace_, _Cirque du Soleil OVO_, 56 URLs distinctes concernées) partagent un seul idmanif Ticketmaster pour plusieurs séances le même jour — ce repli aurait supprimé à tort l'une des deux séances distinctes dès qu'une seule recevait une mise à jour plus récente (ex. annulation). Remplacé par `PersisteurConcertsDb.alignerHeureReportTM`, appelé avant l'upsert : aligne l'heure d'une ligne déjà en base sur celle d'un report entrant (nouveau statut `rescheduled`/`cancelled`/`postponed`) uniquement si une seule heure distincte existe déjà pour le couple `(url, date)` — l'ambiguïté (plusieurs séances) laisse la ligne entrante s'insérer normalement, sans risquer d'altérer la mauvaise représentation.

`MapeurProduitEventim.extraireNomArtiste` normalise aussi désormais les espaces insécables/fines (U+00A0, U+202F) qu'Eventim place parfois autour du séparateur `" - "` du titre (ex. `"Baby Keem - The Ca$ino Tour"`) — sans cette normalisation le séparateur littéral ne matchait jamais et le titre entier (suffixe de tournée inclus) était retenu comme nom d'artiste, contribuant lui aussi à la duplication Baby Keem ci-dessus.

### Réconciliation inter-fetch (salle et artiste)

La passe fuzzy de `Dedoublonner` (artiste ≥ 0.85) ne s'applique qu'aux concerts d'un même fetch. Entre deux fetches (ex. TM republie un événement avec un nom légèrement différent), `PersisterConcerts` réconcilie les valeurs `salleNorm` puis `artisteNorm` du lot entrant avec celles déjà en base, avant l'upsert :

| Réconciliation | Regroupement                                       | Algorithme de similarité | Seuil  | Containment — longueur min. | Containment — ratio court/long |
| -------------- | -------------------------------------------------- | ------------------------ | ------ | --------------------------- | ------------------------------ |
| Salle          | `(artisteNorm, date, heure, dept)` (v2.7.8, #1033) | Levenshtein normalisé    | ≥ 0.75 | 4 caractères                | ≥ 0.50                         |
| Artiste        | `(date, salleNorm)` — déjà canonique               | **Jaro** (ticket #668)   | ≥ 0.95 | 4 caractères                | ≥ 0.65                         |

**Clé de regroupement salle élargie (v2.7.8, #1033)** : `(artisteNorm, date)` seul confondait deux concerts du même artiste le même jour dans des lieux différents (ex. deux dates d'une tournée express, ou un festival avec plusieurs scènes le même jour) — l'un pouvait hériter à tort de la salle de l'autre. `heure` (précision minute, `to_char(heure, 'HH24:MI')` côté SQL et `LocalTime` formaté à l'identique côté Java — un format asymétrique aurait silencieusement cassé tout le matching, `LocalTime.toString()` omettant les secondes) et `dept` complètent la clé.

Deux critères alternatifs : similarité suffisante OU containment (un des deux noms contenu dans l'autre, avec les deux seuils satisfaits). Le ratio court/long évite de fusionner à tort des noms très asymétriques (ex. « Lomepal » contenu dans « Lomepal Sch » : ratio 0.636 < 0.65, rejeté).

**3ème critère salle — Jaccard tokens (ticket #669)** : en complément du Levenshtein et du containment, `estDoublonSalle` détecte les réordonnancements de mots inter-sources via un coefficient de Jaccard sur les tokens (insensible à l'ordre). Seuil strict > 0.5. Les tokens < 3 caractères sont filtrés (articles « le », « de », « la »…) pour éviter les faux positifs. Exemple : « zenith europe strasbourg » ↔ « zenith de strasbourg europe » → Jaccard = 1.0. Exemple contre-exemple : « zenith » ↔ « zenith bordeaux » → Jaccard = 0.5 exact → rejeté (seuil strict).

**4ème critère salle — token pivot (ticket #702)** : couvre les variantes Eventim où une salle est renommée avec ou sans préfixe/suffixe de ville (ex. « Grand Kursaal » → « Kursaal Besancon », « Auditorium Megacite » → « Megacite Amiens »). Conditions cumulatives : (1) les deux noms ont chacun ≥ 2 tokens significatifs, (2) ils partagent au moins un token de longueur ≥ 7 caractères, (3) le Jaccard est > 0.3. Le filtre `dept` dans `chercherSalleParTokens` évite les faux positifs entre salles homonymes de villes distinctes (ex. deux « Olympia » dans des départements différents) — **mais ce filtre s'est révélé lui-même inopérant en pratique jusqu'à v2.7.2 (#973), voir plus bas**. Cas non couverts : reformulations trop divergentes (« Casino d'Arras - La Grand'Scène » ↔ « Casino Arras », « Palais d'Auron » ↔ « Palais Dauron Bourges »).

**Mots-types génériques exclus du rôle de pivot (ticket #974, v2.7.2 — étendu en v2.7.8, #1032/#1046 — puis v2.8.4, #1093/#1098)** : le critère pivot ci-dessus traitait tout token ≥ 7 caractères comme distinctif, alors que plusieurs mots-types de salle génériques en français dépassent ce seuil par coïncidence lexicale sans rien prouver sur l'identité de la salle — a fait fusionner à tort « Theatre Rive Gauche Paris 14 »/« Theatre le Bout Paris 09 » (pivot « theatre ») et « Carre D'Argent - Pont Chateau »/« Chateau de Sollies Pont » (pivot « chateau »), deux cas confirmés sur données prod (#971). Liste d'exclusion (`MOTS_GENERIQUES_SALLE`) pour le rôle de pivot **et**, depuis v2.7.8, pour le critère Jaccard global (les deux calculés sur les « tokens spécifiques » = tokens significatifs moins cette liste) : `theatre`, `chateau`, `casino`, `palais`, `centre`, `congres`, `espace`, `salle`, `forum`, `complexe`, `colisee`, `expositions`, `culturel`, `metropole`, `municipal`, `antique`, `parc`, `barriere`, `eglise`, `saint`. `arena` est volontairement **absent** de cette liste — vérifié via un test de non-régression (« Arena du Pays d'Aix ») que ce token contribue une information réellement distinctive, contrairement aux mots-types purement génériques. **Limites connues, non corrigées** : un nom de ville partagé (ex. « montpellier ») peut aussi servir de pivot entre deux salles distinctes de la même ville (« Le Rockstore »/« Le Corum », #971) — nécessiterait une liste de communes françaises, jugé hors scope ; le Jaccard global (3ème critère, seuil strict > 0.5) peut aussi être gonflé par un token court comme « des » (« Centre des Congres Angers »/« Centre des Congres Jonzac ») — protégé en pratique par le filtre dept (#973) plutôt que par l'algorithme lui-même.

**`eglise`/`saint` ajoutés aux mots-types génériques (v2.8.4, #1093/#1098)** : même mécanisme que ci-dessus, découvert sur deux paires d'édifices religieux parisiens distincts. « Eglise Saint-Paul-Saint-Louis »/« Eglise Saint-Louis-en-l'Île » (~400m d'écart) et « Eglise Saint-Éphrem »/« Eglise Saint-Eustache » (`Q1338207`, entité totalement différente, 1er vs 5e arrondissement) partagent chacun `eglise`+`saint`+`paris` — 3 des ~4-5 tokens significatifs de chaque nom — poussant le Jaccard spécifique (3ème critère) à 0.6, bien au-delà du seuil strict 0.5, alors que les deux paires n'ont aucun rapport réel. Confirmé par calcul direct des tokens sur les deux cas avant correctif. Contrairement au cas « La Nouvelle Vague »/#1081 ci-dessous (pivot seul en cause), c'est ici le critère Jaccard global qui déclenchait, invisible à `geo_incoherence_salles`/`coherence_wikidata_dept_ville` (même dept/ville des deux côtés dans les deux cas).

**Pivot désactivable en découverte Wikidata quand aucune localisation n'est disponible (v2.8.2, #1081 — étendu au containment de caractères en v2.8.4, #1096)** : un adjectif français très courant (« nouvelle », 8 caractères ≥ seuil pivot) peut satisfaire le critère pivot sans avoir de pouvoir discriminant réel — constaté en production : « La Nouvelle Vague » (Saint-Malo) rapprochée de « La Nouvelle République » (`Q3211144`, un journal, découvert via le 3ᵉ repli sur nom tronqué). Le candidat n'avait ni commune ni code postal Wikidata (aucune donnée pour `villeIncompatible`/`deptIncompatible`), seul le pivot le validait. `CorrespondanceSalle.estDoublonSalle(String, String, boolean pivotAutorise)` : nouvelle surcharge à 3 arguments désactivant le critère pivot (le plus faible des cinq) dans l'union — `WikidataSalleSource` l'appelle avec `pivotAutorise = false` dès que le candidat n'a ni `communeLabel` ni `codePostal`. **v2.8.4 (#1096)** : le gate s'est révélé insuffisant — « La Prade » (Pradines, vraie salle) est un préfixe strict de « La Pradella » (`Q18201663`, une localité catalane sans rapport, sans aucun P131), ce qui déclenche le **premier** critère (Levenshtein/containment de caractères, ratio 8/11 ≈ 0.73) avant même que le pivot n'entre en jeu. `pivotAutorise=false` désactive désormais aussi le sous-critère containment de ce premier critère (le Levenshtein pur reste, lui, toujours actif — signal suffisamment fort en lui-même). Les trois autres critères (Jaccard spécifique, égalité sans espaces, containment partiel de tokens) restent inchangés dans tous les cas ; la surcharge à 2 arguments (`ReconciliateurSalles`, `SalleService`) garde pivot et containment toujours autorisés, ces contextes disposant toujours d'une vraie ville/dept de concert pour un contrôle croisé.

**6ème critère salle — containment partiel de tokens spécifiques (v2.7.8, #1045)** : les critères précédents laissaient passer des paires comme « Zenith »/« Zenith Bordeaux » (Jaccard < 0.5, aucun token pivot ≥ 7 caractères commun côté « Zenith » seul). Nouveau critère : si tous les tokens spécifiques du nom le plus court se retrouvent (containment de caractères, ≥ 4 caractères par token) dans les tokens du nom le plus long, la correspondance est acceptée — à condition que les deux noms comptent chacun au moins 2 tokens spécifiques, sans quoi un nom réduit à un seul mot distinctif matcherait n'importe quel candidat le contenant par hasard (constaté en test sur « Galaxie »/« Zenith » avant l'ajout de ce garde-fou double). Vérifié par un programme Java autonome compilé contre le jar `core` publié plutôt que par calcul manuel des scores — a révélé une régression sur « Arena du Pays d'Aix » (pivot devenu invisible après l'exclusion initiale d'« arena », voir ci-dessus) avant la mise en production du correctif.

⚠️ **Garde-fou double pas réellement implémenté avant v2.7.9 (#1054)** : le garde-fou "≥ 2 tokens spécifiques de chaque côté" ci-dessus était documenté depuis v2.7.8 mais le code comparait en réalité le nombre de tokens **bruts** (avant retrait des mots-types génériques), pas spécifiques. Un nom réduit à un seul token spécifique après retrait d'un mot générique (« Casino de Paris » → `{paris}` une fois « casino » retiré, mais 2 tokens bruts) satisfaisait donc encore le garde-fou brut — ce token unique, un simple nom de ville/arrondissement, suffisait alors à matcher trivialement n'importe quel autre lieu le partageant comme token, sans aucun rapport réel. Confirmé actif _après_ le déploiement de v2.7.8 (Casino de Paris : 4→7 identités fusionnées en 3 jours — église, cathédrale, club de jazz, autre théâtre parisien). Corrigé en comparant désormais le nombre de tokens spécifiques (`specA.size()`/`specB.size()`), pas bruts.

**5ème critère salle — égalité sans espaces (ticket #902)** : `Normalisation.normaliserTexte` remplace l'apostrophe et le tiret par une espace (« L'Olympia » → « l olympia »). Une source qui omet totalement l'apostrophe plutôt que de la remplacer par un séparateur (ex. Eventim scrapant « LOlympia ») produit un nom normalisé sans espace du tout (« lolympia ») : les deux formes ne partagent alors aucun token significatif et les critères 2/3/4 échouent tous. `estDoublonSalle` compare désormais aussi les deux chaînes une fois leurs espaces retirés — « l olympia » et « lolympia » deviennent identiques. Récidive du même phénomène que `V27__fusionner_doublons_salles_eventim_tm.sql` (#659, fusion manuelle ponctuelle de 7 paires) : ce correctif agit en amont dans l'algorithme plutôt qu'en rattrapage SQL a posteriori.

**`chercherSalleParTokens` multi-tokens (ticket #702)** : avant de créer une nouvelle salle Eventim, la recherche SQL teste tous les tokens significatifs du nom (pas seulement le premier), avec un filtre optionnel par département. Cela couvre les cas où le premier token ne figure pas dans le nom de la salle existante (ex. « Auditorium Megacite » → premier token « auditorium » absent de « Megacite Amiens »). Le département de la salle est désormais stocké lors de la création dans `salles.dept`, pour que le filtre soit actif dès les prochains fetches.

**Préfiltre SQL élargi (ticket #902)** : le 5ème critère ci-dessus ne suffit pas seul — encore faut-il que la salle candidate soit récupérée par la requête SQL avant d'être comparée. `chercherSalleParTokens` ajoute donc une clause `OR replace(nom_norm, ' ', '') = :nomNormSquash` au filtre par tokens, pour retrouver une salle dont le `nom_norm` stocké diffère uniquement par la présence d'espaces issus d'une apostrophe/tiret substitué(e).

**Filtre dept réellement inopérant, corrigé (ticket #973, v2.7.2)** : `salles.dept` n'était écrit qu'à la création (#702 ci-dessus) et n'était **jamais mis à jour ensuite** (corrigé depuis, voir #992 plus bas), contrairement à `concerts.dept` fiablement renseigné à chaque ingestion. La clause `(:dept IS NULL OR dept IS NULL OR dept = :dept)` s'annulait donc dès que la salle candidate avait `salles.dept IS NULL` — le cas de 5 des 6 fusions erronées confirmées sur données prod (#971, ex. Casino Barrière Toulouse/Lille, Le Rockstore/Corum Montpellier). Le filtre existait depuis #702 mais n'avait jamais réellement protégé ces cas. Corrigé par repli sur le département réel d'un concert déjà rattaché à la salle candidate quand `salles.dept` est vide (`COALESCE(s.dept, SELECT c.dept FROM concerts c WHERE c.salle_id = s.id AND c.dept IS NOT NULL LIMIT 1)`). **Rattrapage sur `raccrocherSallesParNomNorm`** (repli par égalité exacte de `nom_norm`, appelé juste après `chercherSalleParTokens` dans `PersisterConcerts.resoudreIdentitesSources`) : découvert en écrivant le test d'intégration de #973 que ce second repli n'avait aucun filtre dept du tout et défaisait silencieusement la protection du premier pour deux salles homonymes au texte strictement identique (le cas Casino Barrière : les deux entrées portent littéralement le même nom, seule la ville des concerts rattachés diffère) — même correctif appliqué aux deux méthodes.

**Réalignement `salle_id` post-réconciliation, nouveau (ticket #1210, v2.9.1)** : `raccrocherSallesParNomNorm` (extraite dans sa propre classe `worker.persister.RaccrocheurSallesParNomNorm`) ne se limitait jusqu'ici qu'à rattacher les concerts sans `salleId` du tout — un concert **déjà résolu** dont le `salleNorm` converge ensuite vers une salle différente (typiquement une sous-salle nouvellement établie par la réconciliation de noms du même lot) gardait son ancien `salleId`, sans jamais être réévalué. Cas concret : une fiche Eventim sans indication de sous-salle est résolue au complexe parent avant réconciliation ; la réconciliation de noms du même lot absorbe ensuite une variante qui fait converger son `salleNorm` vers celui d'une sous-salle déjà établie — sans réalignement, `salleId` restait celui du complexe, créant un événement cross-source distinct pour la même date/artiste au lieu de fusionner avec l'observation déjà en base. `raccrocher()` compare désormais, pour chaque concert déjà résolu, le `nom_norm` connu de sa salle au `salleNorm` actuel du concert et réaligne `salleId` sur la salle correspondante en cas de divergence (même filtre dept que `chercherSalleParTokens`, repli sur le département d'un concert déjà rattaché) — laisse inchangés les concerts résolus par clé forte (`chercherSalleParCleForte`), dont le `salleNorm` ne partage par construction aucune correspondance exacte en base.

**`salles.dept` enfin mis à jour après création (ticket #992, v2.7.3)** : `upsertSalleSource` applique désormais `COALESCE(dept, :dept)` à chaque résolution de salle existante (nouvelle source ajoutée à une salle déjà connue) — jusque-là cette colonne restait figée à sa valeur d'INSERT initiale pour toujours, ce qui privait le repli ci-dessus (#973) de son bénéfice pour toute salle nouvellement créée sans code postal exploitable au premier import (avant qu'elle n'ait un premier concert rattaché). Vérifié en base prod le 19/07/2026 : 284 salles sans `dept`, dont 281 (99%) récupérables via un concert déjà lié — backfill SQL one-shot de ces 281 salles traité séparément (opération données prod), le correctif de code empêche la récidive pour toute nouvelle salle.

**Repli sur `chercherSalleParTokens` sans `salleSourceId` du tout (ticket #965)** : TM omet parfois `venue.id` pour un événement donné (nom de salle bien renseigné, mais aucun identifiant exploitable) — sans identifiant source, `PersisterConcerts.resoudreIdentitesSources` ne tentait auparavant aucune résolution de salle (`upsertSalleSource` n'est appelé que si `salleSourceId != null`), et le seul filet de secours restant (`raccrocherSallesParNomNorm`) fait un match **exact** sur `nom_norm` — insuffisant pour une variante orthographique. 27 concerts à venir (26 TM + 1 Eventim) étaient concernés, dont AC/DC au Metronum ou Dorothée au Palais des Congrès de Paris, tous datés de mai-juin 2026 et jamais résorbés depuis. `resoudreIdentitesSources` appelle désormais `chercherSalleParTokens` (même mécanisme fuzzy que ci-dessus) pour tout concert sans `salleSourceId`, avant la résolution `artiste_id`. Sans correspondance trouvée, `salle_id` reste `null` — aucune salle n'est créée sans identifiant source fiable (contrairement à `upsertSalleSource`, qui peut créer une salle car il dispose d'un identifiant à enregistrer dans `salle_sources`).

**Mapping `salle_sources` réutilisé sans contrôle géographique, corrigé (v2.8.5, #1112)** : `PersisteurConcertsDb.resoudreUuidsParSource` fait un lookup direct `(source, identifiant_externe) → salle_id` sur un mapping déjà établi, court-circuitant entièrement tous les garde-fous ci-dessus (`estDoublonSalle`, filtre dept) qui ne s'appliquaient jusque-là qu'à la _création_ d'un nouveau mapping, jamais à sa réutilisation. Constaté en prod : un identifiant TM déjà mappé vers une salle de Quimper (dept 29) résolvait un concert Chimène Badi dont le département réel (22, Saint-Brieuc) contredisait ce mapping — origine exacte non déterminée (mapping antérieur, ou réattribution d'identifiant côté TM), mais 1 seule salle sur les 5 ayant plusieurs identifiants TM distincts présentait une incohérence géographique réelle, gap structurel plutôt qu'épidémie. `PersisterConcerts.resoudreIdentitesSources` valide désormais le département connu de la salle mappée (`ReconciliateurSalles.deptsConnus`, même repli `COALESCE`/concert déjà rattaché que `chercherSalleParTokens`) contre celui du concert entrant avant de lui faire confiance — en cas d'incohérence, le mapping est écarté (averti dans `logs_admin`, `source=persistance`) et la résolution retombe sur `chercherSalleParTokens`/`chercherSalleParCleForte`.

**Le garde-fou #1112 se déclenchait sans empêcher le doublon de se reconstituer, corrigé (v2.8.6, #1119)** : le même concert Chimène Badi restait dupliqué malgré le rejet répété (3 fois/jour) du mapping incohérent — la résolution retombe alors sur `chercherSalleParCleForte`, dont le `SELECT salle_id ... LIMIT 1` (sans `ORDER BY`) matchait les deux lignes du doublon (même `artiste_norm`+`date`+`heure`+`dept` côté `concerts`) et pouvait retourner indifféremment la salle correcte (Saint-Brieuc, dept 22) ou celle déjà mal rattachée (Quimper, dept 29) — reconfirmant parfois sa propre erreur. `chercherSalleParCleForte` récupère désormais tous les candidats et les filtre par `deptsConnus` (même mécanisme que #1112 ci-dessus) avant de choisir ; si aucun candidat n'est géographiquement cohérent avec le concert entrant, retourne `null` (log warn) plutôt que de deviner.

**Retry nocturne des concerts orphelins (v2.7.8, #1040)** : le repli ci-dessus (#965) peut toujours échouer à l'insertion (salle pas encore connue à cette date). `ReconciliateurSalles.retenterSallesOrphelines()`, appelé une fois par nuit par `ReconciliationNocturneService`, reprend tous les concerts futurs avec `salle_id IS NULL` et retente `chercherSalleParTokens` — la salle correspondante peut être apparue depuis, via un autre événement TM avec `venue.id` renseigné, Eventim ou Digitick. Volume concerné faible (quelques dizaines de concerts), pas de raison qu'une résolution par nom réussisse plusieurs fois par jour si elle a échoué la veille — d'où une fréquence nocturne plutôt qu'à chaque cycle de fetch.

**Repli par clé forte quand les noms n'ont aucun rapport textuel (v2.8.3, #1088/#1091)** : tous les critères précédents supposent un minimum de recouvrement lexical entre les deux noms — inopérant quand Eventim utilise un nom de salle abrégé/stylisé sans aucun rapport avec le nom TM complet (« Ed&n » / « Espace Dollfus Noack », « P.m.c. Strasbourg » / « Palais des Congres-Salle Erasme », « Theatre le Forum Frejus » / « Le Forum - Salle Gounod » — les trois vérifiés en base prod, zéro token en commun dans chaque paire). Ce motif s'est révélé bien plus large que le cas isolé initialement rapporté (« Salle Erasme ») — la quasi-totalité d'une tournée Zazie en portait la marque. `ReconciliateurSalles.chercherSalleParCleForte` : dernier repli avant création d'une salle (`upsertSalleSource`) ou abandon (`resoudreIdentitesSources` sans `salleSourceId`) — si un concert déjà en base partage exactement `artiste_norm`+`date`+`heure`+`dept` avec le concert à résoudre, sa salle est réutilisée indépendamment du nom. Restreint aux cas où `heure` et `dept` sont tous deux connus (jamais de correspondance sur `date` seule, trop faible) : deux sources indépendantes rapportant le même artiste à la minute et au département près ne peuvent structurellement pas désigner deux évènements réels distincts — même logique que l'ajout de `heure`/`dept` à la clé de regroupement salle (ticket #1033 plus haut), mais appliquée ici en dernier recours plutôt qu'en clé de regroupement.

**Choix non déterministe parmi plusieurs candidats validés, corrigé (v2.8.4, #1099)** : `chercherSalleParTokens` retenait le premier candidat de la liste `LIMIT 50` validé par `estDoublonSalle`, sans `ORDER BY` — non déterministe pour un nom générique de complexe multi-salles. Constaté en prod : « La Seine Musicale - Boulogne Billancourt » (Eventim, Lara Fabian) valide à la fois « La Seine Musicale - Grande Seine » (où les concerts ont réellement lieu) et « Seine Musicale - Auditorium P.devedjian » via le seul pivot « musicale » — les deux partagent `{seine, musicale}`, mais avec un Jaccard différent (0.4 vs 0.33 contre le nom cible), rattaché arbitrairement à l'un ou l'autre selon l'ordre SQL. `chercherSalleParTokens` retient désormais, parmi tous les candidats validés, celui au Jaccard de tokens le plus élevé — plus de sélection arbitraire.

**Fusion rétroactive nocturne par clé forte, `FusionSallesClePorteeService` (v2.8.4, #1099)** : `chercherSalleParCleForte` (ci-dessus) n'agit qu'au moment de la résolution d'un concert **entrant** — deux salles déjà établies chacune de leur côté (chacune avec ses propres `salle_sources`, éventuellement un `wikidata_id`) n'étaient jamais reconsidérées après coup. Constaté en prod : « Grand Theatre Limoges » (Eventim, sans wikidata) et « Opera de Limoges » (TM, `Q3354551`) — même bâtiment, renommage institutionnel (Grand Théâtre → Opéra-Théâtre → Opéra de Limoges depuis 2016), aucun token textuel en commun, invisible à tout critère de nom. Nouveau job nocturne (`worker.persister.FusionSallesClePorteeService`, appelé par `ReconciliationNocturneService`) : détecte les paires de `salle_id` distincts partageant un concert à venir identique (`artiste_norm`+`date`+`heure`+`dept`, même clé que `chercherSalleParCleForte`) et les fusionne automatiquement — cible choisie par priorité `wikidata_id` connu, puis nombre de concerts, puis UUID le plus petit (déterminisme). Porte le même gabarit de fusion que `ReferentielSallesService.fusionner` (module web, non accessible depuis le worker — dupliqué plutôt que partagé, les deux modules n'ayant pas de dépendance mutuelle). Chaque fusion automatique et destructive (suppression d'une salle établie) est journalisée dans `logs_admin` (`source=reconciliation-nocturne`), jamais silencieuse.

**Filtre `estDoublonSalle` sur les noms ajouté (v2.8.5, #1113)** : le seul critère artiste+date+heure+dept ci-dessus, sans aucune comparaison de nom, s'est révélé insuffisant dès le premier cycle réel — 20 paires fusionnées la nuit du 31/08 au 01/09, dont 6 confirmées à tort entre salles réellement distinctes (Arena du Pays d'Aix/Pasino Grand Aix-en-Provence, Le Trianon absorbant à la fois Élysée Montmartre et La Gaîté Lyrique, Le Bataclan/Petit Bain, La Maroquinerie/Alhambra, La Boule Noire/La Bellevilloise, Parc des Expos Quimper/Parc des Expos Hermione — ce dernier étant l'amplification d'un mapping `salle_sources` corrompu, voir plus haut). Un seul concert coïncidant par erreur upstream suffisait à déclencher la fusion. `detecterPaires` filtre désormais les paires par `CorrespondanceSalle.estDoublonSalle` sur les `nom_norm` des deux salles avant de les retenir. Les 6 fusions erronées défusionnées manuellement (recréation des salles supprimées, réaffectation des concerts par leur `salle_norm` d'origine — préservé sans ambiguïté sur `concerts`, contrairement à `salles` qui ne garde qu'une seule identité après fusion — vérifiée pour les 5 salles ayant un `wikidata_id` connu). Un 7ᵉ cas (« Café de la Danse », absorbant des concerts d'au moins 3 lieux parisiens distincts) est resté documenté sans remédiation jusqu'à sa scission en v2.8.8 (#1177, voir ci-dessous) — la part de contamination préexistante n'était pas isolable avec certitude tant que le champ `concerts.salle` brut n'avait pas été confronté directement.

**Hiérarchie complexe/sous-salle, corrige la racine du cas Seine Musicale ci-dessus (v2.8.8, #1180)** : le correctif v2.8.4 (#1099, départage par Jaccard) choisissait un candidat de façon déterministe mais toujours arbitraire entre deux halls physiquement distincts du même complexe — jamais une vraie séparation. `salles.salle_parent_id` (V58) modélise désormais la relation : un nom qualifié (`"X - Y"`, séparateur perdu par `normaliserTexte` qui remplace les tirets par une espace, d'où une extraction sur le nom **brut**) résout d'abord la base ("La Seine Musicale") via `chercherSalleParTokens`, puis `ResolveurSalleParConcert.resoudreSousSalle` crée/retrouve la sous-salle correspondant au qualificatif plutôt que de rattacher le concert au complexe. `CorrespondanceSalle.qualificatifsDivergents` rejette tout candidat dont le qualificatif brut diverge du nôtre, même si le nom de complexe seul validerait un doublon par Jaccard/pivot — la salle la première rencontrée pour un complexe donné reste par convention le parent (« site, salle non précisée » pour un nom sans qualificatif), les suivantes deviennent des enfants distincts. `FusionSallesClePorteeService.detecterPaires` ajoute un garde-fou géographique indépendant du nom : `salles.latitude`/`longitude` (Wikidata P625, récupérées en SPARQL depuis 2.6.0 mais jamais persistées jusqu'ici) bloquent toute fusion par clé forte au-delà de 500 m quand les deux coordonnées sont connues.

**Détection nocturne de contamination et de doublon sans wikidata_id (v2.8.8, #1177/#1182)** : `worker.sante.CoherenceMultiSalleService` complète les deux mécanismes ci-dessus, purement en journalisation (jamais de fusion/scission automatique). `detecterContamination` compare le nom extrait de chaque source synthétique Eventim/Digitick (`salle_sources.identifiant_externe LIKE 'internal:%'`) à `salles.nom_norm` via `estDoublonSalle` — une mésentente signe un `salle_id` hébergeant probablement plusieurs lieux réels distincts, résidu d'une fusion antérieure au filtre de nom de #1113. `detecterDoublons` balaie toutes les paires de salles par containment de `nom_norm` (même principe que le check SQL `doublons_salle_suffixe.sql`) et département compatible, **sans** exiger de `wikidata_id` ni de concert partagé — le check SQL existant ratait une paire dépourvue de `wikidata_id` des deux côtés (constaté en prod : « Le Kilowatt » OSM / « Le Kilowatt VITRY SUR SEINE » Eventim, fusionnées manuellement en attendant).

**Deux familles de faux positifs corrigées (#1208, #1209, v2.9.1)** : `estContaminationReelle` écartait déjà `estDoublonSalle` seul (trop mécanique dès qu'un côté est bien plus long/court que l'autre) via `nomContenuDansLAutre`/`estSigleDe`, mais deux cas concrets glissaient encore entre les mailles — un identifiant source qui n'est que le nom complété d'une ville (ex. "6mic"/"6mic aix en provence") et un sigle formé des initiales du nom complet (ex. "ed n"/"espace dollfus noack") : désormais explicitement écartés avant de conclure à une contamination réelle. Côté `detecterDoublons`, les paires déjà reliées par `salle_parent_id` (complexe/sous-salle légitime, cf. hiérarchie ci-dessus) étaient signalées à tort comme doublons potentiels — leur nom qualifié ("X - Y") satisfait presque toujours le containment par construction, sans rapport avec un résidu de fusion ; ces paires sont désormais exclues du balayage. `CorrespondanceSalle.estDoublonSalle` reste par ailleurs jugé trop strict pour ce balayage spécifique : son propre critère de containment exige un ratio de longueur minimal de 0.5, qu'une source abrégeant fortement un nom déjà long (ex. les deux cas Kilowatt ci-dessus) ne satisfait pas.

**Maintenance de `nom_norm` (tickets #969/#970, v2.7.2)** : tous les critères ci-dessus supposent un `nom_norm` déjà normalisé (minuscules, apostrophe/tiret substitués — voir le commentaire d'origine de `CorrespondanceSalle` qui donne littéralement l'exemple « l olympia »/« olympia »). Deux mécanismes distincts pouvaient produire un `nom_norm` non conforme, cassant silencieusement le matching Wikidata pour les salles concernées :

- **Désynchronisation au renommage (#969)** : `nom_norm` n'est écrit qu'à la création (`upsertSalleSource`) — `absorberRenommagesSalles` mettait à jour `salles.nom` dès qu'une source apportait un nom mieux noté, sans jamais recalculer `nom_norm` en même temps. Avec le temps, les deux colonnes divergent. 7 grandes salles parisiennes confirmées en prod (L'Olympia, Salle Pleyel, Zénith Paris-La Villette, Opéra-Comique, Plenitude Arena, La Seine Musicale, Théâtre Mogador), sur 230 salles sans `wikidata_id` au 17/07/2026. Corrigé : `absorberRenommagesSalles` recalcule désormais `nom_norm = Normalisation.normaliserTexte(nouveauNom)` dans le même `UPDATE`.
- **`nom_norm` compacté sans espaces sur le flux d'ajout interactif (#970)** : `SalleRepository.upsertSalle`/`upsertSalleAvecLoc` (recherche Nominatim, `/salles` → « Ajouter une salle ») écrivaient `nom_norm = salleCle` — `salleCle` vient de `Normalisation.normaliserSalleCle`, une fonction qui supprime **tous** les espaces (clé alphanumérique compacte), différente et incompatible avec `Normalisation.normaliserTexte` qu'attend `tokensSignificatifs`. Un `nom_norm` sans aucun espace devient un token unique indécomposable — casse les critères 3/4 (Jaccard, pivot) et fragilise le containment. 4 cas confirmés (Accorhotels Arena, Le 106 Rouen, L'Empreinte, Paris La Défense Arena). Corrigé : `nom_norm` calculé via `Normalisation.normaliserTexte` dans les deux méthodes ; `salle_cle` reste inchangé (c'est bien son rôle de clé naturelle sans espaces).

Backfill des salles déjà désynchronisées en prod : opération manuelle sur données, hors code (comme pour #659/#902 plus haut).

**Même famille de bug, sur `concerts.salle_norm` cette fois (ticket #1060, v2.7.10)** : `PersisteurConcertsDb.SQL_UPSERT_CONFLIT` mettait à jour `concerts.salle` sur conflit (`CASE WHEN upper(EXCLUDED.salle) != EXCLUDED.salle THEN EXCLUDED.salle ELSE concerts.salle END` — préfère un nom correctement casé à un nom tout en majuscules) mais jamais `concerts.salle_norm` dans la même clause, qui restait figé sur sa valeur de la toute première insertion pour ce `salle_id`. Constaté en prod : des lignes `salle="Theatre du Chatelet"` avec `salle_norm="theatre hebertot"` (et l'inverse) — deux vrais théâtres parisiens distincts, chacun avec son `salle_id`/`wikidata_id` propre, faisant apparaître un faux doublon dans les scripts de contrôle basés sur `salle_norm`. Différent de #969 ci-dessus : ici c'est la colonne texte par événement (`concerts.salle_norm`), pas la colonne de référence (`salles.nom_norm`) — la clé de conflit de l'upsert (`uq_concerts_artiste_date_heure_salle`) porte sur `salle_id` (UUID), pas sur le texte, donc deux libellés `salle` différents peuvent légitimement se succéder pour un même `salle_id` au fil des fetches sans jamais déclencher `absorberRenommagesSalles`. Corrigé par symétrie avec `salle` dans la clause `CASE`. Backfill de 158 lignes `concerts` déjà désynchronisées en prod, calculées via un programme Java autonome compilé contre `core.Normalisation.normaliserTexte` (jamais une approximation SQL à la main, cf. piège déjà documenté pour `estDoublonSalle`) — vérifié 0 désynchronisation restante après exécution.

**Normalisation des noms d'artiste TM (ticket #703)** : `Normalisation.normaliserTexte` supprime maintenant le signe `$` sans ajouter d'espace (le `$` est un stylisme artistique — « Chri$tian » → « chritian ») et remplace ` & ` par ` and ` (harmonisation entre fetches TM — « Katia & Marielle Labèque » et « Katia and Marielle Labèque » produisent le même `artiste_norm`). Le `$`sans espace entre lettres donnait un`artiste_norm`parasite avec espaces (« chri tian gate »), empêchant la réconciliation Jaro ≥ 0.95 avec la version corrigée. Les doublons déjà créés sont nettoyés par`supprimerDoublonsParUrl` au prochain fetch (URL TM stable).

**Choix Jaro pour les artistes** : Jaro (sans pondération Winkler du préfixe) est empiriquement meilleur que Levenshtein pour les noms propres courts. Avec Levenshtein 0.85, « julien dore » et « julien morel » (deux artistes distincts) auraient pu être fusionnés (sim ≈ 0.83, juste sous le seuil) ; avec Jaro pur, leur score est 0.914 < 0.95. À l'inverse, « krash karma » / « krashkarma » donne Jaro 0.97 ≥ 0.95 — cas problématique avec l'ancienne métrique. Les troncatures TM (« aliz »/« alizee », « fawn »/« fawnn ») passent par le containment.

Les deux passes opèrent en deux temps : intra-lot, puis contre les valeurs déjà persistées en base pour la même clé de regroupement. La valeur déjà en base est conservée comme canonique lors d'un match inter-fetch ; intra-lot, la chaîne la plus longue est choisie.

**Préfixe de mot complet, généralisation d'une famille de correctifs ponctuels (v2.8.8, #1178/#1179)** : Jaro et le containment (ci-dessus) ratent le cas d'un ajout substantiel par une seule source — co-tête d'affiche (« Earl Sweatshirt » / « Earl Sweatshirt & Mike », ratio de containment 15/24 ≈ 0.625 sous le seuil 0.65) ou suffixe de tournée (« Jay Z » / « Jay Z 30 »). Déjà rencontré ponctuellement sans correctif générique (Baby Keem/espace insécable et Pussycat Dolls/heure de report, v2.8.5). `estDoublonArtiste` accepte désormais un nom court (**au moins 2 mots**, garde-fou contre un simple prénom comme « mike » préfixe de « mike tyson ») qui est un préfixe du nom long suivi d'une espace, sans exigence de ratio de longueur.

**Fiches package/VIP Ticketmaster et concerts sans artiste suivi (v2.8.8, #1179)** : `PersisteurConcertsDb.supprimerDoublonsParSalleId` tolère un écart d'heure quelconque entre deux lignes dès que l'une des deux est un package (URL `/pack/`, détecté par le même motif que `MapeurEvenementTM`) — une fiche package référence souvent une heure distincte de la fiche principale du même événement réel. La fiche non-package l'emporte toujours comme référence conservée, avant même la priorité de source (TM > Eventim > Digitick). Ce mécanisme exige `artiste_id` non nul des deux côtés (comparaison par égalité d'UUID) — insuffisant pour un artiste que personne ne suit par nom (matché uniquement via la salle suivie, `artiste_id` alors perpétuellement NULL, constaté en prod sur Jay-Z/Earl Sweatshirt). `supprimerDoublonsSansArtisteId` (nouveau) complète ce cas en comparant `artiste_norm` en mémoire via `CorrespondanceArtiste.estDoublonArtiste`, regroupé par `(salle_id, date)`. `RecalculerMatchesService` masque un concert package isolé (aucune fiche normale correspondante trouvée) des matches/notifications tant qu'il le reste, sans l'exclure de la persistance (préserve le signal précoce qu'un événement existe avant l'ouverture de la billetterie normale).

**Guérison par URL indépendante du nom (v2.8.8, #1181)** : `ReconciliateurArtistes.reconcilierUnArtiste` ne guérit une ligne déjà persistée sous un nom corrompu par Deezer (branche inéligible, `corrigerArtisteExistantEnBase`) que si `estDoublonArtiste` relie encore l'ancien nom corrompu et le nouveau — un mauvais rapprochement Deezer peut produire un nom sans aucune parenté textuelle avec l'original (constaté en prod : « Nino Arial », humoriste, corrompu en « Niño Árbol », artiste espagnol sans rapport), rendant cette guérison structurellement impossible. `corrigerParUrl` (nouveau) ajoute un second chemin de réconciliation ancré sur l'URL de l'événement (même mécanisme que `PersisteurConcertsDb.resoudreParUrl`) : deux fiches de la même URL désignent nécessairement le même événement réel, la correction s'applique alors indépendamment de toute similarité de nom dès que l'entrant est inéligible à la résolution Deezer.

**Propagation `artiste_id` (ticket #670)** : lors de la réconciliation inter-fetch d'artiste, si le concert entrant n'a pas d'`artiste_id` mais que le concert existant en base en a un, l'`artiste_id` est propagé vers l'entrant avant l'upsert.

**Transitivité** : si A→B et B→C sont détectés dans le même lot, `resoudreChaines` remonte les chaînes pour unifier A, B, C vers un seul canonique — sans nécessiter qu'A et C soient directement similaires.

**Ordre des passes** : 1. `reconcilierSalles`, 2. `reconcilierArtistes`, 3. `reconcilierSalles` (seconde passe). La seconde passe salle couvre le cas où le nom de salle et le nom d'artiste varient simultanément entre deux fetches, ce qui empêchait la première passe d'identifier le concert déjà en base.

**Méthodes** : `estDoublonSalle`, `estDoublonArtiste`, `reconcilierSalles`, `reconcilierArtistes`, `resoudreChaines`.

### Nettoyage des doublons par URL

Après chaque upsert, `supprimerDoublonsParUrl` élimine les doublons créés par un renommage canonique d'artiste : si le même concert existe deux fois avec des `artiste_norm` différents mais la même `(source, url, date, heure)`, l'entrée la plus ancienne est supprimée.

**Attention — concerts de résidence TM** : Ticketmaster assigne la même URL à toutes les dates d'une résidence (ex. Slimane à la Salle Pleyel — 20 dates, 2 URLs). La condition `c1.date = c2.date AND c1.heure IS NOT DISTINCT FROM c2.heure` dans la requête garantit que seuls de vrais doublons (même date) sont supprimés, pas des dates distinctes d'une même série.

### Corruption silencieuse par la résolution Deezer — deux mécanismes distincts (v2.7.11, #1065)

Un concert « Holiday On Ice » (spectacle sur glace, classification TM `divers`) a été observé en base sous le nom « Holiday Nice » — l'artiste marginal (`nb_fan=84`) que #1063 avait déjà identifié comme faux positif de la résolution Deezer pour cette classification. Le correctif #1063 (`CLASSIFICATIONS_NON_MUSICALES`) empêche pourtant une NOUVELLE résolution vers ce nom erroné — la persistance du symptôme malgré le correctif signalait donc au moins un second mécanisme, distinct de la résolution Deezer elle-même, capable de réintroduire ou de perpétuer un nom déjà corrompu.

**Premier mécanisme — `resoudreParUrl` trop large.** `PersisteurConcertsDb.resoudreParUrl` (résolution par `(source, url)`, indépendante de la clé `(artiste_norm, date, heure, salle_id)` habituelle) s'appliquait à toutes les sources. Or `supprimerDoublonsParUrl` (voir ci-dessus, Nettoyage des doublons par URL) — le mécanisme d'auto-guérison existant pour une même `(source, url, date, heure)` avec deux `artiste_norm` différents, qui conserve la ligne la plus récente (`updated_at`) — ne pouvait jamais s'engager tant que `resoudreParUrl` réécrivait systématiquement l'entrant sur l'`artiste_norm` déjà stocké avant même que le doublon candidat n'existe. `resoudreParUrl` est désormais scopé à la source Eventim uniquement (seule source où cette résolution avait sa raison d'être initiale) — TM et Digitick retrouvent le bénéfice de l'auto-guérison par URL.

**Second mécanisme — la réconciliation fuzzy inter-fetch elle-même.** Même après le premier correctif, le nom corrompu revenait : `ReconciliateurArtistes` (voir Réconciliation inter-fetch ci-dessus) force l'entrant à converger vers l'`artiste_norm` déjà en base dès qu'un match Jaro/containment est détecté — comportement structurellement nécessaire pour qu'un renommage légitime de la même source fusionne bien en une seule ligne (vérifié : Jaro("holiday nice", "holiday on ice") = 0.952, au-dessus du seuil 0.95). Si la ligne déjà en base porte le nom corrompu et que l'entrant (une fois #1063 appliqué) porte le nom correct, la réconciliation fait pourtant régresser l'entrant vers le nom corrompu — le correctif de classification ne profite jamais aux concerts déjà persistés avant lui.

`EligibiliteResolutionDeezer` (nouvelle classe partagée, `worker.persister`, extraite d'`estEligibleResolutionDeezer`) distingue désormais deux régimes dans `ReconciliateurArtistes` : pour un concert **éligible** à la résolution Deezer (donc potentiellement corruptible), le comportement protecteur historique est inchangé — l'entrant converge vers l'existant. Pour un concert **inéligible** (nom brut, jamais passé par Deezer — donc fiable par construction, ex. classification `theatre`/`divers`/`sports`), une correspondance fuzzy avec une ligne existante déclenche à la place une correction rétroactive : `UPDATE concerts SET artiste = :nouveau, artiste_norm = :nouveauNorm WHERE artiste_norm = :ancien AND date = :date AND salle_norm = :salle` — la ligne déjà en base est corrigée pour adopter le nom fiable de l'entrant, au lieu que l'entrant régresse vers le nom potentiellement corrompu.

### Détection d'un concert disparu du catalogue source (v2.7.8, #1042)

Un concert déjà persisté peut cesser d'apparaître dans les fetchs suivants (retiré par la source sans passer par un statut explicite `cancelled`/`offsale`, ou simplement absent d'une page dont le contenu a changé) sans que rien ne le distingue d'un concert toujours valide en base. `concerts.absences_consecutives`/`absence_detectee_le` (V47 web / V27 worker) : à chaque cycle de `FetchArtistesBatchJob`, tout concert déjà connu d'un artiste du lot mais non reconfirmé par ce cycle voit son compteur incrémenté (comparaison sur `updated_at` capturé avant la persistance du lot) ; un concert reconfirmé voit son compteur remis à 0. Au-delà de 5 absences consécutives, `absence_detectee_le` est posé et le front affiche un badge « À vérifier » (`SpectacleDto.informationNonConfirmee`) — **sans jamais masquer le concert**, décision produit explicite : mieux vaut signaler une incertitude à l'utilisateur que faire disparaître silencieusement une information peut-être toujours valide. Mécanisme scopé au pipeline artiste (`FetchArtistesBatchJob`) uniquement pour ce jalon — l'extension au pipeline salle est un prolongement naturel non traité ici, pas un oubli silencieux.

### `recalculerMatches` — matching salle normalisé

Le matching des salles suivies utilise `concerts.salle_norm` (insensible à la casse et aux accents) et non `concerts.salle`.

**Classe Java** : `fr.strapontin.worker.persister.PersisterConcerts` + `RecalculerMatchesService`
