# Notifications email

## Stack

- **Service** : [Resend](https://resend.com) — API REST, SDK TypeScript officiel
- **Domaine d'envoi** : `strapontin.kwaite.fr` (validé dans Resend, enregistrements DNS SPF/DKIM/DMARC ajoutés chez OVH)
- **Expéditeur** : `noreply@strapontin.kwaite.fr`
- **Reply-to** : `admin@strapontin.kwaite.fr`
- **Clé API** : `RESEND_API_KEY` — stockée dans `app_config` (chiffrée AES-256-GCM), configurable depuis `/admin`. Si absente, tous les envois sont désactivés silencieusement — aucune erreur fatale.

## Types d'emails

### 1. Email d'invitation (admin → nouvel utilisateur)

Déclenché automatiquement lors de la création d'un compte depuis `/admin`.

Contenu :

- Lien de création de mot de passe (token Better-Auth, valable 1 heure)
- Identifiant temporaire mentionné pour la connexion post-reset
- Rappel de changement d'identifiant à la première connexion

L'affichage des identifiants à l'écran est conservé en filet de sécurité. Si `PUBLIC_BASE_URL` est absent, l'email n'est pas envoyé mais le compte est créé.

Tous les emails incluent un champ `text:` (version texte brut) pour la délivrabilité.

**Fonctionnement** : `admin/+page.server.ts:creerCompte` appelle `auth.api.requestPasswordReset` → `sendResetPassword` dans `auth.ts` détecte `must_change_credentials=true` → appelle `envoyerInvitation` avec le lien plutôt que `envoyerResetMotDePasse`.

**Fichier** : `apps/web/src/lib/server/email.ts` → `envoyerInvitation()`

### 2. Reset de mot de passe

Déclenché par Better-Auth lors d'une demande sur `/forgot-password`.

Contenu :

- Lien tokenisé vers `/reset-password?token=...` (valable 1 heure)
- Version texte brut incluse

**Fichier** : `apps/web/src/lib/server/email.ts` → `envoyerResetMotDePasse()`  
Configuré dans `auth.ts` via `emailAndPassword.sendResetPassword` (détecte `must_change_credentials` pour router vers invitation ou reset classique).

### 3. Digest concerts (nouveaux matches)

Notifie l'utilisateur quand de nouveaux concerts correspondent à ses préférences (artistes ou salles suivis). Opt-in — désactivé par défaut.

**Fréquence choisie par l'utilisateur** dans Paramètres → Notifications :

| Valeur `frequence_notifications` | Comportement                                                |
| -------------------------------- | ----------------------------------------------------------- |
| `jamais` (défaut)                | Aucun email                                                 |
| `temps_reel`                     | Envoi après chaque recalcul des matches (toutes les 2h max) |
| `quotidien`                      | Digest regroupé, envoyé chaque matin à 8h                   |

Contenu du digest : liste des concerts (artiste, date, salle, lien billets si disponible).

**Types inclus** (choix dans Paramètres → Notifications, visibles uniquement si fréquence ≠ `jamais`) :

| Colonne `user_config` | Défaut  | Description                                  |
| --------------------- | ------- | -------------------------------------------- |
| `notif_artistes`      | `true`  | Inclure les concerts des artistes suivis     |
| `notif_salles`        | `false` | Inclure les concerts dans les salles suivies |

La sélection est une union (OR) : un concert correspondant à l'un ou l'autre des critères activés est inclus. Si les deux sont décochés, aucun email n'est envoyé même si la fréquence est activée.

**Fichier** : `apps/worker/src/email.ts` → `envoyerDigestConcerts()`  
**Orchestration** :

- Mode `temps_reel` : `apps/worker/src/persister.ts` → `notifierUsersTempsReel()` appelée après `recalculerMatches()`
- Mode `quotidien` : job BullMQ `notifier:digest` planifié à 8h dans `cron.ts` → `notifierUsersQuotidien()`
- Filtrage des matches : `envoyerDigestPourUser()` joint `concerts` sur `artiste_norm` (si `notif_artistes`) ou `salle_norm` (si `notif_salles`) pour ne sélectionner que les concerts du type voulu

La colonne `user_matches.notifie_le` (timestamp nullable) trace le dernier envoi par concert. Un match sans `notifie_le` est "non notifié" — seuls ces concerts sont inclus dans le digest. Le marquage n'est effectué que si au moins un canal (email ou push) a réussi (`emailOk || pushOk`) ; en cas d'échec total, le match reste "non notifié" et sera retentté au prochain cycle.

## Garde RESEND_API_KEY

`RESEND_API_KEY` est lue en lazy depuis `app_config` (cache mémoire 5 min, comme les clés VAPID). Si absente ou vide, `envoyerDigestConcerts()` logue un warning et retourne `false`. L'application fonctionne normalement sans clé (invitation affichée à l'écran, reset MDP sans email).

**Comportement UI** : `resendDisponible` (booléen exporté depuis `email.ts`) est transmis aux pages `/parametres` et `/aide` via leur `load`. Si absent :

- `/parametres` → section Notifications affiche un message informatif à la place des options de fréquence
- `/aide` → section "Signaler un problème" affiche un lien `mailto:` à la place du formulaire

## Schéma DB

Colonnes dans `user_config` :

Migration `0002_notif-preferences.sql` :

```sql
ALTER TABLE "user_config" ADD COLUMN "notif_artistes" boolean NOT NULL DEFAULT true;
ALTER TABLE "user_config" ADD COLUMN "notif_salles" boolean NOT NULL DEFAULT false;
```

Colonne `frequence_notifications` dans `user_config` (migration `0001_frequence_notifications.sql`) :

```sql
ALTER TABLE "user_config" ADD COLUMN "frequence_notifications" text NOT NULL DEFAULT 'jamais';
ALTER TABLE "user_config" ADD CONSTRAINT "chk_frequence_notifications"
  CHECK ("frequence_notifications" IN ('jamais', 'temps_reel', 'quotidien'));
```

Ancienne colonne `notifications_email` (boolean) supprimée — les users ayant `notifications_email = true` sont migrés vers `'temps_reel'`.

## Jobs BullMQ

| Job ID               | Type              | Déclenchement                               |
| -------------------- | ----------------- | ------------------------------------------- |
| `digest__YYYY-MM-DD` | `notifier:digest` | Cron 8h quotidien (planifié dans `cron.ts`) |

Le job `notifier:digest` est idempotent via jobId fixe journalier.

## Configuration Resend (une seule fois)

1. Créer un compte sur [resend.com](https://resend.com)
2. Ajouter le domaine `strapontin.kwaite.fr` → Resend génère les enregistrements DNS à ajouter chez OVH
3. Vérifier le domaine (SPF + DKIM)
4. Générer une API key → la saisir dans `/admin` → Configuration → `RESEND_API_KEY` (stockée dans `app_config`, pas dans `.env`)

## Formulaire de signalement (/aide)

Quatrième usage de Resend : le formulaire "Signaler un problème" dans `/aide` permet à un utilisateur authentifié d'envoyer un message à l'admin (bug, amélioration, question).

**Fichier** : `apps/web/src/lib/server/email.ts` → `envoyerSignalement()`  
**Action** : `apps/web/src/routes/(app)/aide/+page.server.ts` → `signalerBug`

Champs validés côté serveur : `type` (bug / suggestion / question), `message` (non vide, max 2000 chars). L'email de l'expéditeur est récupéré depuis la session — pas de champ libre. L'email est envoyé à `admin@strapontin.kwaite.fr` (hardcodé dans `REPLY_TO` de `email.ts`, sera configurable via #143).
