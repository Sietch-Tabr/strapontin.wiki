# Notifications email

## Stack

- **Service** : [Resend](https://resend.com) — API REST
- **Domaine d'envoi** : `strapontin.kwaite.fr` (validé dans Resend, enregistrements DNS SPF/DKIM/DMARC ajoutés chez OVH)
- **Expéditeur** : `noreply@strapontin.kwaite.fr`
- **Clé API** : `RESEND_API_KEY` — stockée dans `app_config` (chiffrée AES-256-GCM), configurable depuis `/admin`. Si absente, tous les envois sont désactivés silencieusement — aucune erreur fatale.

## Types d'emails

### 1. Email d'invitation (admin → nouvel utilisateur)

Déclenché automatiquement lors de la création d'un compte depuis `/admin`.

Contenu :

- Bouton "Créer mon compte →" — lien vers `/reset-password?token=...` (token invite, valable 7 jours ; le corps texte brut de repli affirmait à tort "24 heures" jusqu'à v2.6.4, #833 — copié par erreur depuis le gabarit de confirmation de changement d'email, qui lui est réellement à 24h)
- La page détecte le type de token et affiche un formulaire identifiant + mot de passe

Si `PUBLIC_BASE_URL` est absent, l'email n'est pas envoyé mais le compte est créé et le lien est affiché dans `/admin`.

**Classe** : `fr.strapontin.web.email.EmailService` → `envoyerInvitation(email, lienReset)`  
**Déclencheur** : `AdminService.creerUtilisateur()` → génère token invite → `envoyerInvitation()`

### 2. Reset de mot de passe

Déclenché par une demande sur `/forgot-password` ou depuis `/admin` (réinitialisation admin).

Contenu :

- Lien tokenisé vers `/reset-password?token=...` (valable 1 heure)

**Classe** : `fr.strapontin.web.email.EmailService` → `envoyerResetMotDePasse()`

### 3. Suppression de compte

Notifie l'utilisateur supprimé que son compte Strapontin a été effacé par un admin.

Contenu : message informatif, pas de lien d'action (le compte n'existe plus).

**Classe** : `fr.strapontin.web.email.EmailService` → `envoyerSuppressionCompte(email)`  
**Déclencheur** : `AdminService.supprimerUtilisateur()` — récupère l'email avant le `DELETE`, puis appelle `envoyerSuppressionCompte()`. Si `RESEND_API_KEY` est absent, l'envoi est silencieusement ignoré.

### 4. Promotion administrateur

Notifie un utilisateur qu'il a été promu au rôle administrateur par un admin.

Contenu : message informatif, bouton "Accéder à l'administration →".

**Classe** : `fr.strapontin.web.email.EmailService` → `envoyerPromotionAdmin(email)`  
**Déclencheur** : `AdminService.modifierUtilisateur()` — si le nouveau rôle est `admin`, envoie l'email après le UPDATE. Si `RESEND_API_KEY` est absent, l'envoi est silencieusement ignoré.

### 5. Préavis de révocation administrateur

Notifie un administrateur que son accès va être révoqué dans 7 jours.

Contenu : date effective de révocation, message d'information.

**Classe** : `fr.strapontin.web.email.EmailService` → `envoyerPreavisRevocationAdmin(email, dateEffective)`  
**Déclencheur** : `AdminService.initierRevocationAdmin()` — envoyé au moment de l'initiation de la révocation différée. Si `RESEND_API_KEY` est absent, l'envoi est silencieusement ignoré.

### 6. Digest concerts (nouveaux matches)

Notifie l'utilisateur quand de nouveaux concerts correspondent à ses préférences. Opt-in — désactivé par défaut.

**Fréquence choisie par l'utilisateur** dans Paramètres → Notifications :

| Valeur `frequence_notifications` | Comportement                                                                                                                               |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `jamais` (défaut)                | Aucun email                                                                                                                                |
| `temps_reel`                     | Envoi après chaque cycle de fetch/recalcul — cron adaptatif (11 cycles/jour, intervalle jusqu'à ~4h la nuit), pas un intervalle fixe de 2h |
| `quotidien`                      | Digest regroupé, envoyé chaque matin à 8h                                                                                                  |

Contenu du digest : liste des concerts (artiste, date, salle, lien billets si disponible).

**Types inclus — email** (choix dans Paramètres → Notifications) :

| Colonne `user_config` | Défaut  | Description                                              |
| --------------------- | ------- | -------------------------------------------------------- |
| `notif_artistes`      | `true`  | Inclure dans l'**email** les concerts d'artistes suivis  |
| `notif_salles`        | `false` | Inclure dans l'**email** les concerts des salles suivies |

**Types inclus — push** (indépendants de l'email depuis v2.1.3) :

| Colonne `user_config` | Défaut | Description                                              |
| --------------------- | ------ | -------------------------------------------------------- |
| `notif_artistes_push` | `true` | Inclure dans le **push** les concerts d'artistes suivis  |
| `notif_salles_push`   | `true` | Inclure dans le **push** les concerts des salles suivies |

La sélection est une union (OR) par canal : un concert correspondant à l'un ou l'autre des critères activés du canal est inclus. Email et push peuvent donc avoir des périmètres différents.

> Si la fréquence est non nulle, au moins un canal (email ou push) doit avoir au moins un type coché — l'UI et le serveur rejettent la combinaison "fréquence active + aucun type sur aucun canal".

**Classe** : `fr.strapontin.worker.NotificationDigestService` → `executerDigest(frequence)` (méthodes privées `envoyerEmail`/`envoyerPush` — pas de classe `EmailService`/`PushService` séparée côté worker).
**Orchestration** :

- Mode `temps_reel` : `WorkerService` enchaîne `notificationDigestService.executerDigest("temps_reel")` en dernière étape de **quatre** types de jobs distincts — `executerFetchArtistesBatch`, `executerFetchRegion`, `executerFetchSallesAll` (chacun après son propre `recalculerMatchesService.recalculerMatches(null)`), et `executerRecalculerMatches` — pas seulement après un recalcul de matchs isolé.
- Mode `quotidien` : `NotifierDigestJob` (Quartz, planifié à 8h dans `Planificateur`) → `notificationDigestService.executerDigest("quotidien")`

La colonne `user_matches.notification_envoyee_le` (timestamp nullable) trace le dernier envoi par concert. Un match sans `notification_envoyee_le` est "non notifié" — seuls ces concerts sont inclus dans le digest. Le marquage est effectué **séparément par canal réellement délivré** (#791) : si l'utilisateur a l'email pour les artistes et le push pour les salles, et que seul l'un des deux canaux réussit, seuls les concerts de ce canal sont marqués notifiés — les concerts du canal en échec restent "non notifiés" et seront retentés au prochain cycle.

> **Distinct de `vu_le`** : `notification_envoyee_le` concerne uniquement l'envoi externe (email/push). La colonne `vu_le` indique si l'utilisateur a visité l'app depuis la découverte du concert et pilote le badge de navigation.

```mermaid
sequenceDiagram
    participant Quartz
    participant WorkerService
    participant NotifierDigestJob
    participant RecalculerMatchesService
    participant NotificationDigestService

    Note over Quartz: Cron adaptatif (11 cycles/jour)
    Quartz->>WorkerService: fetch:artistes:batch / fetch:region / fetch:salles:all / recalculer:matches
    WorkerService->>RecalculerMatchesService: recalcule les matches
    WorkerService->>NotificationDigestService: executerDigest("temps_reel")
    NotificationDigestService->>NotificationDigestService: envoyerEmail() / envoyerPush() par utilisateur

    Note over Quartz: Cron 8h quotidien
    Quartz->>NotifierDigestJob: exécute
    NotifierDigestJob->>NotificationDigestService: executerDigest("quotidien")
```

## Garde RESEND_API_KEY

Lue en lazy depuis `app_config` (cache mémoire dans `ConfigService`). Si absente ou vide, `envoyerDigestConcerts()` logue un warning et retourne `false`. L'application fonctionne normalement sans clé.

**Comportement UI** : `resendDisponible` est transmis aux pages `/parametres` et `/aide` via leurs contrôleurs. Si absent :

- `/parametres` → section Notifications affiche un message informatif
- `/aide` → section "Signaler un problème" affiche un lien `mailto:` à la place du formulaire

## Garde-fou quota Resend jour/mois (ticket #981, v2.7.2)

Le tier gratuit Resend impose deux limites indépendantes : **100 emails/jour** et **3000/mois**. L'API Resend n'expose aucun endpoint de lecture du solde restant (seul un header `ratelimit-remaining` existe, pour le rate-limit par seconde — pas pour le quota jour/mois) ; le dépassement se traduit uniquement par un `429 daily_quota_exceeded`/`monthly_quota_exceeded`, après coup. Suite à l'incident du 15/07/2026 (#907 ci-dessus, quota journalier épuisé en 14 minutes par une boucle de bounces sans garde-fou local), un compteur applicatif bloque désormais les envois **avant** l'appel réseau Resend.

**Compteur partagé** : `core.CompteurEnvoisResend` (record, rollover jour/mois indépendants en UTC), persisté en clair (non chiffré) dans `app_config` sous la clé `RESEND_QUOTA_JSON` — même pattern que `TM_QUOTA_JSON`/`GestionQuotaTM` (worker). Les deux JVM (web et worker) partagent le même compte Resend et donc le même compteur :

- **Web** : `web.email.GestionQuotaResend` (JdbcTemplate). `EmailSender.envoyer()` — choke-point unique des emails transactionnels (`EmailService`) et alertes système (`EmailAlerteService`), 17 points d'appel au total — appelle `reserverEnvoi()` en tout début de méthode ; si le quota jour ou mois est atteint, log `warn` et retour silencieux (même comportement que l'absence de `RESEND_API_KEY`, aucune exception).
- **Worker** : `worker.quota.GestionQuotaResendWorker` (NamedParameterJdbcTemplate — `ConfigServiceWorker` étant explicitement en lecture seule, ce contournement SQL brut est nécessaire, comme pour `GestionQuotaTM`). `NotificationDigestService.envoyerEmail()` appelle `reserverEnvoi()` avant `fabriqueResend.creer(...)` ; si bloqué, retourne `false` — le canal email est simplement compté comme non délivré ce cycle (`notification_envoyee_le` non marquée), retenté au cycle suivant (comportement de retry déjà existant). Sur blocage, insertion directe d'un `logs_admin` niveau `error` (capté par `AlerteLogsAdminService` existant, pas de nouveau canal d'alerte).

**Alerte de seuil (80%)** : portée exclusivement côté web, `web.email.AlerteQuotaResendService` (`@Scheduled` toutes les 15 min, même pattern que `AlerteLogsAdminService`) — lit le compteur partagé (donc voit aussi la consommation côté worker), envoie via `EmailAlerteService.envoyerAlerteQuotaResend` à `obtenirDestinataireAlerte()` si le seuil est franchi et pas encore signalé pour la fenêtre jour/mois courante (`alerteJourEnvoyee`/`alerteMoisEnvoyee`, remis à `false` au rollover — throttle "déjà signalé cette fenêtre", pas une durée fixe).

**Risques assumés** (proportionnalité, projet mono-instance) : race condition read-increment-write non atomique entre les deux JVM (sous-comptage possible, jamais de sur-blocage dangereux) ; décorrélation avec le vrai compteur Resend en cas d'envoi hors application ou de crash entre l'appel réseau et la persistance — absorbé par le comportement de repli Resend déjà en place. Compteur best-effort, pas une garantie stricte.

## Schéma DB

Colonnes dans `user_config` :

| Colonne                   | Type                     | Défaut   | Migration | Description                                     |
| ------------------------- | ------------------------ | -------- | --------- | ----------------------------------------------- |
| `frequence_notifications` | `frequence_notif` (ENUM) | `jamais` | V1        | `jamais` / `temps_reel` / `quotidien`           |
| `notif_artistes`          | `boolean`                | `true`   | V1        | Email — concerts artistes suivis dans le digest |
| `notif_salles`            | `boolean`                | `false`  | V1        | Email — concerts salles suivies dans le digest  |
| `notif_artistes_push`     | `boolean`                | `true`   | V15       | Push — concerts artistes suivis dans le digest  |
| `notif_salles_push`       | `boolean`                | `true`   | V15       | Push — concerts salles suivies dans le digest   |

## Job Quartz

| Job                 | Déclenchement     | Description                                     |
| ------------------- | ----------------- | ----------------------------------------------- |
| `NotifierDigestJob` | Cron 8h quotidien | Envoie le digest quotidien aux users configurés |

Le job est idempotent via l'exécution contrôlée par Quartz (un seul nœud, pas de concurrence).

## Formulaire de signalement (/aide)

Quatrième usage de Resend : le formulaire "Signaler un problème" dans `/aide` permet à un utilisateur authentifié d'envoyer un message à l'admin (bug, amélioration, question).

**Classe** : `fr.strapontin.web.email.EmailService` → `envoyerSignalement()`  
**Action** : `fr.strapontin.web.vue.AideViewController.signaler()` — `POST /aide/signalement`

Champs validés côté serveur : `type` (bug / suggestion / question), `message` (non vide). L'email de l'expéditeur est récupéré depuis la session (`UtilisateurDetails`). L'email est envoyé à l'adresse résolue dans cet ordre : `CONTACT_EMAIL` (app_config) → email du premier admin créé (table `users`) → `admin@strapontin.kwaite.fr` (repli ultime codé en dur).

## Signalement de salle manquante (/salles)

Quand une recherche de salle retourne 0 résultat, un bouton « Signaler cette salle » s'affiche. Un dialog formulaire s'ouvre avec 4 champs : nom (pré-rempli avec le terme recherché, requis), ville/CP, URL site/billetterie, commentaire libre.

**Classe** : `fr.strapontin.web.email.EmailService` → `envoyerSignalementSalleManquante()`  
**Action** : `fr.strapontin.web.salle.SalleController.signalerManquante()` — `POST /api/salles/signaler`

Deux emails sont envoyés :

1. **À l'admin** (`CONTACT_EMAIL`) — reply-to = email de l'utilisateur, contient nom salle, ville, URL, commentaire
2. **À l'utilisateur** — confirmation « Votre signalement a été transmis »

Validation côté serveur : `nom` requis (max 200 car.), `ville` max 100 car., `urlSite` max 500 car., `commentaire` max 1000 car. Rate-limit 3 signalements/heure par IP (bucket4j/Caffeine, identique à `/api/aide/signalement`).

## Détection des bounces et plaintes spam (webhooks Resend)

Un bounce se produit quand le serveur destinataire rejette définitivement un email (adresse inexistante, boîte pleine de façon permanente, domaine invalide). Une plainte spam (`email.complained`) se produit quand le destinataire signale l'email comme indésirable — menace la réputation d'envoi du domaine au moins autant qu'un bounce.

### Fonctionnement

Resend envoie des événements webhook (`email.bounced`, `email.complained`) via Svix vers l'endpoint public `POST /api/webhooks/resend`. Les deux événements reçoivent le même traitement (v2.6.4, #832 — avant cette version, `email.complained` ne produisait qu'un log SLF4J serveur, invisible côté admin) :

1. Vérifie la signature Svix (`svix-id`, `svix-timestamp`, `svix-signature`) avec `RESEND_WEBHOOK_SECRET`
2. Logue l'incident (`WARN`) — email haché (`logs_admin` inclus, v2.6.4 #831 : l'email y était auparavant en clair, incohérent avec le hachage SLF4J appliqué juste au-dessus dans le même traitement)
3. Envoie un email de notification à l'adresse résolue par `EmailService.obtenirDestinataireAlerte()` (v2.7.0, #907)

**Classe** : `fr.strapontin.web.email.ResendWebhookController`

### Destinataire des alertes système (`obtenirDestinataireAlerte`, ticket #907)

⚠️ **Incident du 15/07/2026, corrigé en v2.7.0 lot 4** : jusqu'à cette version, `envoyerNotificationBounce`/`envoyerNotificationPlainteSpam`/`envoyerAlerteBackup`/`envoyerAlerteWorkerInactif`/`envoyerAlerteLogsAdmin` envoyaient toutes à `ctx.expediteur()` — la même adresse que le `From:` (`CONTACT_EMAIL`, typiquement une adresse `noreply@...` sans boîte de réception). Un bounce déclenchait alors une notification vers cette même adresse `noreply`, qui rebouncait à son tour, en boucle infinie (115+ occurrences constatées en 14 minutes, quota Resend journalier épuisé).

Ces 5 méthodes utilisent désormais `EmailService.obtenirDestinataireAlerte()` :

```java
public Optional<String> obtenirDestinataireAlerte() {
  return configService.lireConfig("ADMIN_ALERT_EMAIL").or(this::obtenirEmailPremierAdmin);
}
```

Ordre de résolution : clé `ADMIN_ALERT_EMAIL` (`app_config`, configurable depuis `/admin` → Configuration) → email du premier admin créé (table `users`). **Jamais** de repli sur `CONTACT_EMAIL`/l'expéditeur — c'est précisément cette confusion qui a causé la boucle. Si aucune des deux résolutions n'aboutit (aucun admin en base, cas extrême avant tout premier setup), l'alerte est simplement abandonnée (log `warn`), jamais envoyée à l'expéditeur.

**Garde-fou anti-boucle supplémentaire** : `envoyerNotificationBounce`/`envoyerNotificationPlainteSpam` sont throttlées à 1 envoi par heure maximum et par type, via deux clés internes `app_config` (`DERNIERE_ALERTE_BOUNCE_ENVOYEE`/`DERNIERE_ALERTE_SPAM_ENVOYEE`, jamais exposées dans `/admin` — même traitement que `ALERTE_LOGS_ADMIN_CURSEUR`). Persisté plutôt qu'en mémoire pour survivre aux redéploiements.

### Configuration

1. Depuis le dashboard Resend → Webhooks → ajouter un endpoint :
   - URL : `PUBLIC_BASE_URL + /api/webhooks/resend`
   - Événements à souscrire : `email.bounced`, `email.complained`
2. Copier la clé de signature générée par Resend
3. La saisir dans `/admin` → Configuration → `RESEND_WEBHOOK_SECRET`

Sans `RESEND_WEBHOOK_SECRET`, l'endpoint retourne 400 et ignore les appels.

### Sécurité

L'endpoint est sans authentification session mais protégé par HMAC-SHA256 (bibliothèque Svix embarquée dans `resend-java`). Toute requête sans signature valide reçoit un 401.

## Configuration Resend (une seule fois)

1. Créer un compte sur [resend.com](https://resend.com)
2. Ajouter le domaine `strapontin.kwaite.fr` → Resend génère les enregistrements DNS à ajouter chez OVH
3. Vérifier le domaine (SPF + DKIM)
4. Générer une API key → la saisir dans `/admin` → Configuration → `RESEND_API_KEY`
