# Notifications push (Web Push)

## Vue d'ensemble

Notifications push natives via l'API Web Push. Complément opt-in aux notifications email — l'utilisateur reçoit une alerte sur son appareil en même temps que le digest email.

Requiert HTTPS en production. Ne fonctionne pas en développement local (sauf HTTPS local ou Chrome avec flag).

## Architecture

```
Navigateur                      Serveur                        Push Service
─────────                       ────────                       ─────────────
/parametres                     /api/push (POST)
  → subscribe()           →     → push_abonnements (DB)
  → envoie endpoint/keys

Worker (NotifierDigestJob / WorkerService)
  → NotificationDigestService →   web-push (bibliothèque Java) → Chrome/Firefox Push Service
    (méthode privée envoyerPush)  (VAPID auth)                   → notification appareil
```

## Clés VAPID

Générées depuis l'IHM admin : `/admin` → section Configuration → bouton **Générer** sur la ligne `VAPID_PUBLIC_KEY`. Les deux clés (publique + privée) sont créées et enregistrées en un clic.

Les deux clés sont stockées dans `app_config` (chiffrées AES-256-GCM).

**Ne jamais changer les clés VAPID sans supprimer tous les abonnements existants** — les anciennes clés sont intégrées dans les endpoints des push services et les anciens abonnements deviendront invalides (codes 404/410 retournés par le push service, nettoyés automatiquement lors du prochain envoi).

## Schéma DB

Table `push_abonnements` (migration `V1__schema_complet.sql`) :

| Colonne    | Type          | Description                               |
| ---------- | ------------- | ----------------------------------------- |
| `id`       | `uuid`        | Clé primaire                              |
| `user_id`  | `text`        | FK → `users.id` (cascade delete)          |
| `endpoint` | `text`        | URL du push service (propre à l'appareil) |
| `p256dh`   | `text`        | Clé publique ECDH de l'abonnement         |
| `auth`     | `text`        | Secret d'authentification de l'abonnement |
| `cree_le`  | `timestamptz` | Date d'abonnement                         |

**Contrainte unique** : `(user_id, endpoint)`.

## Routes API

| Route              | Méthode  | Auth requise | Description                                                                                                                                                                                                                                                                                                  |
| ------------------ | -------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/api/push`        | `GET`    | Non          | Retourne `{ disponible, clePublique }` — si VAPID non configuré, `disponible: false`. Intentionnellement public : le service worker doit récupérer la clé VAPID avant toute session.                                                                                                                         |
| `/api/push`        | `POST`   | Oui          | Enregistre `{ endpoint, keys: { p256dh, auth } }` dans `push_abonnements`. Cap : 10 abonnements par utilisateur (HTTP 429 au-delà). Validation : `endpoint` ≤ 2 048 chars, `p256dh` et `auth` ≤ 256 chars.                                                                                                   |
| `/api/push`        | `DELETE` | Oui          | Supprime l'abonnement par `endpoint` pour l'utilisateur connecté.                                                                                                                                                                                                                                            |
| `/api/push/tester` | `POST`   | Oui          | Envoie une notification de test (cas d'usage #43, bouton "Envoyer une notification de test" dans `/parametres`). Corps optionnel `{ endpoint }` : cible précisément l'abonnement de l'appareil demandeur (v2.6.4, #826) si fourni, sinon repli sur l'abonnement le plus récent (`ORDER BY id DESC LIMIT 1`). |

**Classe** : `fr.strapontin.web.push.PushController` + `fr.strapontin.web.push.NotificationPushService`

**Cap 10 abonnements (v2.6.4, #827)** : `PushService.abonner` isole le COUNT+INSERT dans une transaction `SERIALIZABLE` avec retry (pattern d'auto-injection par setter, comme `AdminService`) — sans cela, deux abonnements concurrents pouvaient tous deux lire un compte sous le cap avant qu'aucun `INSERT` ne soit committé, dépassant la limite documentée comme dure.

**Garde fréquence "Jamais" (v2.6.4, #825)** : le bouton "Activer les notifications push" (`ParametresNotifications.vue`) est désactivé tant que la fréquence de notification (email) est sur "Jamais" — activer le push sans fréquence configurée ne déclencherait jamais d'envoi côté worker, sans indication à l'utilisateur.

## Service Worker

Fichier : `java/web/src/main/resources/static/sw.js` — servi à `/sw.js`.

Événements gérés :

- `install` : mise en cache des assets statiques
- `activate` : suppression des anciens caches
- `fetch` : network-first pour `/css/**`, `/js/**`, `/assets/**` (bundles Vite hashés) ; stale-while-revalidate pour images et icônes ; NavigationPreload + timeout 6 s pour les navigations, avec page offline inlinée en fallback
- `push` : affiche la notification depuis le payload JSON. Options :
  - `tag: "strapontin-concerts"` — coalesce les notifications (la suivante remplace la précédente plutôt que de s'empiler)
  - `renotify: true` si `count > 0` — réémet le son/vibration malgré le remplacement par tag
  - `actions: [{ action: "voir", title: "Voir les concerts" }]` — bouton d'action dans la notification (Chrome/Edge)
  - `setAppBadge(count)` si le payload contient `count`
- `notificationclick` : ferme la notification, puis :
  - Si `event.action === "voir"` → navigue vers `/spectacles`
  - Sinon → navigue vers l'URL du payload (`data.url`)
  - `clearAppBadge()` effacé à chaque clic (badge OS de l'app)
  - Dans les deux cas : focus sur un onglet existant + `postMessage { type: "nav-ancre", url }`, ou `openWindow` si aucun onglet. `App.vue` gère `nav-ancre` via `router.push(url)`, ce qui déclenche le `watch` de `route.query` dans `AccueilPage` pour le scroll. URL du payload : `/?ancre=artiste-<norm>` (1 concert d'artiste), `/spectacles?source=salles` (1 concert de salle), `/?nouveau=true` (multi-concerts).

## Envoi (worker)

**Classe** : `fr.strapontin.worker.NotificationDigestService` → méthode privée `envoyerPush(userId, concerts)` — même classe que celle qui gère l'email (`envoyerEmail`), pas une classe séparée dédiée au push.

- Lit les clés VAPID depuis `app_config` via `ConfigServiceWorker`
- Récupère tous les `push_abonnements` du user
- Envoie une notification via la bibliothèque `web-push` Java pour chaque abonnement
- En cas de code 404 ou 410 (abonnement révoqué) → supprime automatiquement l'abonnement de la DB
- Appelée séquentiellement (après `envoyerEmail`, pas en parallèle) depuis `envoyerDigest`, elle-même appelée par `executerDigest` — voir [Notifications-email](Notifications-email.md)

> **Prérequis Bouncy Castle** : `web-push` appelle `KeyFactory.getInstance("EC", "BC")` et requiert que Bouncy Castle soit enregistré comme provider JCA au démarrage. Sans cela, chaque envoi échoue avec `NoSuchProviderException: no such provider: BC` même si `bcprov-jdk18on` est sur le classpath. L'enregistrement se fait dans `WorkerApplication.main()` avant `SpringApplication.run()` : `Security.addProvider(new BouncyCastleProvider())`.

## UI (/parametres)

### Grille Email / Push

Depuis v2.1.3, la section "Concerts à notifier" affiche une grille 3 colonnes :

```
                  Email   Push
Artistes suivis   [ x ]   [ x ]
Salles suivies    [ x ]   [ x ]
```

Les cases Email sont désactivées si Resend n'est pas configuré. Les cases Push sont toujours accessibles mais sans effet si la fréquence est sur "Jamais".

### Section push

Section "Notifications push" affichée uniquement si `'serviceWorker' in navigator && 'PushManager' in window` (détection côté client via JS).

États :

1. **VAPID non configuré** → section masquée
2. **Permission refusée** → message explicatif
3. **Non abonné** → bouton "Activer les notifications push"
4. **Abonné** → message de confirmation + bouton "Désactiver"

### Cookie `push_opt_in` (consentement explicite)

`app.js` ne s'abonne automatiquement au push que si le cookie `push_opt_in=1` est présent (consentement explicite, RGPD). Ce cookie est posé lors du premier abonnement volontaire :

- **Abonnement** (bouton "Activer") → pose `push_opt_in=1` (1 an) + POST `/api/push`
- **Désabonnement** (bouton "Désactiver") → supprime `push_opt_in` + DELETE `/api/push`
- `app.js` skip l'auto-abonnement si `push_opt_in` est absent

**Périmètre push indépendant de l'email (v2.1.3+)** : les colonnes `notif_artistes_push` et `notif_salles_push` contrôlent indépendamment quels types de concerts sont inclus dans le push, séparément des colonnes email (`notif_artistes` / `notif_salles`). On peut par exemple recevoir les salles uniquement par push et les artistes uniquement par email.

**Lien avec la fréquence** : le push suit la même fréquence que l'email (`frequence_notifications`). Si `frequence_notifications = jamais`, le push ne se déclenche jamais. Le bouton d'activation est désactivé dans l'UI tant que la fréquence est sur "Jamais".

## Gestion des erreurs

| Code HTTP push service        | Action                                                                       |
| ----------------------------- | ---------------------------------------------------------------------------- |
| 2xx                           | Envoi compté comme réussi                                                    |
| 404 / 410                     | Abonnement révoqué → suppression auto DB                                     |
| Autre erreur (400, 429, 5xx…) | Log `warn` — aucun effet sur DB, **pas** compté comme un envoi réussi (#795) |

## Mise en place initiale

1. Aller dans `/admin` → Configuration → section **Clés VAPID (Push)**
2. Cliquer sur **Régénérer** — les deux clés (publique + privée) sont générées et enregistrées en un clic
3. L'activation push est désormais disponible dans `/parametres` pour les utilisateurs

> **Note technique** : la génération utilise `ECGenParameterSpec("secp256r1")` (nom SEC canonique). L'alias OpenSSL `prime256v1` n'est pas reconnu par Temurin 25.
