# Schéma de base de données

Schéma défini dans `packages/core/src/schema.ts` via Drizzle ORM.
Migration initiale unique dans `packages/core/migrations/0000_initial.sql` — reflète le schéma complet de la v1 (toutes les tables + colonne `theme`).
Les nouvelles migrations (post-v1) seront numérotées à partir de `0001`.

⚠️ **Convention** : toujours créer les migrations via `pnpm --filter @strapontin/core db:generate` — jamais à la main. Le fichier `_journal.json` doit être à jour, sinon `drizzle-kit migrate` ignore la migration (exit 0 silencieux).

```bash
# Générer une migration après modification du schéma
pnpm --filter @strapontin/core db:generate

# Appliquer les migrations en attente
pnpm --filter @strapontin/core db:migrate
```

---

## Tables applicatives

### `concerts`

Source de vérité pour tous les concerts, toutes sources confondues et dédoublonnés.

| Colonne          | Type           | Nullable | Description                                                                                                                                                                             |
| ---------------- | -------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`             | `uuid`         | non      | Clé primaire, générée aléatoirement                                                                                                                                                     |
| `artiste`        | `text`         | non      | Nom d'artiste tel que fourni par la source                                                                                                                                              |
| `artiste_norm`   | `text`         | non      | Nom normalisé (minuscules, sans accents) — clé de dédoublonnage                                                                                                                         |
| `date`           | `date`         | non      | Date du concert                                                                                                                                                                         |
| `heure`          | `time`         | **oui**  | Heure de début (non fournie par toutes les sources)                                                                                                                                     |
| `salle`          | `text`         | non      | Nom de la salle tel que fourni par la source                                                                                                                                            |
| `salle_norm`     | `text`         | non      | Nom de salle normalisé — clé de dédoublonnage                                                                                                                                           |
| `ville`          | `text`         | **oui**  | Ville                                                                                                                                                                                   |
| `dept`           | `varchar(3)`   | **oui**  | Code département (ex. `"75"`, `"2A"`)                                                                                                                                                   |
| `prix_min`       | `numeric(8,2)` | **oui**  | Prix minimum en euros                                                                                                                                                                   |
| `prix_max`       | `numeric(8,2)` | **oui**  | Prix maximum en euros                                                                                                                                                                   |
| `url`            | `text`         | **oui**  | Lien de billetterie                                                                                                                                                                     |
| `source`         | `text`         | non      | Source d'origine : `ticketmaster`, `eventim`, `bandsintown`                                                                                                                             |
| `classification` | `text`         | **oui**  | Segment TM France en français : `musique`, `arts et théâtre`, `sports`, `film`… Non contraint (valeurs libres depuis l'API externe)                                                     |
| `genre`          | `text`         | **oui**  | Genre TM : `Rock`, `Pop`, `Jazz`… (depuis TM uniquement)                                                                                                                                |
| `disponible`     | `boolean`      | non      | `true` si `onsale` ou source Eventim (`NULL`) — `false` pour `offsale`, `cancelled`, `postponed`, `rescheduled`. Détermine l'affichage dans le chip « Indisponibles » de `/spectacles`. |
| `statut`         | `text`         | **oui**  | Statut brut TM : `onsale`, `offsale`, `cancelled`, `postponed`, `rescheduled`. `NULL` pour Eventim. Seuls `onsale` et `NULL` déclenchent des notifications.                             |
| `first_seen`     | `timestamptz`  | non      | Date de première insertion en base                                                                                                                                                      |
| `updated_at`     | `timestamptz`  | non      | Date de dernière mise à jour                                                                                                                                                            |

**Contrainte unique** : `(artiste_norm, date, salle_norm)` — empêche les doublons inter-sources.

**CHECK** : `source IN ('ticketmaster', 'eventim', 'bandsintown')`.

**Index** : `artiste_norm`, `date`, `dept`, `disponible`.

---

### `user_artistes`

Artistes suivis par utilisateur.

| Colonne             | Type          | Nullable | Description                                                           |
| ------------------- | ------------- | -------- | --------------------------------------------------------------------- |
| `user_id`           | `text`        | non      | FK → `users.id` (cascade delete)                                      |
| `artiste_normalise` | `text`        | non      | Forme normalisée — utilisée pour matcher avec `concerts.artiste_norm` |
| `artiste_affiche`   | `text`        | non      | Nom d'affichage canonique (depuis MusicBrainz)                        |
| `created_at`        | `timestamptz` | non      | Date d'ajout                                                          |

**Contrainte unique** : `(user_id, artiste_normalise)` — empêche de suivre le même artiste en double.

**Index** : `artiste_normalise`.

---

### `user_salles`

Salles suivies par utilisateur.

| Colonne       | Type   | Nullable | Description                                                       |
| ------------- | ------ | -------- | ----------------------------------------------------------------- |
| `user_id`     | `text` | non      | PK + FK → `users.id` (cascade delete)                             |
| `salle_id`    | `text` | non      | PK — identifiant interne de la salle                              |
| `tm_venue_id` | `text` | **oui**  | ID Ticketmaster — `null` si salle saisie librement ou non résolue |

**Clé primaire composite** : `(user_id, salle_id)`.

---

### `user_config`

Préférences par utilisateur. Clé primaire = `user_id` (une ligne par user).

| Colonne                   | Type          | Nullable | Défaut     | Description                                                           |
| ------------------------- | ------------- | -------- | ---------- | --------------------------------------------------------------------- |
| `user_id`                 | `text`        | non      | —          | PK + FK → `users.id` (cascade delete)                                 |
| `departements`            | `text[]`      | non      | `[]`       | Codes départements configurés                                         |
| `filtre_disponibles`      | `boolean`     | non      | `true`     | Masquer les concerts épuisés                                          |
| `frequence_notifications` | `text`        | non      | `'jamais'` | Fréquence des notifications : `jamais` \| `temps_reel` \| `quotidien` |
| `notif_artistes`          | `boolean`     | non      | `true`     | Notifier les nouveaux concerts d'artistes suivis                      |
| `notif_salles`            | `boolean`     | non      | `false`    | Notifier les nouveaux concerts dans les salles suivies                |
| `theme`                   | `text`        | non      | `'auto'`   | Préférence de thème : `auto` \| `clair` \| `sombre`. CHECK constraint |
| `updated_at`              | `timestamptz` | non      | `now()`    | Date de dernière modification                                         |

---

### `user_matches`

Index de matching concerts ↔ utilisateurs. Calculé par le worker, jamais écrit manuellement.

| Colonne      | Type          | Nullable | Description                                                                                                                                                                                                             |
| ------------ | ------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `user_id`    | `text`        | non      | FK → `users.id` (cascade delete)                                                                                                                                                                                        |
| `concert_id` | `uuid`        | non      | FK → `concerts.id` (cascade delete)                                                                                                                                                                                     |
| `notifie_le` | `timestamptz` | **oui**  | Date à laquelle la notification a été envoyée. `NULL` = non encore notifié → badge "Nouveau" affiché sur l'Accueil. Posé immédiatement pour les concerts `disponible=false` (pas de notification, mais badge supprimé). |
| `vu_le`      | `timestamptz` | **oui**  | Date à laquelle l'utilisateur a consulté ce concert (réservé pour usage futur)                                                                                                                                          |
| `masque_le`  | `timestamptz` | **oui**  | Date à laquelle l'utilisateur a masqué ce concert depuis l'Accueil (`NULL` = visible)                                                                                                                                   |

**Contrainte unique** : `(user_id, concert_id)`.

**Index** :

- `idx_user_matches_user` sur `user_id` — requêtes de listing
- `idx_user_matches_non_vus` sur `(user_id) WHERE vu_le IS NULL` — index partiel pour les nouveaux concerts non lus

---

### `fetch_jobs`

Historique et état des jobs BullMQ. Lu par `/admin`.

| Colonne       | Type          | Nullable | Description                                         |
| ------------- | ------------- | -------- | --------------------------------------------------- |
| `id`          | `uuid`        | non      | Clé primaire                                        |
| `type`        | `text`        | non      | Type de job (`fetch:artiste`, `fetch:region`, etc.) |
| `params`      | `jsonb`       | non      | Paramètres du job                                   |
| `status`      | `text`        | non      | `pending` \| `running` \| `done` \| `error`         |
| `last_run`    | `timestamptz` | **oui**  | Dernière exécution                                  |
| `next_run`    | `timestamptz` | **oui**  | Prochaine exécution planifiée                       |
| `duration_ms` | `integer`     | **oui**  | Durée de la dernière exécution en ms                |
| `error`       | `text`        | **oui**  | Message d'erreur si `status = error`                |
| `created_at`  | `timestamptz` | non      | Date de création                                    |

**CHECK** : `status IN ('pending', 'running', 'done', 'error')`.

**Index** : `next_run`, `status`.

---

### `push_abonnements`

Abonnements Web Push des utilisateurs. Un utilisateur peut avoir plusieurs abonnements (multi-appareils).

| Colonne    | Type          | Nullable | Description                               |
| ---------- | ------------- | -------- | ----------------------------------------- |
| `id`       | `uuid`        | non      | Clé primaire, générée aléatoirement       |
| `user_id`  | `text`        | non      | FK → `users.id` (cascade delete)          |
| `endpoint` | `text`        | non      | URL du push service propre à l'appareil   |
| `p256dh`   | `text`        | non      | Clé publique ECDH de l'abonnement         |
| `auth`     | `text`        | non      | Secret d'authentification de l'abonnement |
| `cree_le`  | `timestamptz` | non      | Date d'abonnement                         |

**Contrainte unique** : `(user_id, endpoint)`.

**Index** : `user_id`.

---

### `app_config`

Configuration applicative chiffrée. Modifiable par l'admin depuis `/admin`. Prend le dessus sur les variables d'environnement correspondantes.

| Colonne           | Type          | Nullable | Description                                            |
| ----------------- | ------------- | -------- | ------------------------------------------------------ |
| `cle`             | `text`        | non      | Clé de configuration — PK (ex. `TICKETMASTER_API_KEY`) |
| `valeur_chiffree` | `text`        | non      | Valeur chiffrée AES-256-GCM en base64                  |
| `mis_a_jour_le`   | `timestamptz` | non      | Horodatage de la dernière modification                 |

**Chiffrement** : AES-256-GCM. Clé de 32 bytes dérivée de `BETTER_AUTH_SECRET` via `scryptSync` (salt fixe `strapontin-app-config`). Si `BETTER_AUTH_SECRET` change, les valeurs en base sont illisibles — ne pas changer ce secret en production sans vider la table.

**Clés gérées** : `TICKETMASTER_API_KEY`, `RESEND_API_KEY`, `CONTACT_EMAIL`, `PUBLIC_BASE_URL`.

**Lecture** :

- Web : `apps/web/src/lib/server/config.ts` → `lireConfig(cle)`
- Worker : `apps/worker/src/config.ts` → `lireConfig(cle)` avec cache mémoire TTL 5 min

---

## Tables Better Auth (gérées par la lib)

Ne pas modifier manuellement. Créées et maintenues par Better-Auth.

### `users`

| Colonne                   | Type          | Nullable | Description                                           |
| ------------------------- | ------------- | -------- | ----------------------------------------------------- |
| `id`                      | `text`        | non      | PK — ID généré par Better Auth (pas UUID)             |
| `name`                    | `text`        | non      | Nom affiché                                           |
| `email`                   | `text`        | non      | Email unique (contact/récupération, pas login)        |
| `email_verified`          | `boolean`     | non      | `false` par défaut                                    |
| `image`                   | `text`        | **oui**  | URL avatar (non utilisé)                              |
| `role`                    | `text`        | non      | `user` \| `admin` — défaut `user`                     |
| `username`                | `text`        | **oui**  | Identifiant de connexion unique (minuscules)          |
| `display_username`        | `text`        | **oui**  | Identifiant pour l'affichage                          |
| `must_change_credentials` | `boolean`     | non      | `true` à la création par l'admin — flag premier login |
| `created_at`              | `timestamptz` | non      | —                                                     |
| `updated_at`              | `timestamptz` | non      | —                                                     |

**CHECK** : `role IN ('user', 'admin')`.

### `sessions`

| Colonne      | Type          | Nullable | Description                      |
| ------------ | ------------- | -------- | -------------------------------- |
| `id`         | `text`        | non      | PK                               |
| `expires_at` | `timestamptz` | non      | Expiration de la session         |
| `token`      | `text`        | non      | Token de session unique          |
| `ip_address` | `text`        | **oui**  | IP du client                     |
| `user_agent` | `text`        | **oui**  | User-Agent du client             |
| `user_id`    | `text`        | non      | FK → `users.id` (cascade delete) |
| `created_at` | `timestamptz` | non      | —                                |
| `updated_at` | `timestamptz` | non      | —                                |

### `accounts`

Stocke les credentials (hash du mot de passe dans la colonne `password`).

| Colonne notable | Description                                 |
| --------------- | ------------------------------------------- |
| `provider_id`   | `credential` pour email/password            |
| `password`      | Hash du mot de passe (géré par Better Auth) |
| `user_id`       | FK → `users.id` (cascade delete)            |

### `verifications`

Tokens éphémères pour la vérification email et le reset de mot de passe.

| Colonne      | Description                |
| ------------ | -------------------------- |
| `identifier` | Email ou identifiant cible |
| `value`      | Token hashé                |
| `expires_at` | Expiration                 |
