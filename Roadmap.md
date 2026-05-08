# Roadmap

## Fonctionnalités implémentées

### Sources de données

- Ticketmaster Discovery v2 (artiste + région + salle)
- Eventim France (artiste + région)
- Dédoublonnage inter-sources (passe exacte + fuzzy + index salle)
- Resolver noms canoniques (MusicBrainz + Deezer, cache Redis 7j)
- Bandsintown — abandonné (HTTP 401 depuis avril 2026, free tier inaccessible)
- Shotgun.live, Dice.fm — abandonnés (hors scope, décision #19)

### Gestion du catalogue

- Suivi d'artistes (recherche MusicBrainz + DB)
- Suivi de salles (recherche Ticketmaster + saisie libre)
- Fetch automatique au suivi + cron toutes les 2h
- Purge quotidienne des concerts passés (> 7 jours)
- Bouton "Masquer" sur l'accueil (concert exclu de `/`, visible dans chip Masqués)
- Statuts concerts — badges Complet / Annulé / Reporté, filtres par statut
- Bouton "Relancer les fetches" dans /admin (force un fetch immédiat)

### Interface

- `/` — Accueil, concerts des artistes suivis, regroupement en tournées, bouton Masquer
- `/spectacles` — Mes concerts (artistes + salles suivis), filtres multiples, chip Masqués/Réafficher
- `/decouverte` — Tous les concerts en base, filtres par département, bannière fetch
- `/artistes`, `/salles` — Gestion du catalogue suivi
- `/parametres` — 5 sections : Mon compte, Recherche de concerts, Notifications, Apparence, Export/Import JSON
- `/admin` — Invitation utilisateurs, modification/suppression, réinit MDP, quota API TM, stats, configuration clés, bouton Relancer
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
- CSP via nonce (svelte.config.js), COOP/CORP (SvelteKit), headers communs (NPM)
- Suppression de compte RGPD (art. 17, cascade FK)

### Notifications

- Email invitation (Resend)
- Reset de mot de passe par email
- Digest concerts (jamais / temps_réel / quotidien, filtre artistes/salles)
- Web Push (opt-in `/parametres`, clés VAPID dans `app_config`)

### Observabilité

- Logs auth : connexions réussies/échouées via hook Better Auth
- Logs worker : durée jobs, inserts vs updates, pages max, cache MB/Deezer, erreurs Eventim
- Quota TM : log sur 429, historique Redis (100 entrées)
- Concurrence BullMQ à 1 — évite les pics >5 req/s sur TM

### Infrastructure

- Monorepo pnpm workspaces (web + worker + core + sources)
- Pipeline Woodpecker CI/CD (test → typecheck → deploy sur push main)
- Backups automatiques quotidiens (pg_dump + NAS bind mount)
- Rollback automatique sur échec de déploiement
- Page de maintenance statique (502/503/504 via NPM)
- Clés API configurables depuis `/admin` (table `app_config`, chiffrement AES-256-GCM)
- PWA : manifest + service worker + push
- Node 24 LTS

### Tests

- Unitaires (Vitest) : core, sources, worker — mocks DB, tournent en CI
- Fonctionnels SvelteKit (Vitest) : `load`/`actions` sans navigateur, mocks Drizzle
- Intégration worker (Vitest) : PostgreSQL + Redis réels via tunnel SSH vers LXC dev
- E2E Playwright : Chromium sur app déployée sur LXC dev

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

## v1.2.1 — Mai 2026 ✅

### Fonctionnalités

| #    | Item                                                                      |
| ---- | ------------------------------------------------------------------------- |
| #193 | Statuts concerts — badges Complet/Annulé/Reporté, filtres par statut      |
| #192 | Noms d'artistes canoniques — fix resolver pour shows non-musicaux + casse |
| #195 | Bouton "Relancer les fetches" dans /admin                                 |
| #141 | Changement du mail de contact depuis /parametres                          |
| #142 | Désactivation des emails si RESEND_API_KEY absente                        |

### Corrections de bugs

| #    | Item                                                                             |
| ---- | -------------------------------------------------------------------------------- |
| #215 | Notifications email jamais envoyées (RESEND_API_KEY) + marquage notifié trop tôt |
| #210 | Déconnexion : goto('/login') non atteint si signOut() lève                       |
| #209 | Paramètres : import fusionner ignorait le plafond existants + nouveaux           |
| #208 | Admin : lien reset invalide si PUBLIC_BASE_URL non configurée                    |
| #207 | Mes artistes/salles : toast post-suppression manquant                            |
| #206 | Mes salles : doublon non détecté à l'ajout                                       |
| #205 | Mes artistes : doublon non détecté à l'ajout                                     |
| #204 | Découverte : état vide budget, chip Mes depts, lien Réinitialiser                |
| #203 | Découverte : labels catégories bruts au lieu des libellés traduits               |
| #202 | Accueil : message vide incorrect quand les filtres expliquent le résultat        |
| #201 | Accueil : chips Complet/Annulé masquées à tort                                   |
| #200 | Mes spectacles : chip Masqués perd les autres filtres                            |
| #199 | Filtre budget : comparaison lexicographique sur colonne text                     |
| #198 | Mes spectacles : état vide incorrect selon filtre catégorie/genre                |
| #197 | Filtre catégorie inopérant (TM retourne locale=fr)                               |
| #196 | Accueil : limite de 50 concerts supprimée                                        |
| #182 | Setup : URL publique en première position                                        |

### Observabilité

| #    | Item                                                                     |
| ---- | ------------------------------------------------------------------------ |
| #216 | Logs auth : connexions réussies/échouées via hook Better Auth            |
| #214 | Logs worker enrichis : durée, inserts/updates, cache, pages max, erreurs |
| #213 | Quota TM : log 429, historique Redis, concurrence BullMQ réduite à 1     |

### Sécurité et infrastructure

| #    | Item                                                                   |
| ---- | ---------------------------------------------------------------------- |
| #212 | Score Mozilla Observatory C → A (CSP nonce, COOP/CORP, séparation NPM) |
| #211 | Migration Node 22 → Node 24 LTS                                        |

### Tests

| #    | Item                                                   |
| ---- | ------------------------------------------------------ |
| #165 | Tests fonctionnels SvelteKit : 28 tests load/actions   |
| #163 | Tests d'intégration worker : 16 tests PG + Redis réels |
| #164 | Tests E2E Playwright : 16 tests sur app déployée       |

---

## v1.2.2 — Livré 2026-05-02

| #    | Item                                                                       |
| ---- | -------------------------------------------------------------------------- |
| #229 | TM : correction faux positif quota 429, fenêtre 6 mois fetch région/salle  |
| #230 | Départements : rayon automatique par bounding box, suppression `rayonKm`   |
| #237 | Statuts : chip unique « Indisponibles », `rescheduled` toujours visible    |
| #238 | Filtres : auto-submit des selects + bouton Rechercher                      |
| #240 | TM : correction 429 burst rate limit sur les fetchSalle séquentiels        |
| #241 | TM : NB_PAGES_MAX 5 → 7 pages                                              |
| #242 | Normalisation : rejet propre des `artiste_norm` vides (scripts non-latins) |
| #243 | Normalisation : rejet propre des séparateurs `– – –` et `+`                |

## v1.2.3 — Livré 2026-05-05

Bugfixes et améliorations post-v1.2.2.

| #    | Item                                                                                    |
| ---- | --------------------------------------------------------------------------------------- |
| #254 | Sécurité : headers de fallback SvelteKit (X-Frame-Options, X-Content-Type-Options…)     |
| #255 | BullMQ : retry strategy (3 tentatives, backoff exponentiel) sur les jobs utilisateur    |
| #256 | BullMQ : concurrence réduite à 2 (3 causait des 429 TM en collision fetch:region+salle) |
| #258 | CI : typecheck sur toutes les branches + `pnpm audit --audit-level=high`                |
| #259 | Redis : lectures `lireConfig` parallèles (Promise.all)                                  |
| #260 | PostgreSQL : pool max 20 connexions                                                     |
| #261 | Worker : healthcheck Redis au démarrage                                                 |
| #262 | Tests : déduplication intra-lot + seuil similarité artiste (persister + core)           |
| #263 | Persistance : TAILLE_LOT 50 → 500 (3 aller-retours DB au lieu de 28)                    |
| #264 | Sources : `AbortSignal.timeout()` + cache mémoire `lireConfig`                          |
| #266 | Observabilité : correlation ID UUID v4 pour tracer les flux inter-jobs dans les logs    |
| #268 | Déduplication intra-lot dans `reconcilierSalles` (doublon salle même batch)             |

## v1.3.0 — En cours

| #    | Statut | Item                                                                     |
| ---- | ------ | ------------------------------------------------------------------------ |
| #110 | —      | Configurer la page de maintenance dans NPM (action manuelle)             |
| #170 | —      | Email OVH — domaine `strapontin.kwaite.fr` comme CONTACT_EMAIL           |
| #245 | ✓      | Notifications : ne pas notifier pour des concerts hors vente (`offsale`) |
| #246 | ✓      | Notifications push : améliorer la navigation au clic                     |
| #247 | ✓      | Déploiement : renforcer la résilience de `update.sh`                     |
| #248 | ✓      | Refonte page d'aide en cards compactes                                   |
| #249 | ✓      | Ouverture du dépôt public sur Codeberg                                   |
| #250 | —      | Double authentification TOTP                                             |
| #251 | ✓      | Compatibilité IPv6                                                       |
| #252 | —      | Admin : logs système Redis                                               |
| #253 | —      | Admin : refonte en onglets + activité utilisateur                        |
| #267 | ✓      | Worker : priorisation quota Ticketmaster                                 |

## v1.4.0 — À planifier
