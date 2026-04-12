# Décisions d'architecture (ADR)

Format : contexte → décision → alternatives considérées → conséquences.

---

## ADR-001 — SvelteKit comme framework full-stack

**Contexte**
Besoin d'un frontend SSR (pas de FOUC sur le thème, données pré-rendues) et d'une API backend dans le même projet.

**Décision**
SvelteKit unifie le frontend (composants Svelte), le SSR (`+page.server.ts`), et les API routes (`+server.ts`) dans un seul process Node.js.

**Alternatives considérées**

- React + Next.js : plus lourd, ecosystème plus verbeux
- Svelte + Express séparé : deux processes à maintenir, pas de partage de types natif
- Vue + Nuxt : viable mais moins familier

**Conséquences**
Le frontend et le backend partagent les types TypeScript. Un seul service systemd pour le web (`strapontin-web`). Contrainte : le langage du serveur est imposé par le framework frontend (TypeScript/Node.js).

---

## ADR-002 — BullMQ + Redis pour les jobs background

**Contexte**
Les appels API externes (Ticketmaster, Bandsintown, Eventim) ne doivent jamais bloquer le frontend. Ils doivent s'exécuter en arrière-plan, de manière fiable, avec retry en cas d'échec.

**Décision**
BullMQ (queue persistée dans Redis) + un worker Node.js séparé (`apps/worker/`). Les jobs survivent aux redémarrages, les retries sont configurables, la queue est observable.

**Alternatives considérées**

- Cron systemd simple : pas de retry, pas d'observabilité, pas de déduplication de jobs
- `node-cron` dans le process web : mélange responsabilités, risque de surcharge mémoire
- Inngest / Trigger.dev : dépendance cloud, non justifiée pour un usage personnel

**Conséquences**
Deux processes séparés à gérer (`strapontin-web` + `strapontin-worker`). Redis requis en production. Dépendance à BullMQ v5 (contrainte sur le format des `jobId` : pas de `:`).

---

## ADR-003 — Monorepo pnpm workspaces

**Contexte**
La logique métier (dédoublonnage, normalisation) et les clients API (sources) doivent être partagés entre le worker et le serveur web sans duplication.

**Décision**
pnpm workspaces avec trois packages : `apps/web`, `apps/worker`, `packages/core`, `packages/sources`. Les imports cross-packages sont résolus nativement par pnpm.

**Alternatives considérées**

- Turborepo : ajoute de la complexité (cache, pipelines) non justifiée pour 2 apps
- Dépôts séparés : duplication de code, synchronisation difficile
- Tout dans `apps/web` : mélange des responsabilités, worker ne peut pas importer proprement

**Conséquences**
Un seul `pnpm install` à la racine. Les migrations Drizzle sont dans `packages/core` (source de vérité du schéma). Légère complexité de configuration TypeScript (`tsconfig` par package).

---

## ADR-004 — PostgreSQL plutôt que SQLite

**Contexte**
Choix de la base de données pour un projet personnel à faible trafic.

**Décision**
PostgreSQL 18. Les requêtes impliquent des JOINs multi-tables (`user_matches` × `concerts` × `user_artistes`), des index composites, et des opérations de dédoublonnage. PostgreSQL offre plus de robustesse sur ces patterns.

**Alternatives considérées**

- SQLite : suffisant pour le volume, mais concurrence en écriture limitée (le worker et le serveur web écrivent simultanément), pas de types natifs aussi riches
- MySQL : moins familier, pas d'avantage sur ce cas d'usage

**Conséquences**
Service PostgreSQL requis en production (géré par systemd dans le LXC). `pg_dump` pour les backups (doit être exécuté en tant que `postgres`). Légèrement plus lourd qu'SQLite sur le LXC 2 Go.

---

## ADR-005 — Authentification invite-only (Better-Auth)

**Contexte**
L'application est personnelle. Pas besoin d'inscription publique ni d'OAuth.

**Décision**
Better-Auth avec email/password uniquement. L'admin crée les comptes manuellement. Pas de page d'inscription publique. `/setup` pour le premier compte (désactivé ensuite).

**Alternatives considérées**

- Auth.js (NextAuth) : orienté Next.js, moins adapté à SvelteKit
- Lucia : déprécié
- Implémentation maison : risque sécurité, maintenance

**Conséquences**
La variable `BETTER_AUTH_SECRET` doit être sourcée avant le build (Better-Auth s'initialise au démarrage). Les tables auth sont gérées par la lib — ne pas les modifier manuellement.

---

## ADR-006 — Pas de Turborepo

**Contexte**
Décision lors de la mise en place du monorepo.

**Décision**
pnpm workspaces seul, sans Turborepo.

**Raison**
Turborepo apporte un cache de build et des pipelines de tâches parallèles. Pour 2 apps et 2 packages, le gain est négligeable et la configuration ajoute une couche d'abstraction sans valeur réelle sur ce projet.

**Conséquences**
Les builds ne sont pas mis en cache entre les runs CI. Sur le LXC, `update.sh` rebuilde toujours tout — acceptable pour un projet personnel à faible fréquence de déploiement.
