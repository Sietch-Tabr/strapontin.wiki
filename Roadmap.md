# Roadmap

## v2.0.0 — MEP 2026-05-23

Migration complète du backend Node.js vers Java 25 / Spring Boot 4. Voir [[ADR#ADR-007]].

### Stack v2

- Spring Boot 4.0.6 + Thymeleaf (SSR) — remplace SvelteKit
- Spring Security 7 + Spring Session JDBC — remplace Better-Auth
- Quartz Scheduler — remplace BullMQ + Redis
- Flyway 12 — remplace Drizzle
- Monorepo Maven (core, sources, web, worker)

### Fonctionnalités implémentées en v2

- Toutes les pages v1 portées en Thymeleaf (accueil, spectacles, decouverte, artistes, salles, parametres, admin, aide, changelog, setup, first-login)
- Export / Import préférences JSON (modes fusionner / écraser) — `POST /api/preferences/importer`
- Signalement depuis `/aide` (formulaire → email via EmailService)
- Bannière département avec tooltip de dernière synchro (depuis `concerts.updated_at`)
- Chip "Indisponibles" dans `/spectacles` lié au modèle (`concerts.disponible`)
- Chip "15 prochains jours" (`quinzaine`) lié au modèle
- Logs admin dans table `logs_admin` (remplace Redis)
- Stats jobs dans table `fetch_jobs` (remplace Redis)
- Quota TM persisté dans `app_config.TM_QUOTA_JSON` (remplace Redis)
- TOTP 2FA optionnel per-user (`/parametres/totp`)
- Navigation mobile responsive (drawer, container queries, bottom nav)
- Centrage contenu sur grands écrans (≥ 24")

---

## v2.3.0 — En cours

Sources de données admin, interface orchestrateur, identité stable salle/artiste.

| #    | Item                                                                                  |
| ---- | ------------------------------------------------------------------------------------- |
| #612 | Interface `SourceConcerts` + `SourceAvecFetchLot` — orchestrateur source-agnostique   |
| #613 | Onglet admin « Sources » — statut TM/Eventim/Deezer/Digitick + config slugs par salle |
| #632 | Propagation `salleUuid`/`artisteId` dans les passes de réconciliation                 |
| #633 | Upsert automatique salles inconnues dans `salle_sources`                              |
| #641 | Safari : SameSite=Lax, no-cache index.html, cache reload CSS                          |

---

## v2.2.0 — En cours

Migration de la couche frontend : remplacement de Thymeleaf + HTMX par Vue 3 (Vite).
Le backend Spring Boot REST est inchangé. Voir [[Migration-Vue-2.2.0]] pour le plan complet.

## v2.1.3 — Déployé (release en attente confirmation utilisateur)

Sprint notifications et correctifs push/email.

| #    | Item                                                              |
| ---- | ----------------------------------------------------------------- |
| #490 | Fix notifications push, email digest et graphique paramètres      |
| #491 | Fix bruit logs `InvalidStateError` View Transition                |
| #492 | Découplage email/push pour artistes et salles                     |
| —    | Cookie session persistant, fonts publiques, logo WebP             |
| —    | Observabilité réseau erreurs HTMX client                          |
| —    | Timeout health check `update.sh` 30s → 60s                        |
| —    | Tests E2E : multi-navigateurs, PWA, push API, cookie session (66) |

## v2.1.2 — 2026-06-02 ✅

Sprint notifications push et qualité navigation.

| #    | Item                                                                |
| ---- | ------------------------------------------------------------------- |
| #487 | Fix normalisation clés push Base64 URL-safe + correctif logout HTMX |
| #488 | Notifications push — accueil + ancre artiste au clic                |
| #485 | Observabilité audit trail + performance navigation                  |
| —    | Observabilité JS côté client (`/api/client/erreur`)                 |
| —    | Fix CSS : tokens sémantiques, `px`→`rem`, `focus-visible`           |
| —    | SW : timeout 6 s + précache `offline.html`                          |

## v2.1.1 — 2026-06-01 ✅

Jalon correctif + améliorations infrastructure.

| #    | Item                                                                                              |
| ---- | ------------------------------------------------------------------------------------------------- |
| #461 | Titres des encadrés admin/paramètres en effet fieldset/legend (bordure coupée)                    |
| #462 | Javadoc `ResendWebhookController` corrigée (`@since 2.1.0`)                                       |
| #463 | Dialog de confirmation suppression utilisateur / régénération VAPID — plus contourné par hx-boost |
| #464 | Logging suppression artistes et import préférences dans `logs_admin`                              |
| #465 | Backup local nocturne (`backup-local.sh`, dump + `.env` + logs, rétention 7 j) + step Woodpecker  |
| #466 | `GlobalExceptionHandler` : codes HTTP corrects (404/405/401 au lieu de 500)                       |
| #467 | Validation UUID dans `AccueilViewController.masquer/demasquer` avant CAST PostgreSQL              |
| —    | Alerte email en cas d'échec du backup nocturne (`/api/interne/backup-alerte`)                     |
| —    | Tests worker Testcontainers ajoutés dans la pipeline Woodpecker (docker.sock)                     |

## v2.1.0 — 2026-05-30 ✅

Sprint architecture service/repository, sécurité pentest, toasts et bannière système.

| #    | Item                                                                        |
| ---- | --------------------------------------------------------------------------- |
| #433 | Refactoring architecture 3-couches service/repository (5 PRs)               |
| #432 | Toasts retours visuels post-action                                          |
| #444 | Bannière système configurable depuis `/admin` — retrait Alpine.js           |
| #455 | `RESEND_WEBHOOK_SECRET` dans le panneau admin + webhooks bounce Resend      |
| —    | Sécurité pentest : TOTP anti-rejeu, CSP stricte sans `unsafe-inline`        |
| —    | Cookie SESSION : `Secure` + `SameSite=Strict` via `DefaultCookieSerializer` |
| —    | Badge nav basé sur `vu_le IS NULL`                                          |
| —    | PWA : page offline intégrée dans `sw.js`, fixes thème + iOS                 |
| —    | Pipeline : déploiement atomique + backup DB avant déploiement               |

## v2.0.5 — 2026-05-29 ✅

Sprint audit qualité pages utilisateur.

| #    | Item                                                              |
| ---- | ----------------------------------------------------------------- |
| #385 | Audit qualité pages utilisateur (accessibilité, UX, robustesse)   |
| —    | Suppression Turbo Drive — retour à la navigation standard         |
| —    | SW : `network-first` pour JS/CSS, élimination cache stale         |
| —    | Fix onglets page vide + doubles listeners après suppression Turbo |

## v2.0.4 — 2026-05-28 ✅

Sprint audit onglets paramètres et push.

| #    | Item                                                               |
| ---- | ------------------------------------------------------------------ |
| #375 | Audit onglet Préférences                                           |
| #376 | Audit onglet Notifications                                         |
| #377 | Audit onglet Compte                                                |
| #378 | Confirmation email changement d'adresse + fix nav Turbo PWA        |
| #379 | Audit onglet Données                                               |
| —    | Fix badge — compte uniquement les matches artiste                  |
| —    | Fix accueil — inclure concerts des salles suivies + filtre Nouveau |

## v2.0.3 — 2026-05-29 ✅

Sprint qualité admin + préventes TM.

| #    | Item                                                                          |
| ---- | ----------------------------------------------------------------------------- |
| #403 | Fix critique : digest silencieusement cassé (`::text` incompatible JDBC)      |
| —    | Fix quota TM : fetch artistes maintenant groupé par 20 (facteur ×20)          |
| —    | Concerts en prévente TM désormais visibles (statut `presale`)                 |
| —    | Notification quand la vente s'ouvre (prévente → en vente)                     |
| #380 | Admin Tableau de bord : prochaine exécution jobs, seuils quota TM, ARIA       |
| #381 | Admin Logs : sources corrigées (`web`, `push`), limite 200, rafraîchissement  |
| #382 | Admin Configuration : aide VAPID, confirmation régénération, validation email |

## v2.0.2 — 2026-05-26 ✅

Sprint qualité accueil, navigation, notifications et Ticketmaster.

| #    | Item                                                                                   |
| ---- | -------------------------------------------------------------------------------------- |
| #389 | Fix déconnexion sidebar desktop (Turbo Drive interceptait le POST /logout)             |
| #390 | Fix nav mobile : onglet actif corrigé via `turbo:load`                                 |
| #391 | Cap 50 concerts accueil supprimé                                                       |
| #392 | Dates affichent l'année pour les concerts hors année courante                          |
| #394 | Fix accueil restant actif en double lors de la navigation                              |
| #360 | Favicon + icônes PWA (icon-192/512 depuis favicon.png) + apple-touch-icon + logo login |
| #364 | Fix notifications : préférences salles/artistes honorées, fréquences indépendantes     |
| #365 | Fix Ticketmaster : locale `fr,en,*`, `startDateTime`, `NB_PAGES_MAX` = 6               |
| #383 | Fix admin utilisateurs : URL PATCH corrigée, `lienReset` dans la réponse REST          |

## v2.0.1 — 2026-05-24 ✅

| Item                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------- |
| Fix session timeout : `spring.session.timeout` ignoré par Spring Session 4 — durée 30j via `SessionRepositoryCustomizer`                    |
| Log TOTP (activation/désactivation) dans `logs_admin` via `LogAdminService`                                                                 |
| Tests : `TotpServiceTest` (11), `RecalculerMatchesServiceIntegrationTest` (7, Testcontainers), `NotificationDigestServiceTest` (6, Mockito) |
| CI Woodpecker : module `web` inclus dans le step test (`-pl core,sources,web -am`)                                                          |

---

## v1 — Archivé ✅

La v1 SvelteKit/Node.js est remplacée par la v2 Java lors de la Phase 9 (bascule blue-green).

### Fonctionnalités implémentées (v1)

#### Sources de données

- Ticketmaster Discovery v2 (artiste + région + salle)
- Eventim France (artiste + région)
- Dédoublonnage inter-sources (passe exacte + fuzzy + index salle)
- Resolver noms canoniques (Deezer, cache mémoire)
- Bandsintown — abandonné (HTTP 401 depuis avril 2026, free tier inaccessible)

#### Gestion du catalogue

- Suivi d'artistes (recherche Deezer + DB)
- Suivi de salles (recherche Ticketmaster + saisie libre)
- Fetch automatique au suivi + cron toutes les 2h
- Purge quotidienne des concerts passés (> 7 jours)
- Bouton "Masquer" sur l'accueil
- Statuts concerts — badges Complet / Annulé / Reporté

#### Authentification et sécurité

- Auth invite-only (Spring Security 7, username/password)
- First-login flow (changement identifiants obligatoire)
- Rate limiting login (5 tentatives / 15 min, Bucket4j)
- Blocage accès direct IP (`BloquerAccesDirectIpFilter`)
- Suppression de compte RGPD (art. 17, cascade FK)
- TOTP 2FA optionnel (Better-Auth côté client)

#### Notifications

- Email invitation (Resend)
- Reset de mot de passe par email
- Digest concerts (jamais / temps_réel / quotidien, filtre artistes/salles)
- Web Push (opt-in `/parametres`, clés VAPID dans `app_config`)

#### Infrastructure

- Monorepo Maven (web + worker + core + sources)
- Backups automatiques quotidiens (pg_dump + NAS bind mount)
- Clés API configurables depuis `/admin` (table `app_config`, chiffrement AES-256-GCM)
- PWA : manifest + service worker + push
- Sessions JDBC persistantes (survivent aux redémarrages, sans Redis)

---

## v1.0 — Avril 2026 ✅

Première version publique SvelteKit. Déploiement validé de bout en bout sur LXC Proxmox.

## v1.1 — Terminé ✅

| #    | Item                                                           |
| ---- | -------------------------------------------------------------- |
| #65  | Bandsintown 401 — désactivé                                    |
| #37  | Doublons inter-jobs — corrigé                                  |
| #118 | Fiabilité noms canoniques artistes/salles (fix dédup + Deezer) |

## v1.2 — Avril 2026 ✅

| #    | Item                                                                        |
| ---- | --------------------------------------------------------------------------- |
| #30  | Notifications Web Push (opt-in `/parametres`, clés VAPID dans `app_config`) |
| #44  | Masquer un concert depuis l'Accueil                                         |
| #119 | Modification et suppression de compte utilisateur                           |
| #120 | Suppression de compte RGPD (art. 17, cascade FK)                            |
| #140 | Choix du contenu des notifications email (artistes / salles)                |
| #143 | Clés API configurables depuis `/admin` (AES-256-GCM)                        |
| #174 | Formulaire de signalement dans `/aide`                                      |

## v1.2.1 — Mai 2026 ✅

| #    | Item                                                                 |
| ---- | -------------------------------------------------------------------- |
| #193 | Statuts concerts — badges Complet/Annulé/Reporté, filtres par statut |
| #212 | Score Mozilla Observatory C → A (CSP nonce, COOP/CORP)               |

## v1.2.2 — 2026-05-02 ✅

| #    | Item                                                                     |
| ---- | ------------------------------------------------------------------------ |
| #230 | Départements : rayon automatique par bounding box, suppression `rayonKm` |
| #237 | Statuts : chip unique « Indisponibles », `rescheduled` toujours visible  |
| #238 | Filtres : auto-submit des selects + bouton Rechercher                    |

## v1.2.3 — 2026-05-05 ✅

| #    | Item                                |
| ---- | ----------------------------------- |
| #254 | Sécurité : headers de fallback      |
| #256 | BullMQ : concurrence réduite à 2    |
| #260 | PostgreSQL : pool max 20 connexions |

## v1.3.0 — Mai 2026 ✅

| Item                                                                      |
| ------------------------------------------------------------------------- |
| TOTP 2FA optionnel — enrollment et vérification côté client (Better-Auth) |
| Fix migration `spring_session` idempotente                                |
| Fix résilience : gestion exceptions 2FA, validation pattern HTML          |
| Révision complète implémentation 2FA                                      |
| README public avec captures d'écran                                       |

## v1.3.1 — 2026-05-14 ✅

| Item                                                                                                |
| --------------------------------------------------------------------------------------------------- |
| Recherche artiste : Deezer remplace MusicBrainz (IP SFR blacklistée Cloudflare), accents normalisés |
| Fix affichage pays dans suggestions artiste                                                         |
| Fix cycle de dépendances `core` ↔ `sources`                                                         |
| CVE Kysely — override `>= 0.28.17` (GHSA-pv5w-4p9q-p3v2)                                            |
| Fix résilience worker : AbortSignal.timeout, retry cron, pagination TM, artiste Eventim             |
| Fix sécurité pentest + `update.sh` + matches orphelins                                              |
| Mise à jour dépendances patch/minor + pnpm 11.1.1                                                   |

## v1.4.0 — 2026-05-23 ✅

| Item                                                                         |
| ---------------------------------------------------------------------------- |
| CVE : mise à jour @sveltejs/kit 2.60.1 + svelte 5.55.7 (GHSA-77vg-94rm-hx3p) |
| Fix nettoyage doublons URL dans le worker (itération RowList)                |
