# Roadmap

## v2.0.0 — En cours (branche `v2`)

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
- `BetterAuthPasswordEncoder` : re-hash transparent scrypt → bcrypt au premier login

---

## v1 — Historique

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

| #    | Item                                                              |
| ---- | ----------------------------------------------------------------- |
| #65  | Bandsintown 401 — désactivé                                       |
| #37  | Doublons inter-jobs — corrigé                                     |
| #118 | Fiabilité noms canoniques artistes/salles (fix dédup + Deezer)    |

## v1.2 — Avril 2026 ✅

| #    | Item                                                                            |
| ---- | ------------------------------------------------------------------------------- |
| #30  | Notifications Web Push (opt-in `/parametres`, clés VAPID dans `app_config`)     |
| #44  | Masquer un concert depuis l'Accueil                                             |
| #119 | Modification et suppression de compte utilisateur                               |
| #120 | Suppression de compte RGPD (art. 17, cascade FK)                                |
| #140 | Choix du contenu des notifications email (artistes / salles)                    |
| #143 | Clés API configurables depuis `/admin` (AES-256-GCM)                            |
| #174 | Formulaire de signalement dans `/aide`                                          |

## v1.2.1 — Mai 2026 ✅

| #    | Item                                                                      |
| ---- | ------------------------------------------------------------------------- |
| #193 | Statuts concerts — badges Complet/Annulé/Reporté, filtres par statut      |
| #212 | Score Mozilla Observatory C → A (CSP nonce, COOP/CORP)                    |

## v1.2.2 — Livré 2026-05-02 ✅

| #    | Item                                                                       |
| ---- | -------------------------------------------------------------------------- |
| #230 | Départements : rayon automatique par bounding box, suppression `rayonKm`   |
| #237 | Statuts : chip unique « Indisponibles », `rescheduled` toujours visible    |
| #238 | Filtres : auto-submit des selects + bouton Rechercher                      |

## v1.2.3 — Livré 2026-05-05 ✅

| #    | Item                                                                                    |
| ---- | --------------------------------------------------------------------------------------- |
| #254 | Sécurité : headers de fallback                                                          |
| #256 | BullMQ : concurrence réduite à 2                                                        |
| #260 | PostgreSQL : pool max 20 connexions                                                     |

## v2.0.0 — À planifier (Phase 9)

- Merge branche `v2` → `main`
- Mise à jour pipeline Woodpecker (Maven, pas pnpm)
- Migration données prod (LXC 113) via `scripts/migrate_data.sql`
- Validation checklist complète en prod
