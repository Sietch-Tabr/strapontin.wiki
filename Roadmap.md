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

### Infrastructure

- Monorepo pnpm workspaces
- Pipeline Woodpecker CI/CD (push main → deploy LXC)
- Backups automatiques quotidiens (pg_dump + NAS)
- Auth invite-only (Better-Auth, email/password)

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
