# Roadmap

## Fonctionnalités implémentées

### Sources de données

- Ticketmaster Discovery v2 (artiste + région + salle)
- Bandsintown (artiste)
- Eventim France (artiste + région)
- Dédoublonnage inter-sources (passe exacte + fuzzy)

### Gestion du catalogue

- Suivi d'artistes (recherche MusicBrainz + DB)
- Suivi de salles (recherche Ticketmaster + saisie libre)
- Fetch automatique au suivi + cron toutes les 2h
- Purge quotidienne des concerts passés (> 7 jours)

### Interface

- `/` — Accueil, concerts des artistes suivis, regroupement en tournées
- `/spectacles` — Mes concerts (artistes + salles suivis), filtres multiples
- `/decouverte` — Tous les concerts en base, filtres par département
- `/artistes`, `/salles` — Gestion du catalogue suivi
- `/parametres` — Préférences, export/import JSON, thème
- `/admin` — Gestion des comptes utilisateurs, quota API
- Vue cartes (défaut) + vue tableau (desktop)
- Thème clair/sombre sans FOUC (cookie côté serveur)
- Toasts de feedback pour les actions utilisateur
- Notifications SSE fin de fetch région sur `/decouverte`

### Infrastructure (v0.80 — système)

- Monorepo pnpm workspaces
- Pipeline Woodpecker CI/CD (push main → deploy LXC)
  - Step `typecheck` (svelte-check + tsc --noEmit) bloque le déploiement en cas d'erreur TypeScript
- Backups automatiques quotidiens (pg_dump + NAS)
- Auth invite-only (Better-Auth, email/password)
- Schéma PostgreSQL figé — migration initiale unique `0000_*` (v1)
- robots.txt + headers de sécurité HTTP (no-index, CSP, HSTS…)
- Licence définie
- Stratégie de mise à jour OS du LXC : `unattended-upgrades` (sécurité uniquement) + `scripts/system-update.sh` (snapshot Proxmox → apt upgrade → healthcheck)

## Jalon en cours — v0.90 (revue globale)

| # | Titre |
|---|---|
| #41 | Erreurs silencieuses : logger les échecs Redis et les cas catch vides |
| #38 | Bug : rowCount undefined dans purger:concerts |
| #25 | Analyse des logs de prod avant la v1 |
| #24 | Configuration du conteneur Proxmox |
| #18 | Revue de code |
| #16 | Audit UI/UX |
| #14 | Test de sécurité |
| #10 | RGPD |
| #9 | Création d'une page d'aide et d'infos |
| #6 | Optimiser les appels aux API externes |

## Phase 2

| Fonctionnalité      | Notes                                                                                |
| ------------------- | ------------------------------------------------------------------------------------ |
| Notifications email | Resend — colonne `notificationsEmail` déjà en DB, rien envoyé côté worker            |
| Shotgun.live        | Playwright + API interne JSON (Vercel bot protection contournée via session browser) |

## Phase 3

| Fonctionnalité | Notes               |
| -------------- | ------------------- |
| Dice.fm        | Scraping Playwright |

## Abandonné

| Source          | Raison                                                |
| --------------- | ----------------------------------------------------- |
| Fnac Spectacles | Cloudflare JS challenge, timeout même avec Playwright |

## Points ouverts

- **Stratégie de déploiement** : évaluer si Woodpecker + SSH est justifié, ou si une release Codeberg + webhook (ou SSH manuel depuis le Mac) est plus simple. Woodpecker ajoute de la complexité pour un gain limité sur un projet personnel.
