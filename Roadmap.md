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

## v1.2 — Avril 2026 ✅

### Infrastructure et qualité

| #    | Item                                                                          |
| ---- | ----------------------------------------------------------------------------- |
| #115 | LXC de développement dédié                                                    |
| #116 | `provision.sh` unifié — `--env prod\|dev`, portable                           |
| —    | Clé SSH Woodpecker générée automatiquement au provisioning                    |
| —    | CI pnpm stabilisé — store workspace, suppression `package-import-method=copy` |
| #191 | Fix invitation : username hex + signUpEmail via Better Auth (normalisation)   |
| —    | Better Auth : URL auto-détectée depuis la requête                             |

### Fonctionnalités

| #    | Item                                                                            |
| ---- | ------------------------------------------------------------------------------- |
| #30  | Notifications Web Push (opt-in `/parametres`, clés VAPID dans `app_config`)     |
| #30  | PWA — application installable (manifest + service worker)                       |
| #44  | Masquer un concert depuis l'Accueil                                             |
| #122 | Logo et favicon                                                                 |
| #140 | Choix du contenu des notifications email (artistes / salles)                    |
| #143 | Clés API configurables depuis `/admin` (AES-256-GCM, sans accès au serveur)     |
| #119 | Modification et suppression de compte utilisateur                               |
| #120 | Suppression de compte RGPD (art. 17, cascade FK)                                |
| #172 | Déclenchement des workers après sauvegarde de la clé Ticketmaster dans `/admin` |
| #173 | Auto-save rayon, filtre disponibles et notifications dans `/parametres`         |
| #174 | Formulaire de signalement dans `/aide` (overlay, canevas pré-rempli)            |
| —    | Pré-remplissage de l'URL au `/setup` depuis l'origin de la requête              |
| —    | Génération VAPID automatique au premier `/setup`                                |
| —    | Validation des clés de configuration avec appel API de vérification             |

---

## v1.3 — À planifier

| #    | Item                                                                         |
| ---- | ---------------------------------------------------------------------------- |
| #110 | Configurer la page de maintenance dans NPM (action manuelle UI)              |
| #163 | Tests d'intégration worker (cron, persister, reconcilier) — Redis + PG réels |
| #164 | Tests E2E Playwright — BDD léger, scénarios métier                           |
| #165 | Tests fonctionnels routes SvelteKit (actions/load sans navigateur)           |
| —    | Shotgun.live (Playwright + API interne)                                      |
| —    | Dice.fm (scraping Playwright)                                                |
