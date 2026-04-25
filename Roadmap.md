# Roadmap

## Fonctionnalités implémentées

### Sources de données

- Ticketmaster Discovery v2 (artiste + région + salle)
- Eventim France (artiste + région)
- Dédoublonnage inter-sources (passe exacte + fuzzy + index salle)
- Resolver noms canoniques (MusicBrainz + Deezer, cache Redis 7j)
- Bandsintown — abandonné (HTTP 401 depuis avril 2026, free tier inaccessible)

### Gestion du catalogue

- Suivi d'artistes (recherche MusicBrainz + DB)
- Suivi de salles (recherche Ticketmaster + saisie libre)
- Fetch automatique au suivi + cron toutes les 2h
- Purge quotidienne des concerts passés (> 7 jours)
- Bouton "Masquer" sur l'accueil (concert exclu de `/`, visible dans chip Masqués)

### Interface

- `/` — Accueil, concerts des artistes suivis, regroupement en tournées, bouton Masquer
- `/spectacles` — Mes concerts (artistes + salles suivis), filtres multiples, chip Masqués/Réafficher
- `/decouverte` — Tous les concerts en base, filtres par département, bannière fetch
- `/artistes`, `/salles` — Gestion du catalogue suivi
- `/parametres` — 5 sections : Mon compte, Recherche de concerts, Notifications, Apparence, Export/Import JSON
- `/admin` — Invitation utilisateurs, modification/suppression, réinit MDP, quota API TM, stats, configuration clés
- `/aide` — Guide d'utilisation, RGPD, licence MIT
- `/changelog` — Nouveautés par version
- Vue cartes (défaut) + vue tableau (desktop)
- Thème clair/sombre/auto sans FOUC (cookie + DB)
- Logo + favicon (S blanc sur fond sombre)

### Authentification et sécurité

- Auth invite-only (Better-Auth, username/password)
- First-login flow (changement identifiants obligatoire)
- Rate limiting login (5 tentatives / 15 min)
- ORIGIN check + proxy de confiance + CSRF + headers sécurité HTTP
- Suppression de compte RGPD (art. 17, cascade FK)

### Notifications

- Email invitation (Resend)
- Reset de mot de passe par email
- Digest concerts (jamais / temps_réel / quotidien, filtre artistes/salles)
- Web Push (opt-in `/parametres`, clés VAPID dans `app_config`)

### Infrastructure

- Monorepo pnpm workspaces (web + worker + core + sources)
- Pipeline Woodpecker CI/CD (typecheck → deploy sur push main)
- Backups automatiques quotidiens (pg_dump + NAS bind mount)
- Rollback automatique sur échec de déploiement
- Page de maintenance statique (502/503/504 via NPM)
- Clés API configurables depuis `/admin` (table `app_config`, chiffrement AES-256-GCM)
- PWA : manifest + service worker + push

---

## v1.0 — Avril 2026 ✅

Première version publique. Déploiement validé de bout en bout sur LXC Proxmox.

## v1.1 — Terminé ✅

| #    | Item                                                              |
| ---- | ----------------------------------------------------------------- |
| #65  | Bandsintown 401 — désactivé                                       |
| #37  | Doublons inter-jobs — corrigé                                     |
| #118 | Fiabilité noms canoniques artistes/salles (fix dédup + MB+Deezer) |

## v1.2 — Jalon actif

### Infrastructure

| #    | Item                                                        |
| ---- | ----------------------------------------------------------- |
| #110 | Configurer la page de maintenance dans NPM                  |
| #115 | LXC de développement dédié                                  |
| #116 | Portabilité de l'installation — paramétrage par variables   |

### Tests (bloqués sur #115)

| #    | Item                                                                          |
| ---- | ----------------------------------------------------------------------------- |
| #163 | Tests d'intégration worker (cron, persister, reconcilier) — Redis + PG réels |
| #164 | Tests E2E Playwright — BDD léger, scénarios métier                            |
| #165 | Tests fonctionnels routes SvelteKit (actions/load sans navigateur)            |

### Nouvelles sources

| #   | Item                                   |
| --- | -------------------------------------- |
| #19 | Shotgun.live + Dice.fm                 |

### Qualité

| #    | Item                        |
| ---- | --------------------------- |
| #137 | Suivi faux positifs TM      |
