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

Worker (notifier:digest)
  → envoyerPushDigest()   →     web-push                →      Chrome/Firefox Push Service
                                (VAPID auth)                   → notification appareil
```

## Clés VAPID

Générées depuis l'IHM admin : `/admin` → section Configuration → bouton **Générer** sur la ligne `VAPID_PUBLIC_KEY`. Les deux clés (publique + privée) sont créées et enregistrées en un clic.

Alternative (ligne de commande) :

```bash
node scripts/generer-vapid.mjs
# → VAPID_PUBLIC_KEY  = ...
# → VAPID_PRIVATE_KEY = ...
# Coller les valeurs dans /admin → Configuration
```

Les deux clés sont stockées dans `app_config` (chiffrées AES-256-GCM).

**Ne jamais changer les clés VAPID sans supprimer tous les abonnements existants** — les anciennes clés sont intégrées dans les endpoints des push services et les anciens abonnements deviendront invalides (codes 404/410 retournés par le push service, nettoyés automatiquement lors du prochain envoi).

## Schéma DB

Table `push_abonnements` (migration `0005_rainy_christian_walker.sql`) :

| Colonne    | Type          | Description                               |
| ---------- | ------------- | ----------------------------------------- |
| `id`       | `uuid`        | Clé primaire                              |
| `user_id`  | `text`        | FK → `users.id` (cascade delete)          |
| `endpoint` | `text`        | URL du push service (propre à l'appareil) |
| `p256dh`   | `text`        | Clé publique ECDH de l'abonnement         |
| `auth`     | `text`        | Secret d'authentification de l'abonnement |
| `cree_le`  | `timestamptz` | Date d'abonnement                         |

**Contrainte unique** : `(user_id, endpoint)` — un seul abonnement par couple user/appareil.

## Routes API

| Route       | Méthode  | Auth requise | Description                                                                                                                                                                                                |
| ----------- | -------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/api/push` | `GET`    | Non          | Retourne `{ disponible, clePublique }` — si VAPID non configuré, `disponible: false`. Intentionnellement public : le service worker doit récupérer la clé VAPID avant toute session.                       |
| `/api/push` | `POST`   | Oui          | Enregistre `{ endpoint, keys: { p256dh, auth } }` dans `push_abonnements`. Cap : 10 abonnements par utilisateur (HTTP 429 au-delà). Validation : `endpoint` ≤ 2 048 chars, `p256dh` et `auth` ≤ 256 chars. |
| `/api/push` | `DELETE` | Oui          | Supprime l'abonnement par `endpoint` pour l'utilisateur connecté                                                                                                                                           |

## Service Worker

Fichier : `apps/web/src/service-worker.ts` (détecté automatiquement par SvelteKit).

Événements gérés :

- `install` : mise en cache des assets statiques
- `activate` : suppression des anciens caches
- `fetch` : retour depuis le cache si disponible, sinon réseau
- `push` : affiche la notification (titre, corps, icône) depuis le payload JSON
- `notificationclick` : ferme la notification et ouvre l'URL du payload — `/spectacles?artiste=<nom>` pour une notification à 1 concert, `/spectacles` pour les notifications multi-concerts

## Envoi (worker)

Fichier : `apps/worker/src/push.ts` → `envoyerPushDigest(userId, concerts[])`

- Lit les clés VAPID depuis `app_config` (cache mémoire 5 min)
- Récupère tous les `push_abonnements` du user
- Envoie une notification via `web-push` pour chaque abonnement
- En cas de code 404 ou 410 (abonnement révoqué) → supprime automatiquement l'abonnement de la DB
- Appelée depuis `persister.ts` → `envoyerDigestPourUser()` en parallèle de l'email
- Seuls les concerts avec `statut = 'onsale'` ou `NULL` (Eventim) déclenchent une notification — `offsale`, `cancelled`, `postponed`, `rescheduled` sont exclus

## UI (/parametres)

Section "Notifications push" affichée uniquement si `'serviceWorker' in navigator && 'PushManager' in window` (détection côté client).

États :

1. **VAPID non configuré** → section masquée (`pushSupporte = false`)
2. **Permission refusée** → message explicatif (modifier dans les paramètres du navigateur)
3. **Non abonné** → bouton "Activer les notifications push"
4. **Abonné** → message de confirmation + bouton "Désactiver"

## Gestion des erreurs

| Code HTTP push service | Action                                   |
| ---------------------- | ---------------------------------------- |
| 404 / 410              | Abonnement révoqué → suppression auto DB |
| Autre erreur           | `logger.warn` — aucun effet sur DB       |

## Mise en place initiale

1. Aller dans `/admin` → Configuration
2. Cliquer sur **Générer** sur la ligne `VAPID_PUBLIC_KEY` — les deux clés sont créées et enregistrées automatiquement
3. L'activation push est désormais disponible dans `/parametres` pour les utilisateurs
