# Schéma de base de données

Schéma défini via **Flyway 12** dans `java/web/src/main/resources/db/migration/`.

⚠️ **Convention** : ne jamais modifier le schéma à la main. Créer une nouvelle migration `V{N}__description.sql`. L'application applique les migrations au démarrage via Flyway.

⚠️ **Le worker (`java/worker/src/main/resources/db/migration/`) a son propre jeu de migrations, numéroté indépendamment** (les deux appliquent le même schéma en pratique, mais V23 web ≠ V23 worker). Le tableau ci-dessous documente le jeu **web** ; le worker mirrore chaque migration avec ses propres numéros (ex. V41-43 web ⇔ V16-18 worker pour le jalon 2.6.0, #706/#711).

Migrations actuelles :

| Fichier                                           | Contenu                                                                                                                                                                                                                                          |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `V1__schema_complet.sql`                          | Schéma initial v2 (toutes les tables)                                                                                                                                                                                                            |
| `V2__verifications.sql`                           | Table `verifications` (tokens reset MDP)                                                                                                                                                                                                         |
| `V3__spring_session.sql`                          | Tables Spring Session JDBC                                                                                                                                                                                                                       |
| `V4__logs_admin.sql`                              | Tables `logs_admin` et `fetch_jobs` (stats jobs)                                                                                                                                                                                                 |
| `V5__supprimer_index_redondants.sql`              | Suppression d'index redondants                                                                                                                                                                                                                   |
| `V6__totp_secret.sql`                             | Colonne `totp_secret` sur `accounts`                                                                                                                                                                                                             |
| `V7__attraction_id_artiste.sql`                   | Colonne `attraction_id` sur `user_artistes` (cache TM persisté)                                                                                                                                                                                  |
| `V8__presale_concert.sql`                         | Colonnes `presale_debut` et `presale_nom` sur `concerts`                                                                                                                                                                                         |
| `V9__presale_disponible.sql`                      | Colonne `presale_disponible` sur `concerts`                                                                                                                                                                                                      |
| `V10__statut_notifie.sql`                         | Colonne `statut_notifie` sur `user_matches`                                                                                                                                                                                                      |
| `V11__pending_email.sql`                          | Colonne `pending_email` sur `users`                                                                                                                                                                                                              |
| `V12__index_gin_trigram.sql`                      | Index GIN trigram pour la recherche textuelle                                                                                                                                                                                                    |
| `V13__changelog_version_vue.sql`                  | Table `changelog_version_vue`                                                                                                                                                                                                                    |
| `V14__vu_le_et_renommage_notifie.sql`             | Renommage `notifie_le` → `notification_envoyee_le`, ajout `vu_le`                                                                                                                                                                                |
| `V15__notif_push_artistes_salles.sql`             | Colonnes `notif_artistes_push` et `notif_salles_push` sur `user_config` (v2.1.3)                                                                                                                                                                 |
| `V16__notif_defaults_false.sql`                   | Valeurs par défaut `false` sur `notif_artistes` et `notif_salles`                                                                                                                                                                                |
| `V17__index_masque_le.sql`                        | Index partiel `idx_user_matches_non_masques (user_id) WHERE masque_le IS NULL`                                                                                                                                                                   |
| `V18__supprimer_colonne_name_users.sql`           | Suppression de la colonne `name` sur `users`                                                                                                                                                                                                     |
| `V19__concerts_salle_cle.sql`                     | Colonne générée `salle_cle` sur `concerts` + index (sargable, matching salle)                                                                                                                                                                    |
| `V20__concerts_index_audit.sql`                   | Index d'audit sur `concerts` (source/url/date)                                                                                                                                                                                                   |
| `V21__fetch_jobs_historique.sql`                  | Table `fetch_jobs_historique` — historique glissant 7 jours des exécutions                                                                                                                                                                       |
| `V22__revocation_admin.sql`                       | Colonne `revocation_admin_le TIMESTAMPTZ` sur `users` — révocation admin différée                                                                                                                                                                |
| `V23__identite_stable_salle_artiste.sql`          | UUID stable `salle_uuid` sur `salles` ; tables `artistes`, `salle_sources`, `artiste_sources` ; colonnes UUID sur `concerts`, `user_artistes`, `user_salles` (ticket #621)                                                                       |
| `V24__nettoyage_schema_uuid.sql`                  | Nettoyage post-backfill #628 : suppression colonnes transitoires (`salle_id`, `tm_venue_id`, `artiste_normalise`, `attraction_id`, `concerts.salle_cle`) ; nouvelles PK UUID ; renommage `salles.id` → `salle_cle` et `salles.salle_uuid` → `id` |
| `V25__heure_cle_conflit_concerts.sql`             | #640 : remplace `uq_concerts_artiste_date_salle` par `uq_concerts_artiste_date_heure_salle UNIQUE NULLS NOT DISTINCT (artiste_norm, date, heure, salle_norm)` — deux séances distinctes coexistent, deux concerts sans heure fusionnent          |
| `V26__corriger_statut_presale_eventim.sql`        | #645 : `inStock=false` Eventim ne mappe plus vers `"presale"` (statut → `null`) ; migration nettoie 11 enregistrements existants                                                                                                                 |
| `V27__fusionner_doublons_salles_eventim_tm.sql`   | #659 : fusion de 7 doublons de salles Eventim/TM via fonction PL/pgSQL idempotente (Zénith de Nantes, Brest Arena, Château de Chambord…)                                                                                                         |
| `V28__fusionner_doublon_artiste_krashkarma.sql`   | #660 : fusion de l'artiste doublon Krashkarma dans Krash Karma (canonique) par `nom_norm` ; concerts, `user_artistes` et `artiste_sources` mis à jour                                                                                            |
| `V29__backfill_salle_uuid_eventim.sql`            | Backfill `salle_uuid` sur les concerts Eventim via `salle_sources` (v2.3.0)                                                                                                                                                                      |
| `V30__backfill_salle_sources_eventim.sql`         | Upsert des salles Eventim dans `salle_sources` (v2.3.0)                                                                                                                                                                                          |
| `V31__supprimer_doublons_concerts_tm_eventim.sql` | Suppression des doublons TM/Eventim par `(artiste_id, salle_uuid, date, heure)` — conserve TM (v2.3.0)                                                                                                                                           |
| `V32__rattacher_concerts_salle_uuid_null.sql`     | Rattachement des concerts sans `salle_uuid` via `salle_sources` (v2.3.0)                                                                                                                                                                         |
| `V33__supprimer_prix_concerts.sql`                | Suppression des colonnes `prix_min` et `prix_max` sur `concerts` (jamais utilisées)                                                                                                                                                              |
| `V34__digitick_enum_et_salles_ville_cp.sql`       | Ajout de `digitick` à l'ENUM `source_concert` ; colonnes `ville` et `cp` sur `salles` (v2.4.0, #610)                                                                                                                                             |
| `V35__renommer_cp_en_dept.sql`                    | Renommage `salles.cp` → `salles.dept` (varchar 5 → varchar 5) — alignement avec `concerts.dept`                                                                                                                                                  |
| `V36__index_user_artistes_et_matches.sql`         | #736 : Recréation de `idx_user_artistes_artiste_id` (supprimé en V24) ; ajout de `idx_user_matches_concert` sur `concert_id` — corrige 69 000+ sequential scans en prod (v2.5.2)                                                                 |
| `V37__corriger_contrainte_unique_concerts.sql`    | #738 : Dédoublonnage des concerts par `(artiste_norm, date, heure, salle_uuid)` ; remplacement de `uq_concerts_artiste_date_heure_salle` de `salle_norm` vers `salle_uuid` — corrige les doublons inter-sources sur une même salle (v2.5.2)      |
| `V38__index_artiste_trgm.sql`                     | #750 : Index GIN `pg_trgm` sur `artistes.nom_normalise` — améliore les performances de recherche floue (v2.5.5)                                                                                                                                  |
| `V39__totp_failure_count.sql`                     | #732 : Colonne `totp_failure_count INT DEFAULT 0` sur `users` — compteur d'échecs TOTP persisté en base (remplace `SESSION_ECHECS_TOTP` en session HTTP) ; verrouillage persistant dès 5 échecs (v2.5.6)                                         |
| `V40__backfill_artiste_id_concerts_futurs.sql`    | Backfill `artiste_id` sur les concerts futurs sans artiste résolu (v2.5.7, #739)                                                                                                                                                                 |
| `V41__sante_sources_health_check.sql`             | #706 : Colonnes `nb_zero_consecutifs`/`suspect_depuis` sur `salle_sources`/`artiste_sources` — suivi de santé des identifiants externes (v2.6.0)                                                                                                 |
| `V42__enrichissement_salles.sql`                  | #711 : Colonnes `wikidata_id`/`nom_affiche` sur `salles`, index unique partiel sur `wikidata_id` (v2.6.0)                                                                                                                                        |
| `V43__enrichissement_artistes.sql`                | #711/#716 : Colonnes `wikidata_id`/`deezer_id`/`nom_affiche` sur `artistes`, index unique partiel sur `wikidata_id` (v2.6.0)                                                                                                                     |
| `V44__necessite_intervention_artiste_sources.sql` | #888 : Colonne `necessite_intervention_le` sur `artiste_sources` — statut binaire Référentiel Artistes (v2.7.0)                                                                                                                                  |
| `V45__renommer_salle_uuid_en_salle_id.sql`        | #933 : Renommage `concerts.salle_uuid`/`user_salles.salle_uuid` → `salle_id`, cohérence avec `artiste_id` (`salles.id` déjà renommé en V24) — index `idx_concerts_salle_uuid` renommé en `idx_concerts_salle_id` (v2.7.0 lot 6)                  |
| `V46__rotation_hebdomadaire_enrichissement.sql`   | #994 : Colonnes `jour_batch smallint` sur `salles`/`artistes` (1-7, ISODOW) + séquence `enrichissement_jour_batch_seq` partagée — rotation hebdomadaire remplaçant `PLAFOND_NOCTURNE` (v2.7.3)                                                   |
| `V47__absences_consecutives_concerts.sql`         | #1042 : Colonnes `absences_consecutives INTEGER DEFAULT 0`/`absence_detectee_le TIMESTAMPTZ` sur `concerts` — détection d'un concert disparu du catalogue source sans le masquer (v2.7.8)                                                        |
| `V48__session_appareils.sql`                      | #1029 : Table `session_appareils` (`appareil_id` UUID opaque, FK → `SPRING_SESSION.SESSION_ID` ON DELETE CASCADE) — gestion des sessions actives depuis `/parametres` (v2.7.8)                                                                   |
| `V54__nom_tm_incoherent_artiste_sources.sql`      | #1077 : Colonnes `nom_tm_incoherent`/`nom_tm_ignore` (text) sur `artiste_sources` — dernier nom TM divergent détecté / dernier accepté par un admin, évite de resignaler indéfiniment le même écart cosmétique (v2.8.1)                          |
| `V55__cadences_appels_externes.sql`               | #1076 : Table `cadences_appels_externes` (`cle` PK text, `prochain_appel_autorise` timestamptz) — cadenceur d'appels HTTP partagé entre web et worker, réservation atomique par `UPDATE ... RETURNING` (v2.8.1)                                  |
| `V56__suppression_suggeree_concerts.sql`          | #1091 : Colonne `suppression_suggeree_le TIMESTAMPTZ` sur `concerts` — remplace la suppression automatique de `purger:concerts-non-confirmes` par un flag revu manuellement depuis l'admin (v2.8.3 ; V34 côté worker)                            |
| `V58__hierarchie_salles_et_coordonnees.sql`       | Colonnes `salle_parent_id`/`latitude`/`longitude` sur `salles` — hiérarchie complexe/sous-salle et coordonnées Wikidata persistées (v2.8.8 ; V39 côté worker)                                                                                    |
| `V59__signalement_coherence_multi_salle.sql`      | Colonnes `contamination_signalee`/`doublon_signale` sur `salles` — débounce des deux contrôles nocturnes de `CoherenceMultiSalleService` (v2.8.8 ; V40 côté worker)                                                                              |
| `V60__signalements_matching.sql`                  | Table `signalements_matching` (point d'entrée unique des nouveaux signalements de matching, index unique partiel actif) (v2.9.0 ; V41 côté worker)                                                                                               |
| `V61__evenements_observations.sql`                | Refonte complète : tables `evenements`/`observations` remplacent `concerts`, qui redevient une vue de compatibilité en lecture ; migration de données 1:1 (v2.9.0 ; V42 côté worker)                                                             |
| `V62__alias_wikidata_artiste.sql`                 | Colonne `alias_wikidata text[]` sur `artistes` — alias Wikidata (`skos:altLabel`) pour pré-acceptation automatique d'un nom de scène TM déjà connu (v2.9.0 ; V43 côté worker)                                                                    |
| `V63__verrouillage_compte.sql`                    | Verrouillage d'un compte par un admin (bloque la connexion, indépendant de la révocation admin) (v3.0.0) |
| `V64__purge_comptes_inactifs.sql`                 | Purge des comptes inactifs depuis 6 mois (relance + délai de grâce 15 jours) et des invités jamais activés ; `derniere_connexion_le`, `purge_le` (v3.0.0) |
| `V65__notif_nouvelle_version.sql`                 | Préférence opt-in de notification push d'une nouvelle version (v3.0.0) |
| `V66__fk_user_artistes_cascade.sql`               | FK `user_artistes.artiste_id` en `ON DELETE CASCADE` (était `SET NULL` sur une colonne de clé primaire) (v3.0.0) |
| `V67__index_user_salles_salle_id.sql`             | Index sur `user_salles.salle_id`, supprimé en V24 et jamais recréé (v3.0.0) |
| `V68__logs_admin_ts_timestamptz.sql`              | `logs_admin.ts` passe de `bigint` (epoch ms) à `timestamptz` (v3.0.0) |
| `V69__push_abonnements_echecs_403.sql`            | Compteur d'échecs 403 consécutifs par abonnement push, nettoyé au-delà d'un seuil (v3.0.0) |
| `V70__salle_sources_lieu_source.sql`              | `salle_sources` : `libelle_source`, `ville_source`, `latitude`/`longitude`, `dernier_nb_resultats` — lieu tel qu'Eventim le nomme et suivi de volume (v3.0.1) |
| `V71__retrait_digitick.sql`                       | Retrait de Digitick : mappings et observations redondantes supprimés, observations seules conservées (v3.0.1) |
| `V72__signalements_salles_decisions.sql`          | `salles.doublon_signale` en FK `ON DELETE SET NULL`, `salle_sources.contamination_acceptee_le`, table `salles_paires_distinctes` (v3.0.1) |
| `V73__communication_incident.sql`                 | Table `communications_incident`, `users.changement_mdp_force_le` (v3.0.1) |

---

## ERD simplifié

```mermaid
erDiagram
    users ||--o{ user_artistes : "suit"
    users ||--o{ user_salles : "suit"
    users ||--o{ user_matches : "a"
    users ||--|| user_config : "configure"
    concerts ||--o{ user_matches : "génère"
    salles ||--o{ user_salles : "référencée par"

    users {
        text id PK
        text username
        text role
    }
    concerts {
        uuid id PK
        text artiste_norm
        date date
        text salle_norm
        source_concert source
    }
    user_artistes {
        text user_id FK
        uuid artiste_id FK
    }
    user_salles {
        text user_id FK
        uuid salle_id FK
    }
    user_matches {
        text user_id FK
        uuid concert_id FK
        timestamptz notification_envoyee_le
        timestamptz vu_le
    }
    user_config {
        text user_id FK
        frequence_notif frequence_notifications
        text theme
    }
    fetch_jobs {
        text type_job PK
        timestamptz derniere_exec
        integer duree_ms
    }
```

## Tables applicatives

### `evenements` + `observations` (V61 web/V42 worker, v2.9.0 — refonte complète)

Remplace l'ancienne table unique `concerts` (identité + toutes les observations de sources mélangées dans une seule ligne, une fiche package TM supprimée comme "doublon" de la fiche normale). `evenements` porte l'identité canonique d'un événement réel (un artiste, une salle, une date/heure), `observations` porte une ligne par `(evenement_id, source, url)` — une fiche package TM et sa fiche normale sont désormais deux observations distinctes du même événement plutôt qu'un doublon supprimé, gain net d'information. La migration de données est un mapping 1:1 (l'ancienne contrainte unique de `concerts` garantissait déjà l'absence de doublon exact par clé).

**`evenements`**

| Colonne                                                                     | Type                       | Nullable                | Description                                                                                                |
| --------------------------------------------------------------------------- | -------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| `id`                                                                        | `uuid`                     | non                     | PK, `gen_random_uuid()`                                                                                    |
| `artiste_id`                                                                | `uuid`                     | **oui**                 | FK → `artistes(id)` ON DELETE SET NULL                                                                     |
| `artiste_norm`                                                              | `text`                     | non                     | Nom d'artiste normalisé — clé d'identité                                                                   |
| `salle_id`                                                                  | `uuid`                     | **oui**                 | FK → `salles(id)` ON DELETE SET NULL                                                                       |
| `salle_norm`                                                                | `text`                     | non                     | Nom de salle normalisé — synchronisé sur l'observation la plus fiable (priorité de source) à chaque upsert |
| `salle_cle`                                                                 | `text GENERATED ALWAYS`    | non                     | `regexp_replace(salle_norm, '[^a-z0-9]', '', 'g')` STORED (reprend la définition historique de `concerts`) |
| `date` / `heure`                                                            | `date` / `time`            | date non, heure **oui** | Date/heure de l'événement                                                                                  |
| `dept` / `ville`                                                            | `varchar` / `text`         | **oui**                 | Localisation                                                                                               |
| `classification` / `genre` / `statut`                                       | `text`                     | **oui**                 | Mêmes valeurs que l'ancienne `concerts`                                                                    |
| `disponible`                                                                | `boolean GENERATED ALWAYS` | non                     | `statut IS NULL OR statut IN ('onsale','presale','rescheduled','postponed')` STORED                        |
| `presale_debut` / `presale_nom`                                             | `timestamptz` / `text`     | **oui**                 | Prévente TM                                                                                                |
| `absences_consecutives` / `absence_detectee_le` / `suppression_suggeree_le` | —                          | oui (sauf compteur)     | Même sémantique que sur l'ancienne `concerts`                                                              |
| `first_seen` / `updated_at`                                                 | `timestamptz`              | non                     | Cycle de vie de l'événement (pas d'une observation individuelle)                                           |

**Contrainte unique** : `uq_evenements` — `UNIQUE NULLS NOT DISTINCT (artiste_norm, date, heure, salle_id)`, reprend exactement la contrainte historique de `concerts` (V37).

**`observations`**

| Colonne                       | Type                    | Nullable | Description                                             |
| ----------------------------- | ----------------------- | -------- | ------------------------------------------------------- |
| `id`                          | `uuid`                  | non      | PK, `gen_random_uuid()`                                 |
| `evenement_id`                | `uuid`                  | non      | FK → `evenements(id)` ON DELETE CASCADE                 |
| `source`                      | `source_concert` (ENUM) | non      | Source de cette observation                             |
| `url`                         | `text`                  | **oui**  | Lien de billetterie propre à cette observation          |
| `artiste_brut` / `salle_brut` | `text`                  | non      | Nom brut tel que fourni par cette source, non normalisé |
| `first_seen` / `updated_at`   | `timestamptz`           | non      | Cycle de vie de cette observation précise               |

**Contrainte unique** : `uq_observations` — `UNIQUE NULLS NOT DISTINCT (evenement_id, source, url)` (`url` inclus, pas seulement `evenement_id, source` — préserve le cas package/normal TM : deux observations distinctes de la même source pour le même événement réel).

**Vue de compatibilité `concerts`** : la table `concerts` est renommée puis remplacée par une vue (agrégation `evenements` + meilleure `observations` par priorité de source TM>Eventim>Digitick via `LATERAL JOIN`, même logique `COALESCE` qu'auparavant) — les lecteurs existants (`AccueilService`, `ArtisteRepository`, `DecouverteService`, `SalleRepository`, `SpectacleService`, `UtilisateurRepository`, `EnrichissementArtistesService`, `EnrichissementSallesService`, `NotificationDigestService`, `RecalculerMatchesService`, `CoherenceWikidataSalleService`, `ReconciliationNomsSalles`, `ResolveurSalleParConcert`) continuent de lire `concerts` sans modification. Une vue multi-table n'étant pas modifiable en SQL, les écritures ciblent directement `evenements`/`observations` : `PersisteurConcertsDb`, `FusionSallesClePorteeService`, `ReconciliateurArtistes`, `WorkerFetchService`, `WorkerPurgeService`, `ConcertsAdminService`, `ReferentielArtistesService`, `ReferentielSallesService`. Le pattern de fusion (salle ou artiste) préserve désormais les observations plutôt que de les supprimer : supprime les observations du doublon partageant déjà `(source, url)` avec la cible, réassigne le reste, supprime l'évènement source devenu vide.

**ENUM `source_concert`** : `'ticketmaster'`, `'eventim'`, `'digitick'` (plus alimentée depuis v3.0.1, V71 ; valeur conservée, PostgreSQL ne sait pas retirer une valeur d'enum).

---

### `salles`

Référentiel des salles. Alimenté par le worker lors de la persistance des concerts et par `SalleService.ajouter`.

| Colonne                       | Type               | Nullable | Description                                                                                                                                                                                                                                                |
| ----------------------------- | ------------------ | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                          | `uuid`             | non      | **Nouvelle PK UUID** — stable, généré à l'insertion (`DEFAULT gen_random_uuid()`). Résiste aux renommages (#621)                                                                                                                                           |
| `salle_cle`                   | `text`             | non      | Clé naturelle normalisée (ex. `"olympia"`) — contrainte UNIQUE. Ancienne PK text renommée en V24 (#628)                                                                                                                                                    |
| `nom`                         | `text`             | non      | Nom d'affichage — mis à jour par `PersisterConcerts` en cas de renommage (même `id`)                                                                                                                                                                       |
| `nom_norm`                    | `text`             | non      | Nom normalisé (clé de matching)                                                                                                                                                                                                                            |
| `ville`                       | `text`             | oui      | Commune connue (V34, #610)                                                                                                                                                                                                                                 |
| `dept`                        | `varchar(5)`       | oui      | Département (V34/V35, renommé depuis `cp`)                                                                                                                                                                                                                 |
| `wikidata_id`                 | `text`             | oui      | Q-ID Wikidata (V42, #711) — index unique partiel `WHERE wikidata_id IS NOT NULL`                                                                                                                                                                           |
| `nom_affiche`                 | `text`             | oui      | Nom canonique (enrichissement auto Wikidata/OSM ou override manuel admin #710, V42) — jamais écrasé s'il est déjà présent                                                                                                                                  |
| `coherence_wikidata_signalee` | `text`             | oui      | Signature (commune Wikidata + type de contamination) de la dernière incohérence déjà journalisée par `CoherenceWikidataSalleService` (V51, #1072) — évite de re-signaler indéfiniment un état déjà connu, réinitialisée quand la salle redevient cohérente |
| `salle_parent_id`             | `uuid`             | oui      | FK → `salles.id` (V58, v2.8.8) — rattache une sous-salle à son complexe (ex. "La Seine Musicale - Grande Seine" / "- Auditorium P.devedjian") ; `NULL` pour une salle simple ou le complexe lui-même                                                       |
| `latitude`/`longitude`        | `double precision` | oui      | Coordonnées WGS84 issues de Wikidata P625 (V58, v2.8.8) — récupérées en SPARQL depuis 2.6.0 pour la validation d'enrichissement mais jamais stockées jusqu'ici ; utilisées comme garde-fou géographique (500 m) avant toute fusion de salles par clé forte |
| `contamination_signalee`      | `text`             | oui      | Signature (liste triée des noms internes divergents) de la dernière contamination multi-lieux déjà journalisée par `CoherenceMultiSalleService` (V59, v2.8.8) — même patron de débounce que `coherence_wikidata_signalee`                                  |
| `doublon_signale`             | `text`             | oui      | UUID de l'autre salle d'une paire déjà signalée comme doublon potentiel par `CoherenceMultiSalleService` (V59, v2.8.8), mémorisé sur la salle au plus petit UUID de la paire                                                                               |
| `doublon_signale` (V72)       | `uuid`             | oui      | Depuis v3.0.1 : FK → `salles.id` `ON DELETE SET NULL` (était `text`, référence pendante après fusion ou purge) |

---

### `artistes`

Référentiel global des artistes (tous utilisateurs confondus). Alimenté par `ArtisteService.ajouter` et `PersisterConcerts`.

| Colonne          | Type     | Nullable | Description                                                                                                                                                                                                 |
| ---------------- | -------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`             | `uuid`   | non      | PK UUID stable, généré à l'insertion                                                                                                                                                                        |
| `nom`            | `text`   | non      | Nom d'affichage — mis à jour en cas de renommage source (#621)                                                                                                                                              |
| `nom_norm`       | `text`   | non      | Nom normalisé — contrainte unique `uq_artistes_nom_norm`                                                                                                                                                    |
| `wikidata_id`    | `text`   | oui      | Q-ID Wikidata (V43, #711) — index unique partiel `WHERE wikidata_id IS NOT NULL`                                                                                                                            |
| `deezer_id`      | `text`   | oui      | ID Deezer (P2722 Wikidata, ou confirmé par Deezer, V43, #711)                                                                                                                                               |
| `nom_affiche`    | `text`   | oui      | Nom canonique (enrichissement auto Wikidata/Deezer ou override manuel admin #710, V43) — jamais écrasé s'il est déjà présent                                                                                |
| `alias_wikidata` | `text[]` | oui      | Noms alternatifs (`skos:altLabel` Wikidata, V62 web/V43 worker, v2.9.0) — utilisés pour pré-accepter automatiquement un nom TM incohérent déjà connu comme nom de scène, sans validation manuelle préalable |

---

### `salle_sources`

Correspondance source externe → salle interne. Peuplée par `SalleService.ajouter` (TM) et `scripts/backfill-621.sql`.

| Colonne               | Type          | Nullable | Description                                                                                                                                                                                                                                                       |
| --------------------- | ------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `salle_id`            | `uuid`        | non      | PK + FK → `salles(id)` (cascade delete)                                                                                                                                                                                                                           |
| `source`              | `text`        | non      | PK — nom de la source (ex. `"ticketmaster"`)                                                                                                                                                                                                                      |
| `identifiant_externe` | `text`        | non      | PK — ID dans la source externe (ex. `"KovZpaZGFe"`)                                                                                                                                                                                                               |
| `nb_zero_consecutifs` | `int`         | non      | Compteur d'échecs consécutifs (0 concert), reset à 0 dès succès (`DEFAULT 0`, V41, #706)                                                                                                                                                                          |
| `suspect_depuis`      | `timestamptz` | **oui**  | Posé au 3e échec consécutif (~6h) ; `NULL` = vivant. Remis à `NULL` (avec `nb_zero_consecutifs`) dès que `ReconciliationNocturneService` confirme activement l'identifiant TM vivant — ce compteur passif ne fait que proposer un candidat à vérifier (V41, #706) |
| `libelle_source`      | `text`        | oui      | Nom exact du lieu chez la source (Eventim : filtre `venue_names`), saisi en admin ou relevé (V70, v3.0.1) |
| `ville_source`        | `text`        | oui      | Ville telle que la source l'orthographie (Eventim : filtre `city_names`) (V70, v3.0.1) |
| `latitude`/`longitude`| `double precision` | oui | Coordonnées du lieu relevées sur la source (V70, v3.0.1) |
| `dernier_nb_resultats`| `integer`     | oui      | Nombre de concerts au dernier fetch du lieu — base du signalement `chute_resultats_salle` (V70, v3.0.1) |
| `contamination_acceptee_le` | `timestamptz` | oui | Contamination jugée faux positif par un admin, plus jamais re-signalée (V72, v3.0.1) |

**Clé primaire composite** : `(source, identifiant_externe)`.

---

### `artiste_sources`

Correspondance source externe → artiste interne. Peuplée par `scripts/backfill-621.sql`.

| Colonne                     | Type          | Nullable | Description                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------- | ------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `artiste_id`                | `uuid`        | non      | PK + FK → `artistes.id` (cascade delete)                                                                                                                                                                                                                                                                                                                                                                                                        |
| `source`                    | `text`        | non      | PK — nom de la source (ex. `"ticketmaster"`)                                                                                                                                                                                                                                                                                                                                                                                                    |
| `identifiant_externe`       | `text`        | non      | PK — ID dans la source externe (ex. `"K8vZ91713p0"`)                                                                                                                                                                                                                                                                                                                                                                                            |
| `nb_zero_consecutifs`       | `int`         | non      | Compteur d'échecs consécutifs (0 concert), reset à 0 dès succès (`DEFAULT 0`, V41, #706)                                                                                                                                                                                                                                                                                                                                                        |
| `suspect_depuis`            | `timestamptz` | **oui**  | Posé au 3e échec consécutif (~6h) ; `NULL` = vivant. Remis à `NULL` (avec `nb_zero_consecutifs`) dès que `ReconciliationNocturneService` confirme activement l'identifiant TM vivant — ce compteur passif ne fait que proposer un candidat à vérifier (V41, #706)                                                                                                                                                                               |
| `necessite_intervention_le` | `timestamptz` | **oui**  | Posé uniquement par `ReconciliationNocturneService.redecouvrirArtiste` quand la vérification active confirme l'ID mort ET qu'aucun remplaçant n'est trouvé (jamais sur le seul compteur passif, trop de faux positifs — 65% constatés le 06/07/2026). Efface à `NULL` au premier fetch de nouveau positif ou à une fusion admin. Fait foi pour le statut Référentiel Artistes, désormais binaire `a_jour`/`invalide` (V44 web/V19 worker, #888) |
| `nom_tm_incoherent`         | `text`        | **oui**  | Dernier nom TM divergent détecté par `healthCheckNomsArtistesTM` (comparaison floue, `CorrespondanceArtiste.estDoublonArtiste`) — rafraîchi à chaque détection, y compris quand `necessite_intervention_le` était déjà posé (V54 web/V32 worker, #1077)                                                                                                                                                                                         |
| `nom_tm_ignore`             | `text`        | **oui**  | Dernier nom TM explicitement accepté par un admin (`ReferentielArtistesService.ignorerIntervention`, copié depuis `nom_tm_incoherent`) — `healthCheckNomsArtistesTM` ne resignale que si le nom TM courant diffère de cette valeur (V54 web/V32 worker, #1077)                                                                                                                                                                                  |

**Clé primaire composite** : `(source, identifiant_externe)`.

---

### `user_artistes`

Artistes suivis par utilisateur.

| Colonne           | Type          | Nullable | Description                                                              |
| ----------------- | ------------- | -------- | ------------------------------------------------------------------------ |
| `user_id`         | `text`        | non      | PK + FK → `users.id` (cascade delete)                                    |
| `artiste_id`      | `uuid`        | non      | PK + FK → `artistes(id)` — UUID stable de l'artiste (#621, NOT NULL V24) |
| `artiste_affiche` | `text`        | non      | Nom d'affichage canonique                                                |
| `created_at`      | `timestamptz` | non      | Date d'ajout                                                             |

**Clé primaire composite** : `(user_id, artiste_id)`.

**Index** : `idx_user_artistes_artiste_id` sur `artiste_id` — requêtes `WHERE artiste_id = ?` de `RecalculerMatchesService` (#736, V36 — index supprimé en V24 puis recréé).

> V24 (#628) : suppression de `artiste_normalise` (ancienne PK text), `attraction_id` (cache TM désormais dans `artiste_sources`).

---

### `user_salles`

Salles suivies par utilisateur.

| Colonne      | Type          | Nullable | Description                                                                                                              |
| ------------ | ------------- | -------- | ------------------------------------------------------------------------------------------------------------------------ |
| `user_id`    | `text`        | non      | PK + FK → `users.id` (cascade delete)                                                                                    |
| `salle_id`   | `uuid`        | non      | PK + FK → `salles(id)` (ON DELETE CASCADE) — UUID stable (#621, NOT NULL V24), renommé depuis `salle_uuid` en V45 (#933) |
| `created_at` | `timestamptz` | non      | Date d'ajout                                                                                                             |

**Clé primaire composite** : `(user_id, salle_id)`.

> V24 (#628) : suppression de `salle_id` (ancienne PK text FK → `salles.salle_cle`) et `tm_venue_id` (remplacé par `salle_sources`).

---

### `user_config`

Préférences par utilisateur. Une ligne par user.

| Colonne                   | Type                     | Nullable | Défaut     | Description                                                                                                                                             |
| ------------------------- | ------------------------ | -------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `user_id`                 | `text`                   | non      | —          | PK + FK → `users.id` (cascade delete)                                                                                                                   |
| `departements`            | `text[]`                 | non      | `{}`       | Codes départements configurés                                                                                                                           |
| `filtre_disponibles`      | `boolean`                | non      | `true`     | Masquer les concerts épuisés                                                                                                                            |
| `frequence_notifications` | `frequence_notif` (ENUM) | non      | `'jamais'` | Fréquence des emails : `jamais` \| `temps_reel` \| `quotidien`                                                                                          |
| `notif_artistes`          | `boolean`                | non      | `true`     | Email — concerts d'artistes suivis                                                                                                                      |
| `notif_salles`            | `boolean`                | non      | `false`    | Email — concerts des salles suivies                                                                                                                     |
| `notif_artistes_push`     | `boolean`                | non      | `true`     | Push — concerts d'artistes suivis (v2.1.3, migration V15)                                                                                               |
| `notif_salles_push`       | `boolean`                | non      | `true`     | Push — concerts des salles suivies (v2.1.3, migration V15)                                                                                              |
| `theme`                   | `theme_interface` (ENUM) | non      | `'auto'`   | Préférence de thème : `auto` \| `clair` \| `sombre`                                                                                                     |
| `onboarding_vu`           | `boolean`                | non      | `false`    | Modale d'onboarding déjà vue (V52+V53, #982) — comptes existants backfillés à `true`, y compris ceux sans ligne `user_config` du tout (V53, rattrapage) |
| `updated_at`              | `timestamptz`            | non      | `now()`    | Date de dernière modification                                                                                                                           |

---

### `user_matches`

Index de matching concerts ↔ utilisateurs. Calculé par le worker, jamais écrit manuellement.

| Colonne                   | Type          | Nullable | Description                                                                                                                                                                       |
| ------------------------- | ------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `user_id`                 | `text`        | non      | PK + FK → `users.id` (cascade delete)                                                                                                                                             |
| `concert_id`              | `uuid`        | non      | PK + FK → `concerts.id` (cascade delete)                                                                                                                                          |
| `notification_envoyee_le` | `timestamptz` | **oui**  | Date à laquelle la notification email/push a été envoyée. `NULL` = pas encore notifié. Utilisé par `NotificationDigestService` pour éviter les doublons.                          |
| `vu_le`                   | `timestamptz` | **oui**  | Date à laquelle l'utilisateur a vu ce concert dans l'app (visite de `/`). `NULL` = badge "Nouveau" affiché. Remis à `NULL` lors d'une transition presale→onsale pour re-signaler. |
| `masque_le`               | `timestamptz` | **oui**  | Date à laquelle l'utilisateur a masqué ce concert depuis l'Accueil (`NULL` = visible)                                                                                             |

**Clé primaire composite** : `(user_id, concert_id)`.

**Index** :

- `idx_user_matches_user` sur `user_id` — requêtes de listing
- `idx_user_matches_non_masques` sur `(user_id) WHERE masque_le IS NULL` — requête principale de `SpectacleService` (V17)
- `idx_user_matches_non_vus` sur `(user_id) WHERE notification_envoyee_le IS NULL` — index partiel pour les concerts non encore notifiés
- `idx_user_matches_concert` sur `concert_id` — DELETE CASCADE de `PurgerConcertsJob` (#736, V36)

---

### `fetch_jobs`

Stats des dernières exécutions de jobs Quartz. Une ligne par `type_job`. Mise à jour par le worker après chaque exécution.

| Colonne         | Type          | Nullable | Description                                         |
| --------------- | ------------- | -------- | --------------------------------------------------- |
| `type_job`      | `text`        | non      | PK — identifiant du job (`region`, `artiste`, etc.) |
| `derniere_exec` | `timestamptz` | **oui**  | Timestamp de la dernière exécution                  |
| `duree_ms`      | `integer`     | **oui**  | Durée en millisecondes                              |
| `nb_inseres`    | `integer`     | **oui**  | Concerts nouvellement insérés                       |
| `nb_mis_a_jour` | `integer`     | **oui**  | Concerts mis à jour                                 |
| `erreur`        | `text`        | **oui**  | Message d'erreur si échec (`null` si succès)        |

---

### `fetch_jobs_historique`

Historique glissant des exécutions de jobs Quartz. Alimenté à chaque exécution (en parallèle de l'upsert `fetch_jobs`). Purgé quotidiennement — rétention 7 jours.

| Colonne         | Type          | Nullable | Description                                  |
| --------------- | ------------- | -------- | -------------------------------------------- |
| `id`            | `bigserial`   | non      | PK séquentielle                              |
| `type_job`      | `text`        | non      | Identifiant du job (`fetch:region`, etc.)    |
| `exec_le`       | `timestamptz` | non      | Horodatage de l'exécution                    |
| `duree_ms`      | `integer`     | **oui**  | Durée en millisecondes                       |
| `nb_inseres`    | `integer`     | **oui**  | Concerts nouvellement insérés                |
| `nb_mis_a_jour` | `integer`     | **oui**  | Concerts mis à jour                          |
| `erreur`        | `text`        | **oui**  | Message d'erreur si échec (`null` si succès) |

**Index** : `exec_le` — requêtes de tendance sur fenêtre temporelle.

---

### `logs_admin`

Journal des événements admin et auth. Alimenté depuis le web et le worker. Remplace les clés Redis de l'ancienne architecture.

| Colonne   | Type        | Nullable | Description                                       |
| --------- | ----------- | -------- | ------------------------------------------------- |
| `id`      | `bigserial` | non      | PK séquentielle                                   |
| `ts`      | `bigint`    | non      | Timestamp epoch ms (`System.currentTimeMillis()`) |
| `niveau`  | `text`      | non      | `info`, `warn`, `error`                           |
| `source`  | `text`      | non      | Ex. : `auth`, `admin`, `config`, `worker`         |
| `message` | `text`      | non      | Message humain                                    |
| `meta`    | `jsonb`     | **oui**  | Données contextuelles (userId, ip…)               |

**Index** : `ts DESC` — lecture des 200 dernières entrées.

---

### `signalements_matching` (V60 web/V41 worker, v2.9.0)

Point d'entrée unique pour les nouveaux signalements de matching (`SignalementMatchingService`, worker.sante) — complémentaire aux mécanismes déjà établis (`artiste_sources.necessite_intervention_le`, `salles.contamination_signalee`, `salles.doublon_signale`), non migrés vers cette table pour ne pas déstabiliser un flux déjà en production.

| Colonne       | Type          | Nullable | Description                                                                                           |
| ------------- | ------------- | -------- | ----------------------------------------------------------------------------------------------------- |
| `id`          | `bigserial`   | non      | PK séquentielle                                                                                       |
| `type`        | `text`        | non      | Type de signalement (ex. `collision_wikidata_artiste`, `cycle_salle_parent`, `mot_generique_suggere`) |
| `entite_type` | `text`        | non      | `salle`, `artiste` ou `evenement`                                                                     |
| `entite_id`   | `uuid`        | non      | Identifiant de l'entité concernée                                                                     |
| `confiance`   | `text`        | non      | Niveau de confiance (`basse`/`haute`)                                                                 |
| `detecte_le`  | `timestamptz` | non      | Horodatage de détection (`DEFAULT now()`)                                                             |
| `resolu_le`   | `timestamptz` | **oui**  | `NULL` = signalement actif                                                                            |
| `details`     | `jsonb`       | **oui**  | Métadonnées structurées propres au type de signalement                                                |

**Index unique partiel** : `idx_signalements_actifs` — `(type, entite_id) WHERE resolu_le IS NULL`. Empêche de re-signaler indéfiniment une même incohérence déjà active — `signaler()` fait un simple `ON CONFLICT DO NOTHING` dessus, même pattern debounce que `salles.coherence_wikidata_signalee`.

---

### `salles_paires_distinctes` (V72 web/V55 worker, v3.0.1)

Paires de salles signalées en doublon puis déclarées distinctes par un admin — `CoherenceMultiSalleService` ne les re-signale plus.

| Colonne      | Type          | Nullable | Description |
| ------------ | ------------- | -------- | ----------- |
| `salle_a`    | `uuid`        | non      | PK + FK → `salles.id` (`ON DELETE CASCADE`) |
| `salle_b`    | `uuid`        | non      | PK + FK → `salles.id` (`ON DELETE CASCADE`) |
| `decidee_le` | `timestamptz` | non      | `DEFAULT now()` |

`CHECK (salle_a < salle_b)` : paire ordonnée selon l'ordre de PostgreSQL, qui diffère de `UUID.compareTo` en Java — le code ordonne par représentation textuelle.

---

### `communications_incident` (V73 web/V56 worker, v3.0.1)

Communication d'incident de sécurité ; une seule active (`terminee_le IS NULL`) à la fois.

| Colonne                | Type          | Nullable | Description |
| ---------------------- | ------------- | -------- | ----------- |
| `id`                   | `bigserial`   | non      | PK |
| `titre`/`message`      | `text`        | non      | Contenu affiché (texte brut) |
| `publiee_le`           | `timestamptz` | non      | `DEFAULT now()` |
| `terminee_le`          | `timestamptz` | oui      | Clôture par un admin (ou publication d'une nouvelle communication) |
| `nb_emails`/`nb_push`  | `integer`     | non      | Envois effectifs |
| `changement_mdp_force` | `boolean`     | non      | Nouveau mot de passe exigé de tous les comptes |

---

### `push_abonnements`

Abonnements Web Push des utilisateurs. Un utilisateur peut avoir plusieurs abonnements (multi-appareils, cap 10).

| Colonne    | Type          | Nullable | Description                                   |
| ---------- | ------------- | -------- | --------------------------------------------- |
| `id`       | `uuid`        | non      | Clé primaire, générée par `gen_random_uuid()` |
| `user_id`  | `text`        | non      | FK → `users.id` (cascade delete)              |
| `endpoint` | `text`        | non      | URL du push service propre à l'appareil       |
| `p256dh`   | `text`        | non      | Clé publique ECDH de l'abonnement             |
| `auth`     | `text`        | non      | Secret d'authentification de l'abonnement     |
| `cree_le`  | `timestamptz` | non      | Date d'abonnement                             |

**Contrainte unique** : `(user_id, endpoint)`.

**Index** : `user_id`.

---

### `app_config`

Configuration applicative chiffrée. Modifiable par l'admin depuis `/admin`. Toutes les valeurs sont chiffrées AES-256-GCM.

| Colonne           | Type          | Nullable | Description                                         |
| ----------------- | ------------- | -------- | --------------------------------------------------- |
| `cle`             | `text`        | non      | PK — ex. `TICKETMASTER_API_KEY`, `VAPID_PUBLIC_KEY` |
| `valeur_chiffree` | `text`        | non      | Valeur chiffrée AES-256-GCM, encodée en Base64      |
| `mis_a_jour_le`   | `timestamptz` | non      | Horodatage de la dernière modification              |

**Chiffrement** : AES-256-GCM. Clé dérivée de `APP_CONFIG_SECRET` via SHA-256.
⚠️ Changer `APP_CONFIG_SECRET` → toutes les valeurs `app_config` illisibles.

**Clés gérées** : `TICKETMASTER_API_KEY`, `RESEND_API_KEY`, `CONTACT_EMAIL`, `PUBLIC_BASE_URL`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `TM_QUOTA_JSON` (non chiffré — JSON brut).

---

## Tables auth et session

### `users`

| Colonne                   | Type                      | Nullable | Description                                      |
| ------------------------- | ------------------------- | -------- | ------------------------------------------------ |
| `id`                      | `text`                    | non      | PK — UUID généré par Java                        |
| `email`                   | `text`                    | non      | Email unique                                     |
| `email_verified`          | `boolean`                 | non      | `true` par défaut à la création admin            |
| `role`                    | `role_utilisateur` (ENUM) | non      | `user` \| `admin`                                |
| `username`                | `text`                    | **oui**  | Identifiant de connexion unique (minuscules)     |
| `display_username`        | `text`                    | **oui**  | Identifiant pour l'affichage                     |
| `two_factor_enabled`      | `boolean`                 | non      | TOTP activé                                      |
| `two_factor_secret`       | `text`                    | **oui**  | Secret TOTP Base32 — `NULL` si non configuré     |
| `totp_failure_count`      | `int`                     | non      | Compteur d'échecs TOTP persisté (v2.5.6, V39)    |
| `must_change_credentials` | `boolean`                 | non      | `true` à la création par l'admin — premier login |
| `verrouille`              | `boolean`                 | non      | Compte verrouillé par un admin (V63, v3.0.0) |
| `derniere_connexion_le`   | `timestamptz`             | **oui**  | Dernière connexion réussie (V64, v3.0.0) |
| `purge_le`                | `timestamptz`             | **oui**  | Purge pour inactivité programmée (V64, v3.0.0) |
| `relance_invitation_envoyee_le` | `timestamptz`       | **oui**  | Relance d'invitation non activée (V64, v3.0.0) |
| `changement_mdp_force_le` | `timestamptz`             | **oui**  | Nouveau mot de passe exigé (communication d'incident), levé au changement effectif (V73, v3.0.1) |
| `created_at`              | `timestamptz`             | non      | —                                                |
| `updated_at`              | `timestamptz`             | non      | —                                                |

---

### `accounts`

Stocke les credentials (hash du mot de passe).

| Colonne       | Type          | Nullable | Description                         |
| ------------- | ------------- | -------- | ----------------------------------- |
| `id`          | `text`        | non      | PK                                  |
| `account_id`  | `text`        | non      | Identifiant du compte (= `user_id`) |
| `provider_id` | `text`        | non      | `credential` pour email/password    |
| `user_id`     | `text`        | non      | FK → `users.id` (cascade delete)    |
| `password`    | `text`        | **oui**  | Hash bcrypt du mot de passe         |
| `created_at`  | `timestamptz` | non      | —                                   |
| `updated_at`  | `timestamptz` | non      | —                                   |

**Encodeur** : `BCryptPasswordEncoder` Spring Security 7. Les anciens hash scrypt (v1 Better-Auth) sont re-hashés en bcrypt au premier login via `BetterAuthPasswordEncoder`.

---

### `verifications`

Tokens éphémères pour le reset de mot de passe.

| Colonne      | Type          | Nullable | Description                   |
| ------------ | ------------- | -------- | ----------------------------- |
| `id`         | `text`        | non      | PK                            |
| `identifier` | `text`        | non      | Email ou identifiant cible    |
| `value`      | `text`        | non      | Token (UUID, stocké en clair) |
| `expires_at` | `timestamptz` | non      | Expiration du token           |
| `created_at` | `timestamptz` | **oui**  | —                             |
| `updated_at` | `timestamptz` | **oui**  | —                             |

---

### `SPRING_SESSION` + `SPRING_SESSION_ATTRIBUTES`

Tables Spring Session JDBC. Sessions HTTP persistantes — survivent aux redémarrages. Gérées automatiquement par Spring Session.

| Colonne                 | Description                           |
| ----------------------- | ------------------------------------- |
| `PRIMARY_ID`            | PK interne                            |
| `SESSION_ID`            | ID de session (cookie `SESSION`)      |
| `CREATION_TIME`         | Timestamp de création (epoch ms)      |
| `LAST_ACCESS_TIME`      | Dernier accès (epoch ms)              |
| `MAX_INACTIVE_INTERVAL` | TTL en secondes                       |
| `EXPIRY_TIME`           | Expiration (epoch ms)                 |
| `PRINCIPAL_NAME`        | Identifiant de l'utilisateur connecté |

---

### `session_appareils` (V48, #1029)

Associe un identifiant opaque à chaque session Spring Session, pour la gestion des sessions actives (« appareils ») depuis `/parametres`. Table applicative propre au module web — n'existe pas côté worker (`spring.flyway.enabled=false`).

| Colonne       | Type          | Nullable | Description                                                                                           |
| ------------- | ------------- | -------- | ----------------------------------------------------------------------------------------------------- |
| `appareil_id` | `uuid`        | non      | PK, `DEFAULT gen_random_uuid()` — seul identifiant exposé côté client, sans rapport avec `session_id` |
| `session_id`  | `text`        | non      | UNIQUE, FK → `SPRING_SESSION.SESSION_ID` ON DELETE CASCADE — jamais exposé côté client                |
| `user_id`     | `text`        | non      | FK → `users.id` ON DELETE CASCADE                                                                     |
| `user_agent`  | `text`        | **oui**  | En-tête `User-Agent` capturé à l'enregistrement                                                       |
| `cree_le`     | `timestamptz` | non      | `DEFAULT now()`                                                                                       |

**Index** : `idx_session_appareils_user (user_id)`.

**Pourquoi un identifiant opaque** : le vrai `session_id` n'est jamais renvoyé au client — un XSS qui lirait la liste des appareils ne peut donc pas déduire un identifiant de session directement exploitable pour usurper une session active.

**Pourquoi la ligne n'est pas insérée pendant le login** : Spring Session (JDBC) ne persiste la ligne `SPRING_SESSION` en base qu'à la toute fin de son propre filtre servlet, après que le contrôleur de login a déjà rendu sa réponse — la clé étrangère vers `SPRING_SESSION` serait violée systématiquement si l'insertion avait lieu depuis `AuthController.login()`. `AppareilEnregistrementInterceptor` (Spring MVC) réalise l'enregistrement au premier appel API authentifié qui suit le login, moment où la session est nécessairement déjà persistée.
