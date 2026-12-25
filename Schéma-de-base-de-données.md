# Schéma de base de données

Les tables de PostgreSQL 19, regroupées par domaine, avec le rôle de leurs colonnes notables. Le schéma est celui de la dernière migration ; la liste exhaustive des colonnes se lit dans la base (`\d nom_table`).

## Migrations

- Flyway, un seul jeu de migrations : `java/web/src/main/resources/db/migration/` (`V{N}__description.sql`), appliqué au démarrage du web et par les tests du worker.
- Une migration appliquée ne se modifie jamais.
- Toute clé étrangère est indexée ; un test le vérifie à chaque build.
- V118 renomme le lien de salle du Kilowatt (`salle_sources.identifiant_externe` `kilowatt` devient `placeminute:le kilowatt`) pour que ses fiches soient retrouvées quand Placeminute devient une source à plusieurs salles ; rien n'est renommé si l'identifiant cible existe déjà.
- V117 fait de même pour le `ı` (i sans point, « Atlı » donnait « atl »), qui devient `i` ; une clé d'une autre origine ou en collision est laissée telle quelle.
- Règles complètes : `.claude/rules/sql-migrations.md`.
- V116 recalcule les clés normalisées (`evenements.artiste_norm`, `evenement_artistes.artiste_norm`, `artistes.nom_norm`) qui avaient perdu la lettre d'une ligature `œ` ou `æ`, seulement quand la clé actuelle est celle de l'ancienne règle ; les collisions sont laissées au rapprochement habituel.

## Concerts

**`evenements`** : un concert réel, unique quelle que soit la billetterie.

`evenements.annule_le` (V122) : date de la dernière annonce d'annulation ; seule une vente observée après elle remet la séance en vente.

- Identité : `artiste_norm`, `date`, `heure`, `salle_id`, unique ensemble (`uq_evenements`, valeurs nulles comprises).
- `date_a_confirmer` (V112) : fiche issue d'un pass de plusieurs jours, dont la date est celle du premier jour ; exposée par la vue `concerts`, signalée « date à confirmer » dans les messages.
- `maintenu_le` : séance que l’administrateur a gardée alors qu’une billetterie ne la renvoie plus ; elle n’est plus signalée à supprimer.
- Rattachement : `artiste_id`, `salle_id` (null tant que non résolus), `salle_norm`, `salle_cle` (colonne générée : `salle_norm` réduit aux lettres et chiffres, pour la recherche d'une salle non résolue), `dept`, `ville` (reprise de la salle quand la billetterie l'omet, jamais vide).
- Vente : `statut` (`onsale`, `presale`, `offsale`, `rescheduled`, `postponed`, `cancelled`), `disponible` (calculé : en vente, prévente, reporté ou inconnu), `presale_debut`, `presale_nom`.
- Disparition : `absences_consecutives`, `absence_detectee_le`, `suppression_suggeree_le` (proposé à l'administrateur).
- `first_seen`, `updated_at`.

**`observations`** : une publication d'un événement par une billetterie, avec le `statut` qu'elle donne à l'événement (`cancelled` par exemple).

- `evenement_id`, `source` (`ticketmaster`, `eventim`, `digitick`, `site_salle`), `url` ; unique par événement, source et URL (`uq_observations`).
- `artiste_brut`, `salle_brut` : noms tels que publiés.

**`evenement_artistes`** : autres artistes d'une soirée partagée (festival, plateau) : `evenement_id`, `artiste_norm`, `artiste_nom` (tel que publié), `artiste_id` (relié dès que l'artiste entre au référentiel). Les matches et notifications en tiennent compte.

**`concerts`** (vue) : chaque événement avec sa meilleure observation (fiche normale avant fiche « package », puis Ticketmaster, Eventim, Digitick) ; sa classification est la plus fréquente parmi toutes les fiches de l'artiste reconnu (à égalité, l'ordre alphabétique), celle de la fiche pour un artiste non reconnu. Les lectures passent par elle ; les écritures vont dans `evenements` et `observations`.

## Référentiel

**`salles`** : une salle réelle.

- `nom`, `nom_norm`, `nom_cle` (colonne générée : `nom_norm` réduit aux lettres et chiffres, pour la recherche à l'ajout), `nom_affiche` (correction manuelle prioritaire), `salle_cle` (clé unique : nom normalisé, suivi du département pour un homonyme).
- Lieu : `ville`, `dept`, `code_postal`, `latitude`, `longitude`, `origine_position` (`wikidata`, `sources` ou `geocodage`). `commune_verifiee_le` : dernière vérification de la commune par géocodage inverse.
- `salle_parent_id` : complexe dont la salle est une sous-salle.
- `plusieurs_scenes` (V110) : salle déclarée par un administrateur comme regroupant plusieurs scènes ; ses créneaux doubles ne sont plus signalés ni fusionnés, sauf titres variantes d'un même programme.
- `position_cherchee_le` (V113) : dernier essai de géocodage d'une salle sans position (nouvel essai après 30 jours).
- Enrichissement : `wikidata_id`, `jour_batch` (jour de passage dans la rotation hebdomadaire).
- Signalements historiques : `contamination_signalee`, `doublon_signale`, `coherence_wikidata_signalee`.

**`salle_sources`** : un lieu tel qu'une billetterie le publie, rattaché à une salle.

- Clé : `source`, `identifiant_externe` (`internal:<nom>@<code postal>` pour Eventim, qui n'a pas d'identifiant de lieu).
- Position publiée : `latitude`, `longitude`, `code_postal` ; `libelle_source`, `ville_source` (Eventim).
- Santé : `nb_zero_consecutifs`, `suspect_depuis`, `dernier_nb_resultats`, `dernier_fetch_le` (dernière interrogation du lieu) ; `contamination_acceptee_le` (faux positif décidé par un admin). `position_cherchee_le` (V124) : dernière tentative de recherche de la position d'un lieu.

**`artistes`** : `nom`, `nom_norm` (unique), `nom_affiche`, `wikidata_id`, `deezer_id`, `alias_wikidata`, `jour_batch`.

**`artiste_sources`** : identifiant d'un artiste chez une source, `verifie_le` (dernière vérification du nom de l'artiste chez Eventim).

- `nb_zero_consecutifs`, `suspect_depuis`.
- `necessite_intervention_le` : écart de nom à vérifier par un admin ; `nom_tm_incoherent`, `nom_tm_ignore` (écart accepté).

**`salles_paires_distinctes`** : paires de salles déclarées distinctes par un admin (`salle_a` < `salle_b`), jamais plus signalées.

## Utilisateurs et préférences

**`users`**

- Compte : `username`, `display_username`, `email`, `pending_email`, `role` (`user`, `admin`).
- Double authentification : `two_factor_enabled`, `two_factor_secret` (chiffré), `totp_failure_count`.
- Sécurité : `verrouille`, `revocation_admin_le` (rétrogradation programmée), `changement_mdp_force_le` (nouveau mot de passe exigé).
- Parrainage : `parrain_id` (utilisateur qui a invité le compte, `ON DELETE SET NULL`), `plafond_invitations` (plafond d'invitations en attente propre au compte, nul = plafond par défaut).
- Cycle de vie : `must_change_credentials` (invitation non activée), `relance_invitation_envoyee_le`, `derniere_connexion_le` (dernière activité), `purge_le` (purge programmée).

**`invitations_utilisateurs`** : invitation envoyée par un utilisateur (`parrain_id`, `email`, `token_hash`, `cree_le`, `expire_le`, `active_le`, `annulee_le`) ; le statut (en attente, activée, expirée, annulée) se déduit des dates. **`envois_invitations`** : un enregistrement par envoi (premier envoi et renvois), base de la cadence, conservé 7 jours.

**`accounts`** : mot de passe bcrypt du compte. **`verifications`** : jetons hachés des liens envoyés par email (`reset:`, `invite:`, changement d'email), avec leur expiration.

**`user_config`** : `departements`, `filtre_disponibles`, `frequence_notifications` (`jamais`, `quotidien`, `hebdomadaire`, `temps_reel` ; défaut `hebdomadaire` depuis la 3.0.3), `notif_artistes` (défaut vrai), `notif_salles`, leurs équivalents push, `notif_nouvelle_version`, `theme`, `changelog_version_vue`, `onboarding_vu`, `dernier_appareil_retire_le`, `cause_dernier_retrait_appareil` et `avertissement_canal_perdu_le` (avertissement de compte sans canal joignable). Une ligne est créée à la création de chaque compte.

**`user_artistes`**, **`user_salles`** : artistes et salles suivis.

**`user_matches`** : concerts proposés à un utilisateur (`concert_id` est l'identifiant de l'événement). `cree_le` (rapprochement avec le compte, point de départ du délai de notification attendu), `vu_le` (badge Nouveau), `masque_le`, `notification_envoyee_le`, `statut_notifie` (dernier statut de vente notifié). `annonce_envoyee` (V111) : le match a réellement été annoncé à l'utilisateur, par opposition à un match marqué lu en silence (séance indisponible dès sa création) ; seul le premier appelle un message d'annulation. `canal_a_reprendre` (V123, `EMAIL` ou `PUSH`) : canal dont l'envoi a échoué et qui sera seul retenté.

**`push_abonnements`** : `endpoint`, `p256dh`, `auth`, `appareil` (nommé d'après le navigateur), `echecs_consecutifs` (révocation après 5 échecs sur 5 jours, 404/410 aussitôt), `premier_echec_le` (début de la série), `dernier_echec_le`, `dernier_echec_statut` et `dernier_envoi_reussi_le`.

**`spring_session`**, **`spring_session_attributes`** : sessions (Spring Session). **`session_appareils`** : identifiant d'appareil exposé au navigateur à la place de l'identifiant de session, `user_agent` et `mode_affichage` (`PWA`, `NAVIGATEUR` ou `INCONNU`). **`appareils_connus`** (V121) : appareils déjà vus pour un compte (`user_id`, `user_agent` borné à 512 caractères, `mode_affichage`, `vu_le`), référence de l'alerte « connexion depuis un nouvel appareil » (les vingt vus le plus récemment sont gardés).

## Exploitation

| Table                      | Rôle                                                                                                  |
| -------------------------- | ----------------------------------------------------------------------------------------------------- |
| `app_config`               | Configuration chiffrée (clés d'API, quotas, curseurs, bannière)                                       |
| `logs_admin`               | Journal (niveau, source, message, métadonnées JSON) ; 30 jours                                        |
| `fetch_jobs`               | Dernière exécution de chaque job                                                                      |
| `fetch_jobs_historique`    | Exécutions des 14 derniers jours, `retry_cible` distinguant un retry ciblé d'un cycle complet          |
| `signalements_matching`    | Anomalies détectées (type, entité, confiance, détails, `resolu_manuellement`) ; un seul signalement actif par type et entité |
| `communications_incident`  | Communications d'incident publiées, nombre d'envois, mot de passe exigé                               |
| `cadences_appels_externes` | Prochain appel autorisé par service externe (Ticketmaster, Nominatim), partagé entre web et worker    |
| `couverture_departements`  | Concerts à venir relevés chaque nuit par département, depuis quand à zéro, absence reconnue par l'admin |
| `push_differes`            | Push retenus pendant la plage silencieuse (22 h à 7 h), envoyés à 7 h                                  |
| `notifications_version`    | Quelle version de l'application a déjà été notifiée à quel utilisateur                                |
| `webhooks_resend_recus`    | Identifiants Svix des événements Resend déjà traités (V114), purgés après 7 jours : un rejeu n'est pas retraité |
| `flyway_schema_history`    | Migrations appliquées                                                                                 |

## Index trigramme

Sept index GIN `pg_trgm` servent les recherches par fragment de nom (`LIKE '%…%'`, `ILIKE`). Ils ne se gardent que s'ils sont utilisés : les compteurs de parcours (`pg_stat_user_indexes`) se relisent après plusieurs jours de charge réelle, et un index sans usage se retire par migration.

| Index | Requête qui le vise |
|---|---|
| `idx_observations_artiste_brut_trgm`, `idx_observations_salle_brut_trgm` | préfiltre de la recherche texte de Découverte |
| `idx_evenements_salle_cle_trgm` | recherche d'une salle non résolue (`salle_cle LIKE`) |
| `idx_salles_nom_cle_trgm` | recherche d'une salle à l'ajout (`nom_cle LIKE`) |
| `idx_salles_nom_trgm`, `idx_salles_ville_trgm` | filtres du Référentiel des salles (`ILIKE`) |
| `idx_artistes_nom_trgm` | filtre du Référentiel des artistes (`ILIKE`) |

`idx_evenements_artiste_norm_trgm` a été retiré par `V109` : la seule recherche d'artiste sur les événements compare `replace(artiste_norm, ' ', '')`, une expression que cet index ne couvrait pas. Un index sur cette expression se justifiera si l'autocomplétion ralentit.
