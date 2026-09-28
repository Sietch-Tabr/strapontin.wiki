# Sécurité

## Données personnelles stockées

| Donnée               | Table               | Pourquoi                                                                |
| -------------------- | ------------------- | ----------------------------------------------------------------------- |
| Email                | `users`             | Contact et reset de mot de passe                                        |
| Nom affiché          | `users`             | Affiché dans l'interface                                                |
| Identifiant          | `users`             | Identifiant de connexion unique (minuscules)                            |
| Hash du mot de passe | `accounts.password` | BCryptPasswordEncoder Spring Security — jamais en clair                 |
| Artistes suivis      | `user_artistes`     | Données de préférences culturelles                                      |
| Salles suivies       | `user_salles`       | Données de préférences culturelles                                      |
| Configuration        | `user_config`       | Départements, filtres, préférences notification et thème                |
| Sessions             | `SPRING_SESSION`    | Sessions JDBC persistantes — IP non stockée, juste le SESSION ID        |
| Adresse IP           | `logs_admin` (meta) | Journalisation des accès API non authentifiés (401) et refusés (403)    |
| Identifiant (userId) | `logs_admin` (meta) | Journalisation des accès API refusés à un utilisateur authentifié (403) |

**Aucune donnée de paiement** n'est stockée. L'application redirige vers les sites de billetterie externes.

---

## Authentification et sessions

- **Spring Security 7** + **Spring Session JDBC** — sessions persistantes, survivent aux redémarrages
- Les mots de passe sont hashés par `BCryptPasswordEncoder` (facteur par défaut) avant stockage
- `BetterAuthPasswordEncoder` : re-hash transparent scrypt → bcrypt au premier login pour les comptes migrés depuis v1
- Les sessions sont validées à chaque requête via Spring Security
- Cookie de session `SESSION` — HTTP-only, `SameSite=Lax` (Strict causait la perte de session sur Safari lors de toute navigation entrante — lien email, barre d'adresse depuis un autre site)
- `APP_CONFIG_SECRET` : secret dérivé de `BETTER_AUTH_SECRET` v1, utilisé pour le chiffrement AES-256-GCM de `app_config`. **Fail-fast** : le serveur refuse de démarrer si cette variable est absente
- **Révocation de sessions après reset de mot de passe** (v2.5.1, #728) : `AuthService.reinitialiserMotDePasse()` invalide toutes les sessions JDBC actives de l'utilisateur via `FindByIndexNameSessionRepository`. Si un compte est compromis, le changement de mot de passe coupe immédiatement l'accès aux sessions existantes.
- **Révocation de sessions après changement de mot de passe depuis le compte** (v2.6.3, #804) : `UserController.changerMotDePasse` révoque désormais toutes les sessions de l'utilisateur (pas seulement celle de la requête en cours) via `FindByIndexNameSessionRepository` — une session compromise sur un autre appareil ne survit plus au changement de mot de passe.
- **Révocation de sessions après rétrogradation admin** (v2.6.3, #809) : quand `RevoquerAdminsJob` (worker) fait passer un compte de `admin` à `user`, ses sessions actives sont supprimées directement dans `SPRING_SESSION` (le module worker n'a pas le bean Spring Session, indisponible côté web uniquement) — sans cela, l'ancien rôle `admin` restait actif dans la session jusqu'à expiration naturelle (30 jours).

### Rate limiting login

Activé via `RateLimitingLoginFilter` (Bucket4j) :

| Route                            | Fenêtre | Tentatives max        | Comportement en cas de dépassement |
| -------------------------------- | ------- | --------------------- | ---------------------------------- |
| `POST /api/auth/login`           | 15 min  | 15 par (IP, endpoint) | HTTP 429, message explicite        |
| `POST /api/auth/forgot-password` | 15 min  | 15 par (IP, endpoint) | HTTP 429                           |
| `POST /api/auth/reset-password`  | 1 h     | 30 par (IP, endpoint) | HTTP 429                           |

Stockage en mémoire (Bucket4j + cache Caffeine local — suffisant pour une instance unique).

Le bucket est indexé par le couple `(IP, servletPath)` : le login et le forgot-password disposent chacun de leur propre quota, pour qu'un endpoint qui sature ne bloque pas l'autre.

L'adresse IP est lue exclusivement depuis `request.getRemoteAddr()`. Les headers `X-Real-IP` et `X-Forwarded-For` ne sont **pas** pris en compte : ils sont forgeables par le client et permettaient de contourner le rate limiter en variant la valeur du header (corrigé en v2.2.2). En production, Nginx Proxy Manager est l'unique amont direct, donc `getRemoteAddr()` reflète l'IP réelle du proxy.

---

## Protection CSRF

CSRF désactivé dans Spring Security. Mitigation équivalente : sessions avec cookie `SameSite=Lax` — les requêtes cross-site non-GET (POST, PATCH, DELETE) ne peuvent pas inclure le cookie SESSION. `Lax` (vs Strict) autorise en plus les navigations GET entrantes, ce qui corrige la perte de session sur Safari sans affaiblir la protection CSRF.

## Blocage accès direct IP

Le filtre `BloquerAccesDirectIpFilter` (premier dans la chaîne) vérifie le header `Host` de chaque requête. Si l'hôte correspond à une adresse IPv4 ou IPv6 (ex. `192.168.20.79:8080`), la requête est rejetée avec un `403`. Ce mécanisme empêche de contourner Nginx Proxy Manager en accédant directement à l'IP du LXC.

En profil `dev` (`SPRING_PROFILES_ACTIVE=dev`), la vérification est ignorée — les accès par IP locale sont autorisés pour le développement et les tests E2E.

## Proxy de confiance

Derrière Nginx Proxy Manager, Spring Boot est configuré pour lire l'IP cliente depuis le header `X-Forwarded-For` :

```
server.forward-headers-strategy=native
```

---

## Gestion des secrets

| Secret                               | Stockage                                                              | À ne jamais faire                            |
| ------------------------------------ | --------------------------------------------------------------------- | -------------------------------------------- |
| Clés API (TM, Resend)                | `app_config` (BDD)                                                    | Committer dans git, exposer dans les logs    |
| `APP_CONFIG_SECRET`                  | `.env` sur le LXC                                                     | Committer dans git, logger                   |
| `DATABASE_URL`                       | `.env` sur le LXC                                                     | Committer dans git, exposer dans les logs    |
| Clé SSH Woodpecker                   | Secret Woodpecker CI                                                  | Stocker dans le repo                         |
| `BACKUP_INTERNAL_SECRET`             | `.env` sur le LXC                                                     | Committer dans git, logger                   |
| `INTEGRITY_INTERNAL_SECRET` (v2.7.3) | `.env` sur le LXC                                                     | Committer dans git, logger                   |
| `users.two_factor_secret` (TOTP)     | BDD, chiffré AES-256-GCM (`ConfigCipher`/`APP_CONFIG_SECRET`, v2.8.7) | Committer dans git, logger, stocker en clair |

Le fichier `java/web/.env` est dans `.gitignore`. Les clés applicatives (TM, Resend, VAPID) se configurent depuis `/admin` → Configuration et sont stockées dans `app_config` chiffrée AES-256-GCM. Le secret TOTP par utilisateur était stocké en clair jusqu'en v2.8.7 (audit du 03/09) — chiffré depuis, lecture rétrocompatible sur une valeur legacy encore en clair (comptes enrôlés avant le correctif) plutôt que de bloquer leur login.

---

### Rotation des secrets après fuite (v3.0.1, #1243)

`scripts/rotation-secrets.sh` (copié sur le LXC par chaque déploiement, exécuté en root sur le LXC) fait tourner un ou plusieurs secrets de `/opt/strapontin/.env` : `--db` (mot de passe du rôle PostgreSQL applicatif), `--app-config` (`APP_CONFIG_SECRET`), `--backup` (`BACKUP_INTERNAL_SECRET`), `--integrite` (`INTEGRITY_INTERNAL_SECRET`), `--tous`.

Déroulé : pré-contrôle AIDE (refus si un fichier surveillé a changé hors déploiement — une compromission en cours doit être traitée avant), sauvegarde horodatée de `.env` dans `/root/` (hors du périmètre AIDE, dont la règle `.env` couvre par préfixe tout fichier `.env*` : sa suppression, une fois la rotation validée, passerait sinon pour un changement externe), génération des nouveaux secrets, redémarrage web+worker et contrôle de santé, **restauration de l'ancien `.env` en cas d'échec**, puis régénération de la baseline AIDE et affichage de la checklist des actions hors LXC.

`APP_CONFIG_SECRET` chiffre à la fois `app_config` et `users.two_factor_secret` : le changer sans rechiffrement rendrait toutes les clés applicatives et tous les secrets TOTP illisibles. Le script place donc l'ancien secret dans `APP_CONFIG_SECRET_PRECEDENT` : `ConfigCipher` s'y replie au déchiffrement, et `RechiffrementSecretConfig` (web, au démarrage) rechiffre toutes les valeurs avec le nouveau secret (log « rechiffrement APP_CONFIG_SECRET terminé »), idempotent. Le script retire ensuite la variable et redémarre.

Hors du script (checklist affichée en fin d'exécution, si la base a aussi pu fuiter) : clé API Ticketmaster et clé API Resend avec son secret de webhook, à régénérer chez le fournisseur puis à saisir dans `/admin` → Configuration ; clés VAPID (leur régénération invalide tous les abonnements push : prévenir les utilisateurs d'abord, voir ci-dessous) ; mots de passe des comptes (changement forcé via la communication d'incident).

### Communication d'incident (v3.0.1, #1244)

Onglet admin Bannière → « Communication d'incident de sécurité » : un titre et un message affichés à tous sur toutes les pages, y compris `/login` (`GET /api/incident`, public), jusqu'à sa clôture ; chaque utilisateur peut la masquer pour lui-même. Canaux optionnels, confirmés avant envoi : un email par compte (jamais groupé ; refusé d'emblée si le quota Resend restant ne couvre pas tous les comptes), une notification push à tous les abonnements, et l'exigence d'un nouveau mot de passe pour tous les comptes (redirection vers Paramètres → Compte jusqu'au changement). Chaque publication est journalisée dans `logs_admin`.

---

## Contrôle d'intégrité des fichiers — AIDE (v2.7.3, #976)

Détection d'altération des fichiers déployés sur les LXC prod (113) et dev (114), au-delà du strict périmètre applicatif couvert par `logs_admin` — un webshell ou un binaire altéré déposé après coup ne génère aucune entrée applicative.

**Périmètre restreint** (pas de scan complet de l'OS, disproportionné pour une LXC unique — contrairement à un HIDS complet type Wazuh) : `/opt/strapontin/{web.jar,worker.jar,.env,scripts/}` + `strapontin-web.service`/`strapontin-worker.service` (vecteur de persistance systemd classique). Config : `/etc/aide/aide.conf`.

**Flux** : `strapontin-integrity.timer` (quotidien, 04h) → `scripts/aide-check.sh` (`aide --check`) → `POST /api/interne/integrite-statut` (secret partagé `INTEGRITY_INTERNAL_SECRET`, même pattern que `BackupAlerteController`/`/api/interne/backup-statut`) → `logs_admin` (niveau `info` si `ok`, `error` si `modifie` — capté automatiquement par `AlerteLogsAdminService`) → `EmailAlerteService.envoyerAlerteIntegrite` (destinataire `ADMIN_ALERT_EMAIL`, jamais l'expéditeur — voir #907 ci-dessous).

**Pré-contrôle avant déploiement (v3.0.1, #1254)** : `scripts/update.sh` lance d'abord `aide --check` ; tout fichier modifié hors des fichiers que le déploiement vient lui-même de copier (`web.jar.new`/`worker.jar.new`, scripts `backup`/`restore`/`update`/`rotation-secrets.sh`, entrée du dossier `scripts` quand un script y est ajouté) est un changement externe : le déploiement continue, mais la baseline n'est **pas** régénérée et `integrite-statut=modifie` est envoyé. Un admin vérifie le changement puis régénère la baseline à la main (`aide --init`). Auparavant, la régénération systématique absorbait silencieusement tout changement externe survenu entre deux déploiements.

**Régénération de la baseline** : `scripts/update.sh` régénère la baseline AIDE (`aide --init`) en fin de déploiement réussi sans changement externe — sans cette étape, chaque push légitime sur `main` (JARs modifiés) déclencherait une fausse alerte au contrôle quotidien suivant, exactement le piège qui avait laissé la panne Overpass passer inaperçue 3+ mois pour un mécanisme différent (#990/#993).

⚠️ **Deux pièges découverts en testant ce mécanisme en conditions réelles sur le LXC dev (19/07/2026)** :

- la clé `database=` (syntaxe `aide.conf`) est supprimée depuis AIDE v0.19, remplacée par `database_in`/`database_out` — sans ce correctif, l'initialisation de la baseline échoue silencieusement au premier provisionnement.
- le paquet Debian `aide` active automatiquement son propre timer (`dailyaidecheck.timer`, scan complet de l'OS + alerte par mail local root — jamais lue sur cette infra, aucun serveur de mail configuré) dès l'installation. Désactivé (`systemctl disable --now && systemctl mask`) au profit du timer/périmètre restreint ci-dessus, sans quoi deux mécanismes de contrôle d'intégrité indépendants tournent en parallèle sur la même base AIDE.

---

## Logs

- Logger **SLF4J + Logback** — aucune donnée sensible ne doit apparaître dans les logs
- Règles appliquées :
  - Pas de log de mot de passe, token, ou clé API
  - Pas de log de données personnelles (email, nom) — les adresses email sont remplacées par leur `hashCode()` Java dans tous les logs SLF4J (v2.5.1, #729)
- Événements loggés dans la table `logs_admin` (connexions réussies/échouées, actions admin, accès API non authentifiés/refusés, erreurs 500)
  - ⚠️ **Connexions réussies/échouées (mot de passe) mortes depuis v2.0.0, corrigées en v2.7.1 (#964)** : `AuthEvenementListener` (`@EventListener` sur `AuthenticationSuccessEvent`/`AbstractAuthenticationFailureEvent`) était correctement écrit mais jamais invoqué — `SecurityConfiguration.authenticationManager()` construit un `ProviderManager` manuellement, sans `AuthenticationEventPublisher` attaché ; sans ce dernier, Spring Security ne publie jamais ces événements (l'auto-configuration Spring Boot ne le fait que pour un `AuthenticationManager` construit via `AuthenticationManagerBuilder`, pas pour un `ProviderManager` instancié à la main). `logs_admin` ne contenait donc **aucune** entrée `source='auth'` pour un login mot de passe, toute période confondue, malgré la documentation existante. Corrigé en attachant un `DefaultAuthenticationEventPublisher` au `ProviderManager`. Les logs rate-limit (`RateLimitingLoginFilter`) et TOTP (`TotpChallengeService`) n'étaient pas affectés (mécanismes indépendants, hors événements Spring Security) — un login complet avec 2FA produit désormais deux lignes distinctes (mot de passe + code TOTP), ce n'est pas un doublon.
  - ⚠️ **IP toujours `"?"` dans ces entrées `source='auth'`, corrigé en v2.7.2 (#984)** : #964 a rendu les événements réels, mais `AuthController` (chemins `login` et `reset-password`) construit `UsernamePasswordAuthenticationToken.unauthenticated(...)` sans jamais appeler `.setDetails(new WebAuthenticationDetails(httpRequest))` avant `authenticationManager.authenticate(...)`, contrairement au filtre standard Spring Security (`UsernamePasswordAuthenticationFilter`) qui le fait automatiquement. `AuthEvenementListener.obtenirIp` teste `instanceof WebAuthenticationDetails` sur `auth.getDetails()`, toujours `null` dans ce flux maison — l'IP était donc systématiquement `"?"`, succès et échecs confondus, malgré des entrées `logs_admin` bien présentes depuis #964. Corrigé en peuplant `WebAuthenticationDetails` sur le token avant `authenticate()`, dans les deux endpoints.
- Données collectées dans `logs_admin.meta` selon le type d'événement :
  - 401 (accès API non authentifié) : `chemin`, `ip` (adresse IP cliente), `userAgent` (tronqué à 200 chars)
  - 403 (accès API refusé) : `chemin`, `ip`, `userId` (identifiant de l'utilisateur authentifié)
  - 500 (erreur serveur) : `chemin`, `methode` HTTP, nom simple de la classe d'exception (pas de PII)

---

## Headers de sécurité HTTP

Appliqués à toutes les réponses via Spring Security `SecurityFilterChain.headers()` et Nginx Proxy Manager.

| Header                      | Couche       | Valeur / Remarque                                                                                                       |
| --------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `Strict-Transport-Security` | Spring + NPM | `max-age=63072000; includeSubDomains` (2 ans)                                                                           |
| `X-Frame-Options`           | NPM          | `DENY`                                                                                                                  |
| `X-Content-Type-Options`    | NPM          | `nosniff`                                                                                                               |
| `Referrer-Policy`           | Spring + NPM | `strict-origin-when-cross-origin`                                                                                       |
| `Permissions-Policy`        | NPM          | `camera=(), microphone=(), geolocation=()`                                                                              |
| `X-Robots-Tag`              | Spring       | `noindex, nofollow`                                                                                                     |
| `Content-Security-Policy`   | Spring       | `default-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; frame-ancestors 'none'; object-src 'none'` |

---

## Indexation et robots

L'application est invite-only — aucune indexation n'est souhaitée.

- `static/robots.txt` (servi par Spring) : `Disallow: /` pour tous les agents
- `X-Robots-Tag: noindex, nofollow` : double protection au niveau HTTP

---

## Validation des entrées utilisateur

| Entrée                       | Limite                      | Route(s)                                             |
| ---------------------------- | --------------------------- | ---------------------------------------------------- |
| Paramètre de recherche `q`   | 200 chars                   | `/spectacles`, `/decouverte`, `/salles`, `/artistes` |
| Identifiant                  | 3–30 chars, `[a-zA-Z0-9_]+` | `/parametres/identifiant`                            |
| Nom affiché                  | 100 chars max               | `/parametres/compte`                                 |
| Email                        | 254 chars max               | `/parametres/compte`                                 |
| Mot de passe                 | 12 chars min                | `/parametres/motdepasse`, `/first-login`             |
| Endpoint push                | 2 048 chars                 | `/api/push` POST                                     |
| Clés push (`p256dh`, `auth`) | 256 chars chacune           | `/api/push` POST                                     |

### Tokens de réinitialisation de mot de passe

Les tokens (forgot-password, invitation admin) sont générés côté serveur (`SecureRandom`) et stockés dans la table `verifications` **sous forme hachée (SHA-256)**. Le token en clair n'est envoyé que par email et jamais persisté.

L'identifiant est préfixé (`reset:<email>` ou `invite:<email>`) pour éviter la confusion cross-context entre un token de reset et un token d'invitation.

### Cap par utilisateur

| Ressource        | Limite  | Vérification                 |
| ---------------- | ------- | ---------------------------- |
| Artistes suivis  | 500 max | Action ajouter **et** import |
| Salles suivies   | 200 max | Action ajouter **et** import |
| Abonnements push | 10 max  | `POST /api/push` (429)       |

L'import JSON (`/parametres/importer`) vérifie le solde disponible avant d'insérer — les entrées au-delà du plafond sont silencieusement ignorées.

---

## Modèle de menace

L'application tourne dans un LXC privé, derrière Nginx Proxy Manager, sur un réseau VLAN isolé.

| Vecteur                                                  | Mitigation                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Accès non authentifié                                    | Spring Security — toutes les routes protégées sauf lista blanche explicite                                                                                                                                                                                                                                                                                                                                                    |
| Élévation de privilèges                                  | `.hasRole("ADMIN")` dans `SecurityConfiguration` sur `/admin` et `/api/admin/**`                                                                                                                                                                                                                                                                                                                                              |
| Injection SQL                                            | `NamedParameterJdbcTemplate` — requêtes paramétrées, jamais de SQL par concaténation                                                                                                                                                                                                                                                                                                                                          |
| DoS via recherche ILIKE                                  | Paramètre `q` borné, index sur `artiste_norm`                                                                                                                                                                                                                                                                                                                                                                                 |
| Abus de quota TM                                         | Cap 500 artistes / 200 salles par utilisateur                                                                                                                                                                                                                                                                                                                                                                                 |
| Flood `push_abonnements`                                 | Cap 10 abonnements par utilisateur (HTTP 429) + validation longueur endpoint/clés                                                                                                                                                                                                                                                                                                                                             |
| HTML injection email                                     | Champs utilisateur échappés via `HtmlUtils.htmlEscape()` dans `EmailTemplates.java`                                                                                                                                                                                                                                                                                                                                           |
| Exposition des secrets                                   | `.env` hors git, clés applicatives chiffrées dans `app_config`                                                                                                                                                                                                                                                                                                                                                                |
| Accès SSH non autorisé                                   | Clé dédiée Woodpecker, `authorized_keys` restreint sur le LXC                                                                                                                                                                                                                                                                                                                                                                 |
| Clickjacking / MIME                                      | Headers de sécurité HTTP sur toutes les réponses                                                                                                                                                                                                                                                                                                                                                                              |
| Contournement proxy (IP LXC)                             | `BloquerAccesDirectIpFilter` — vérifie le header `Host`, rejette si ≠ `PUBLIC_BASE_URL`                                                                                                                                                                                                                                                                                                                                       |
| Host Header Injection email                              | `PUBLIC_BASE_URL` obligatoire pour envoyer un reset/invitation — `ErreurMetier` si absente (v2.5.1, #727)                                                                                                                                                                                                                                                                                                                     |
| Timing attack Bearer backup                              | Comparaison `MessageDigest.isEqual()` (constant-time) pour le secret `BACKUP_INTERNAL_SECRET` (v2.5.1, #729)                                                                                                                                                                                                                                                                                                                  |
| Account takeover session                                 | Sessions révoquées après reset de mot de passe via `FindByIndexNameSessionRepository` (v2.5.1, #728)                                                                                                                                                                                                                                                                                                                          |
| Account takeover via admin                               | `modifierCompte` : vérification unicité email + unicité identifiant avant modification                                                                                                                                                                                                                                                                                                                                        |
| Brute force login/reset                                  | Rate limiting 5 tentatives / 15 min par IP (Bucket4j) — login, API login, forgot-password                                                                                                                                                                                                                                                                                                                                     |
| Fixation de session                                      | Session invalidée avant création lors de l'authentification (form login et API)                                                                                                                                                                                                                                                                                                                                               |
| Tokens de reset exposés                                  | Tokens SHA-256 en DB + namespacing reset:/invite: — token en clair uniquement en email                                                                                                                                                                                                                                                                                                                                        |
| Import malveillant                                       | Import JSON : renormalisation serveur, validation salleId, cap 500/200 vérifiés                                                                                                                                                                                                                                                                                                                                               |
| Port worker exposé                                       | Worker (port 8081) bind sur 127.0.0.1 — inaccessible depuis l'extérieur                                                                                                                                                                                                                                                                                                                                                       |
| Race condition setup                                     | `POST /api/setup` en transaction SERIALIZABLE + retry sur conflit de sérialisation (v2.6.3, #803)                                                                                                                                                                                                                                                                                                                             |
| Race condition révocation admin                          | `initierRevocationAdmin` en transaction SERIALIZABLE (`REQUIRES_NEW`) + retry — deux révocations mutuelles simultanées ne peuvent plus laisser l'instance sans administrateur (v2.6.3, #811)                                                                                                                                                                                                                                  |
| Contournement révocation différée                        | `AdminService.modifierUtilisateur` délègue à `initierRevocationAdmin` (délai 7 jours + garde dernier admin) dès qu'un `PATCH` rétrograde un admin en `user` — un appel direct ne peut plus rétrograder instantanément (v2.6.3, #807)                                                                                                                                                                                          |
| Auto-annulation de révocation                            | `annulerRevocationAdmin` refuse désormais qu'un admin annule sa propre révocation en cours (v2.6.3, #808)                                                                                                                                                                                                                                                                                                                     |
| Contournement flux email                                 | `PATCH /api/user/profile` (sans confirmation) retiré — seul `POST /api/parametres/email-change` (token 24h) peut changer l'email (v2.6.3, #805)                                                                                                                                                                                                                                                                               |
| Injection SPARQL Wikidata                                | `wikidataId` (artiste et salle) contraint par `@Pattern("Q[0-9]+")` avant persistance/appel sortant (v2.6.3, #787/#812)                                                                                                                                                                                                                                                                                                       |
| Crash webhook Resend                                     | `svix-timestamp` non numérique intercepté (`catch (Exception)`) → 401 au lieu de 500 (v2.6.3, #810)                                                                                                                                                                                                                                                                                                                           |
| Flood meta `POST /api/client/erreur`                     | `ClientController` plafonne à 20 le nombre de clés acceptées dans le corps avant insertion dans `logs_admin` (v2.7.0 lot 6, #927)                                                                                                                                                                                                                                                                                             |
| Corps HTTP volumineux post-erreur                        | `server.tomcat.max-swallow-size=2MB` — plafonne le corps ignoré après une réponse d'erreur (v2.7.0 lot 6, #928)                                                                                                                                                                                                                                                                                                               |
| Contournement combiné révocation                         | `AdminService.modifierUtilisateur` rejette explicitement la combinaison nom/email + rétrogradation admin en un seul `PATCH` (400) — évite d'imbriquer `initierRevocationAdminTransactionnel` (`REQUIRES_NEW`+`SERIALIZABLE`) dans une transaction déjà ouverte, risque d'épuisement du pool HikariCP (v2.7.0 lot 6, #940)                                                                                                     |
| Audit trail de connexion absent                          | `AuthenticationEventPublisher` attaché au `ProviderManager` — restaure la publication des `AuthenticationSuccessEvent`/`AbstractAuthenticationFailureEvent` consommés par `AuthEvenementListener`, morte depuis v2.0.0 (v2.7.1, #964)                                                                                                                                                                                         |
| Host Header Injection changement d'email                 | `ParametresRestController.baseUrl` retombait sur `getServerName()`/header `Host` de la requête quand `PUBLIC_BASE_URL` n'était pas configurée — même faille que le reset de mot de passe (v2.5.1, #727), corrigée sur ce second chemin d'écriture (échec fermé 503, jamais de repli sur la requête) (v2.7.11)                                                                                                                 |
| Fuite de clé API dans les logs                           | `TicketmasterSource.redigerApiKey` masque désormais `apikey=...` même quand elle fuit via le message d'une `ResourceAccessException` (panne réseau bas niveau, embarque l'URI complète), pas seulement via l'URI reconstruite pour le log (v2.7.11)                                                                                                                                                                           |
| Injection OverpassQL                                     | `OverpassSalleSource.echapperRegex` échappe désormais le guillemet droit d'un nom de salle avant insertion dans le littéral OverpassQL délimité par guillemets — un nom non échappé permettait d'injecter des clauses arbitraires dans la requête envoyée au serveur Overpass (v2.7.11)                                                                                                                                       |
| Validation d'entrée absente sur ~29 endpoints            | Bean Validation (`@Valid` + DTO records) généralisée sur tous les endpoints `@RequestBody` qui en étaient dépourvus — 3 exclusions documentées (anti-énumération sur `ForgotPasswordRequest`, bag de métadonnées ouvert sur `ClientController`, payload signé Svix brut sur `ResendWebhookController`) (v2.7.11)                                                                                                              |
| Host Header Injection invitation/reset admin             | `AdminController.baseUrlDepuisRequete` retombait sur `getServerName()`/header `Host` de la requête quand `PUBLIC_BASE_URL` n'était pas configurée — même faille que le reset de mot de passe (v2.5.1, #727) et le changement d'email (v2.7.11), corrigée sur ce troisième chemin d'écriture (échec fermé 503, jamais de repli sur la requête) (v2.8.2, #1083, audit sécurité du 24/08)                                        |
| Validation d'entrée absente sur 7 endpoints résiduels    | La généralisation de v2.7.11 n'avait pas couvert `salle.RequeteAjouter.nom` (sans borne, atteignait `Normalisation.levenshtein()` — DoS possible sur un JVM partagé), `DecouverteController.fetcher`, `UserConfigController` (notifications/filtres/theme), `PushController.tester`, `SpectacleController` (matches/masquer-artiste/demasquer-artiste) — trouvés par l'audit qualité+sécurité du 03/09 (v2.8.7, #1123, #1126) |
| Comparaison TOTP non temps-constant                      | `TotpService.verifierCode` comparait le code par égalité de chaîne — remplacé par `MessageDigest.isEqual`, cohérent avec le reste du code sécurité (v2.8.7, #1125)                                                                                                                                                                                                                                                            |
| Injection shell/SQL potentielle (scripts backup/restore) | `restore.sh` interpolait `APP_USER`/`NOUVEAU_MDP` (issus d'un `.env` d'archive) directement dans une commande shell imbriquée dans `su -c` — désormais validation stricte de `APP_USER` + mot de passe passé par fichier temporaire et substitution `psql -v`. `woodpecker-backup.sh` n'avait pas de `trap` de nettoyage de la clé SSH privée sur `/tmp` (v2.8.7, #1129, #1130)                                               |

---

## Suppression des données

La suppression d'un compte (`/admin` ou `/parametres/supprimer-compte`) déclenche un `CASCADE DELETE` sur toutes les tables liées : `SPRING_SESSION`, `accounts`, `verifications`, `user_artistes`, `user_salles`, `user_config`, `user_matches`, `push_abonnements`. Les concerts eux-mêmes ne sont pas supprimés (ils sont partagés entre tous les utilisateurs).
