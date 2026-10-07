# Schéma de base de données

Les tables de PostgreSQL 18, regroupées par domaine, avec le rôle de leurs colonnes notables. Le schéma est celui de la dernière migration ; la liste exhaustive des colonnes se lit dans la base (`\d nom_table`).

## Migrations

- Flyway, un seul jeu de migrations : `java/web/src/main/resources/db/migration/` (`V{N}__description.sql`), appliqué au démarrage du web et par les tests du worker.
- Une migration appliquée ne se modifie jamais.
- Toute clé étrangère est indexée ; un test le vérifie à chaque build.
- Règles complètes : `.claude/rules/sql-migrations.md`.

## Concerts

**`evenements`** : un concert réel, unique quelle que soit la billetterie.

- Identité : `artiste_norm`, `date`, `heure`, `salle_id`, unique ensemble (`uq_evenements`, valeurs nulles comprises).
- Rattachement : `artiste_id`, `salle_id` (null tant que non résolus), `salle_norm`, `dept`, `ville`.
- Vente : `statut` (`onsale`, `presale`, `offsale`, `rescheduled`, `postponed`, `cancelled`), `disponible` (calculé : en vente, prévente, reporté ou inconnu), `presale_debut`, `presale_nom`.
- Disparition : `absences_consecutives`, `absence_detectee_le`, `suppression_suggeree_le` (proposé à l'administrateur).
- `first_seen`, `updated_at`.

**`observations`** : une publication d'un événement par une billetterie.

- `evenement_id`, `source` (`ticketmaster`, `eventim`, `digitick`), `url` ; unique par événement, source et URL (`uq_observations`).
- `artiste_brut`, `salle_brut` : noms tels que publiés.

**`concerts`** (vue) : chaque événement avec sa meilleure observation (fiche normale avant fiche « package », puis Ticketmaster, Eventim, Digitick). Les lectures passent par elle ; les écritures vont dans `evenements` et `observations`.

## Référentiel

**`salles`** : une salle réelle.

- `nom`, `nom_norm`, `nom_affiche` (correction manuelle prioritaire), `salle_cle` (clé unique : nom normalisé, suivi du département pour un homonyme).
- Lieu : `ville`, `dept`, `code_postal`, `latitude`, `longitude`, `origine_position` (`wikidata`, `sources` ou `geocodage`).
- `salle_parent_id` : complexe dont la salle est une sous-salle.
- Enrichissement : `wikidata_id`, `jour_batch` (jour de passage dans la rotation hebdomadaire).
- Signalements historiques : `contamination_signalee`, `doublon_signale`, `coherence_wikidata_signalee`.

**`salle_sources`** : un lieu tel qu'une billetterie le publie, rattaché à une salle.

- Clé : `source`, `identifiant_externe` (`internal:<nom>@<code postal>` pour Eventim, qui n'a pas d'identifiant de lieu).
- Position publiée : `latitude`, `longitude`, `code_postal` ; `libelle_source`, `ville_source` (Eventim).
- Santé : `nb_zero_consecutifs`, `suspect_depuis`, `dernier_nb_resultats` ; `contamination_acceptee_le` (faux positif décidé par un admin).

**`artistes`** : `nom`, `nom_norm` (unique), `nom_affiche`, `wikidata_id`, `deezer_id`, `alias_wikidata`, `jour_batch`.

**`artiste_sources`** : identifiant d'un artiste chez une source.

- `nb_zero_consecutifs`, `suspect_depuis`.
- `necessite_intervention_le` : écart de nom à vérifier par un admin ; `nom_tm_incoherent`, `nom_tm_ignore` (écart accepté).

**`salles_paires_distinctes`** : paires de salles déclarées distinctes par un admin (`salle_a` < `salle_b`), jamais plus signalées.

## Utilisateurs et préférences

**`users`**

- Compte : `username`, `display_username`, `email`, `pending_email`, `role` (`user`, `admin`).
- Double authentification : `two_factor_enabled`, `two_factor_secret` (chiffré), `totp_failure_count`.
- Sécurité : `verrouille`, `revocation_admin_le` (rétrogradation programmée), `changement_mdp_force_le` (nouveau mot de passe exigé).
- Cycle de vie : `must_change_credentials` (invitation non activée), `relance_invitation_envoyee_le`, `derniere_connexion_le` (dernière activité), `purge_le` (purge programmée).

**`accounts`** : mot de passe bcrypt du compte. **`verifications`** : jetons hachés des liens envoyés par email (`reset:`, `invite:`, changement d'email), avec leur expiration.

**`user_config`** : `departements`, `filtre_disponibles`, `frequence_notifications` (`jamais`, `quotidien`, `hebdomadaire`, `temps_reel` ; défaut `hebdomadaire` depuis la 3.0.3), `notif_artistes` (défaut vrai), `notif_salles`, leurs équivalents push, `notif_nouvelle_version`, `theme`, `changelog_version_vue`, `onboarding_vu`, `dernier_appareil_retire_le` et `avertissement_canal_perdu_le` (avertissement de perte du dernier canal). Une ligne est créée à la création de chaque compte.

**`user_artistes`**, **`user_salles`** : artistes et salles suivis.

**`user_matches`** : concerts proposés à un utilisateur (`concert_id` est l'identifiant de l'événement). `vu_le` (badge Nouveau), `masque_le`, `notification_envoyee_le`, `statut_notifie` (dernier statut de vente notifié).

**`push_abonnements`** : `endpoint`, `p256dh`, `auth`, `echecs_403_consecutifs`.

**`spring_session`**, **`spring_session_attributes`** : sessions (Spring Session). **`session_appareils`** : identifiant d'appareil exposé au navigateur à la place de l'identifiant de session, et `user_agent`.

## Exploitation

| Table                      | Rôle                                                                                                  |
| -------------------------- | ----------------------------------------------------------------------------------------------------- |
| `app_config`               | Configuration chiffrée (clés d'API, quotas, curseurs, bannière)                                       |
| `logs_admin`               | Journal (niveau, source, message, métadonnées JSON) ; 30 jours                                        |
| `fetch_jobs`               | Dernière exécution de chaque job                                                                      |
| `fetch_jobs_historique`    | Exécutions des 7 derniers jours                                                                       |
| `signalements_matching`    | Anomalies détectées (type, entité, confiance, détails) ; un seul signalement actif par type et entité |
| `communications_incident`  | Communications d'incident publiées, nombre d'envois, mot de passe exigé                               |
| `cadences_appels_externes` | Prochain appel autorisé par service externe, partagé entre web et worker                              |
| `flyway_schema_history`    | Migrations appliquées                                                                                 |
