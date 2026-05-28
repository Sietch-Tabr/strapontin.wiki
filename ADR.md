# Décisions d'architecture (ADR)

Format : contexte → décision → alternatives considérées → conséquences.

---

## ADR-001 — SvelteKit comme framework full-stack _(supersédé par ADR-007)_

**Contexte**
Besoin d'un frontend SSR et d'une API backend dans le même projet.

**Décision**
SvelteKit unifie le frontend (composants Svelte), le SSR (`+page.server.ts`), et les API routes dans un seul process Node.js.

**Conséquences**
Un seul service systemd pour le web. Contrainte : le langage du serveur est imposé par le framework frontend (TypeScript/Node.js).

**Statut** : supersédé par ADR-007 (migration Java). La v1 SvelteKit reste en production jusqu'à la Phase 9.

---

## ADR-002 — BullMQ + Redis pour les jobs background _(supersédé par ADR-007)_

**Contexte**
Les appels API externes ne doivent jamais bloquer le frontend. Ils doivent s'exécuter en arrière-plan, de manière fiable, avec retry en cas d'échec.

**Décision**
BullMQ (queue persistée dans Redis) + un worker Node.js séparé (`apps/worker/`).

**Conséquences**
Deux processes séparés à gérer. Redis requis en production.

**Statut** : supersédé par ADR-007. Remplacé par Quartz Scheduler (persistance dans PostgreSQL, sans Redis).

---

## ADR-003 — Monorepo pnpm workspaces _(supersédé par ADR-007)_

**Contexte**
La logique métier et les clients API doivent être partagés entre le worker et le serveur web sans duplication.

**Décision**
pnpm workspaces avec packages `apps/web`, `apps/worker`, `packages/core`, `packages/sources`.

**Statut** : supersédé par ADR-007. Remplacé par un monorepo Maven avec modules `core`, `sources`, `web`, `worker`.

---

## ADR-004 — PostgreSQL plutôt que SQLite

**Contexte**
Choix de la base de données pour un projet personnel à faible trafic.

**Décision**
PostgreSQL 18. Les requêtes impliquent des JOINs multi-tables, des index composites, et des opérations de dédoublonnage. PostgreSQL offre plus de robustesse sur ces patterns.

**Alternatives considérées**

- SQLite : concurrence en écriture limitée (le worker et le serveur web écrivent simultanément)
- MySQL : moins familier, pas d'avantage sur ce cas d'usage

**Conséquences**
Service PostgreSQL requis en production. `pg_dump` pour les backups.

---

## ADR-005 — Authentification invite-only

**Contexte**
L'application est personnelle. Pas besoin d'inscription publique ni d'OAuth.

**Décision**
Authentification email/password uniquement. L'admin crée les comptes manuellement. Pas de page d'inscription publique. `/setup` pour le premier compte (désactivé ensuite).

**v1** : Better-Auth (Node.js).
**v2** : Spring Security 7 + Spring Session JDBC, `BCryptPasswordEncoder`. `BetterAuthPasswordEncoder` pour re-hasher les anciens comptes scrypt au premier login.

**Conséquences**
Sessions persistantes JDBC — survivent aux redémarrages sans Redis.

---

## ADR-006 — Pas de Turborepo

**Contexte**
Décision lors de la mise en place du monorepo v1.

**Décision**
pnpm workspaces seul, sans Turborepo.

**Raison**
Turborepo ajoute de la complexité pour 2 apps et 2 packages sans gain réel sur ce projet.

**Statut** : toujours valide dans le monorepo Maven v2 (pas de Gradle Multi-Project ni d'outil de cache de build).

---

## ADR-007 — Migration backend Java (Spring Boot 4) _(supersède ADR-001, 002, 003)_

**Contexte**
La v1 SvelteKit/Node.js nécessite Redis pour les jobs (BullMQ), Better-Auth pour les sessions, et Drizzle pour l'ORM. La stack est fonctionnelle mais complexe à maintenir : 3 dépendances critiques (Redis, BullMQ, Better-Auth) dont deux à faible stabilité d'API. La migration vers Java permet d'utiliser une stack plus consolidée pour un projet à durée de vie longue.

**Décision**
Réécriture complète du backend en Java 25 / Spring Boot 4. Le frontend Thymeleaf remplace SvelteKit pour le rendu SSR. Les jobs background sont gérés par Quartz Scheduler (persistance DB). Spring Security 7 remplace Better-Auth. Flyway remplace Drizzle.

**Alternatives considérées**

- Continuer Node.js : acceptable mais Redis + BullMQ ajoutent un composant d'infrastructure non nécessaire pour une instance monoutilisateur
- Go (Gin + sqlc) : viable mais moins d'écosystème intégré pour les jobs cron, la sécurité, et les migrations DB
- Kotlin (Ktor) : bonne option mais moins de bibliothèques prêtes à l'emploi pour l'auth et les jobs

**Conséquences**

- Redis supprimé — Quartz persiste dans PostgreSQL
- BullMQ supprimé — remplacé par Quartz Scheduler
- Better-Auth supprimé — remplacé par Spring Security 7
- Drizzle supprimé — remplacé par `NamedParameterJdbcTemplate` + Flyway
- SvelteKit supprimé — remplacé par Thymeleaf + Layout Dialect
- Deux services Java (`strapontin-java-web` port 8080, `strapontin-java-worker` port 8081)
- Monorepo Maven : modules `core`, `sources`, `web`, `worker`
- Données v1 migrées via `scripts/migrate_data.sql` (dblink PostgreSQL)

---

## ADR-008 — Suppression de Turbo Drive (navigation standard)

**Contexte**
En v2.0.x, Turbo Drive (Hotwired) était utilisé pour simuler une navigation SPA : à chaque clic sur un lien, Turbo interceptait la requête et remplaçait le `<body>` via AJAX sans recharger la page. Cette approche a causé des bugs récurrents et des contournements coûteux :

- La pseudo-classe CSS `:target` n'est pas mise à jour par le remplacement de body Turbo → migration forcée vers une gestion de classe `.actif` en JS
- Les scripts et IIFE ne se ré-exécutent pas après une navigation Turbo → multiplication des listeners `turbo:load`
- La section push PWA restait vide après navigation → IIFE → named function rebindée à `turbo:load`
- Les dialogs iOS restaient ouverts entre pages → listener `turbo:before-visit` spécifique

**Décision**
Suppression complète de Turbo Drive en v2.0.4. Navigation standard (rechargement de page complet). `DOMContentLoaded` se déclenche à chaque chargement de page — comportement identique à `turbo:load` sans les effets de bord.

**Alternatives considérées**

- HTMX — mise à jour chirurgicale de fragments, plus explicite que Turbo. Option retenue pour une future migration vers une navigation sans rechargement si le besoin se confirme (voir #420 — analyse d'impact React)
- Turbo Frames — primitives Turbo plus granulaires que Drive, mais reste dans l'écosystème Rails avec support Java limité
- React + Vite SPA — meilleure UX PWA mais rupture architecturale complète (session → JWT, refonte du frontend)

**Conséquences**

- `turbo.js` supprimé du layout
- Tous les `data-turbo="false"` et `data-turbo-permanent` supprimés des templates
- `turbo:load` → `DOMContentLoaded` dans `app.js`
- Rechargement complet à chaque navigation (imperceptible avec cache navigateur sur serveur local/réseau)
- CSS `.actif` géré en JS pour les onglets (pattern conservé, désormais plus lisible sans Turbo)

**Statut** : en production depuis v2.0.4.

---

## Bilan v1 (SvelteKit / Node.js)

La v1 a été en production d'avril à mai 2026 (LXC 113, `192.168.20.79`). Elle a servi de base pour valider le domaine métier (sources de données, dédoublonnage, notifications) avant la réécriture Java.

| Composant v1    | Décision initiale     | Raison du remplacement                                                        |
| --------------- | --------------------- | ----------------------------------------------------------------------------- |
| SvelteKit       | Framework SSR Node.js | Couplage fort frontend/backend ; Java plus adapté à la durée de vie du projet |
| BullMQ + Redis  | Queue persistée       | Redis = infra supplémentaire ; Quartz suffit avec PostgreSQL                  |
| Better-Auth     | Auth Node.js          | API instable ; Spring Security 7 plus robuste et mieux documenté              |
| Drizzle ORM     | ORM TypeScript        | Spring Data JDBC + Flyway offrent plus de contrôle sur le schéma              |
| pnpm workspaces | Monorepo JS           | Maven monorepo mieux adapté à Java multi-modules                              |

Les données de la v1 sont migrées via `scripts/migrate_data.sql` (dblink PostgreSQL LXC 113 → 115).
