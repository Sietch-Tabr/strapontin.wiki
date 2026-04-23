# Roadmap

## Fonctionnalités implémentées

### Sources de données

- Ticketmaster Discovery v2 (artiste + région + salle)
- Bandsintown (artiste) — en erreur 401 (#65)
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
- `/parametres` — 4 sections : Mon compte, Recherche de concerts, Apparence, Export/Import JSON
- `/admin` — Invitation utilisateurs, quota API TM, stats actualisations
- `/aide` — Guide d'utilisation, RGPD, licence MIT
- `/changelog` — Nouveautés par version
- Vue cartes (défaut) + vue tableau (desktop)
- Thème clair/sombre sans FOUC (cookie côté serveur)
- Toasts de feedback pour les actions utilisateur
- Notifications SSE fin de fetch région sur `/decouverte`

### Infrastructure

- Monorepo pnpm workspaces
- Pipeline Woodpecker CI/CD (push main → typecheck → deploy LXC)
- Backups automatiques quotidiens (pg_dump + NAS)
- Auth invite-only (Better-Auth, username/password, first-login flow)
- Schéma PostgreSQL — migration initiale unique `0000_initial.sql`
- robots.txt + headers de sécurité HTTP
- Stratégie de mise à jour OS : `unattended-upgrades` + `system-update.sh`
- Page de maintenance statique (502/503/504 via NPM)
- Rollback automatique sur échec de déploiement (`update.sh`)

## v1.0 — Avril 2026 (livré)

Première version publique. Déploiement validé de bout en bout sur LXC Proxmox.

## v1.1 — Jalon actif

| #    | Item                                                              |
| ---- | ----------------------------------------------------------------- |
| #65  | Bandsintown 401 — désactiver ou remplacer                         |
| #115 | LXC de développement dédié                                        |
| #118 | Fiabilité noms canoniques artistes/salles (fix dédup + MB+Deezer) |

## v1.2

| #    | Item                                                              |
| ---- | ----------------------------------------------------------------- |
| #19  | Nouvelles sources : Shotgun.live, Dice.fm                         |
| #22  | Gestion inscription/désinscription emails                         |
| #23  | Notifications email (Resend) — invitation + concerts              |
| #26  | Remontée de bugs/suggestions par les utilisateurs                 |
| #30  | PWA                                                               |
| #44  | Masquer un concert dans la liste                                  |
| #53  | Reset de mot de passe par email                                   |
| #110 | Configurer la page de maintenance dans NPM                        |
| #116 | Portabilité de l'installation — paramétrage par variables         |
| #117 | Sécurité : ORIGIN + proxy de confiance + headers defense-in-depth |
| #119 | Gestion complète des utilisateurs en page admin                   |
| #120 | Suppression de compte par l'utilisateur (RGPD art. 17)            |

## Points ouverts

- **Stratégie de déploiement** : évaluer si Woodpecker + SSH est justifié, ou si une release Codeberg + webhook (ou SSH manuel depuis le Mac) est plus simple.
