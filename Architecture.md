# Architecture

## Structure du monorepo

```
strapontin/
├── apps/
│   ├── web/              ← SvelteKit (UI + API routes, port 3000)
│   └── worker/           ← BullMQ worker (fetch + normalisation)
├── packages/
│   ├── core/             ← Dédoublonnage, normalisation, filtres (logique pure)
│   │   └── migrations/   ← Migrations Drizzle
│   └── sources/          ← Clients API : Ticketmaster, Bandsintown, Eventim
├── scripts/
│   ├── provision-lxc.sh  ← Création + provisioning LXC depuis host Proxmox
│   ├── deploy.sh         ← Premier déploiement
│   ├── backup.sh         ← pg_dump + .env vers NAS
│   └── update.sh         ← Pipeline de mise à jour complète
└── archive/
    └── concert-finder-cli/  ← App Python CLI d'origine (référence)
```

## Flux de données

```
Sources externes                  Worker (BullMQ)              Frontend (SvelteKit)
─────────────────                 ───────────────              ────────────────────
Ticketmaster API    ──fetch:artiste──►
Bandsintown API     ──fetch:region──►  normalisation      DB PostgreSQL ──► routes +page.server.ts
Eventim France      ──fetch:salle──►   dédoublonnage  ◄──────────────────  jamais d'appel API direct
                                       recalcul matches
```

**Principe fondamental** : pré-fetch en arrière-plan, jamais d'appel API depuis le browser. Le frontend lit uniquement la base de données.

## Jobs BullMQ

| Job                    | Déclenchement             | Description                                                     |
| ---------------------- | ------------------------- | --------------------------------------------------------------- |
| `fetch:artiste`        | Ajout artiste + cron 2h   | Fetch TM + Bandsintown + Eventim par nom                        |
| `fetch:artistes:batch` | Cron 2h                   | Fetch TM en lots de 20 attractionIds (200 concerts/lot, paginé) |
| `fetch:region`         | Cron 2h + action manuelle | Fetch TM + Eventim par département                              |
| `fetch:salle`          | Ajout salle + cron 2h     | Fetch TM par venueId                                            |
| `recalculer:matches`   | Après chaque fetch        | Recalcule `user_matches` pour tous les users                    |
| `purger:concerts`      | Cron quotidien (minuit)   | Supprime les concerts passés depuis > 7 jours                   |

### Règle de nommage des jobId

BullMQ v5 interdit les `:` dans les `jobId`. Utiliser `__` comme séparateur :

| jobId               | Description          |
| ------------------- | -------------------- |
| `artiste__norm`     | Fetch d'un artiste   |
| `artistes__batch`   | Batch fetch artistes |
| `region__all`       | Fetch région         |
| `salle__venueId`    | Fetch d'une salle    |
| `matches__all`      | Recalcul matches     |
| `purge__YYYY-MM-DD` | Purge quotidienne    |

Les `:` dans le _type de job_ (premier argument de `queue.add`) restent acceptés.

### Retry strategy

Les jobs sont répartis en deux catégories selon leur mode de déclenchement :

**Jobs à `jobId` fixe** (cron — `artistes__batch`, `region__all`, `salle__*`, `purge__*`, `digest__*`) : retry activé avec backoff exponentiel long — une erreur réseau transitoire (timeout API, Redis momentanément indisponible) peut se résoudre en quelques minutes sans attendre le prochain cycle cron de 2h.

**Jobs à `jobId` fixe (admin/import)** — `matches__all`, `region__manuel__*` : pas de retry (déclenchés manuellement, l'utilisateur peut relancer).

**Jobs sans `jobId` fixe** (déclenchés par une action utilisateur) : retry activé — l'utilisateur s'attend à un résultat immédiat.

| Job                  | Fichier                    | Tentatives | Backoff                |
| -------------------- | -------------------------- | ---------- | ---------------------- |
| `artistes__batch`    | `cron.ts`                  | 3          | exponentiel, base 10 s |
| `region__all`        | `cron.ts`                  | 3          | exponentiel, base 10 s |
| `salle__*`           | `cron.ts`                  | 3          | exponentiel, base 10 s |
| `purge__*`           | `cron.ts`                  | 3          | exponentiel, base 10 s |
| `digest__*`          | `cron.ts`                  | 3          | exponentiel, base 10 s |
| `fetch:artiste`      | `artistes/+page.server.ts` | 3          | exponentiel, base 5 s  |
| `fetch:salle`        | `salles/+page.server.ts`   | 3          | exponentiel, base 5 s  |
| `recalculer:matches` | `salles/+page.server.ts`   | 2          | exponentiel, base 2 s  |

### Résilience réseau

Tous les appels `fetch` vers TM et Eventim portent un `AbortSignal.timeout(15_000)` — un appel suspendu sine die est tué au bout de 15 s. Le client Redis direct (`ioredis`) est configuré avec `connectTimeout: 5 000 ms`, `commandTimeout: 5 000 ms` et `maxRetriesPerRequest: 3`.

### Paramètres du Worker

| Paramètre                        | Valeur | Raison                                                                                                                                                                          |
| -------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `concurrency`                    | 2      | Traitement de 2 jobs en parallèle ; concurrency: 3 provoquait des 429 TM lors de la collision fetch:region + fetch:salle (burst > 5 req/s malgré les délais internes de 250 ms) |
| `TAILLE_LOT` (persisterConcerts) | 500    | PostgreSQL gère sans problème des transactions de 500 lignes — réduit de 28 à 3 aller-retours DB pour 1 400 concerts                                                            |

### Piège : `removeOnFail` / `removeOnComplete` + `jobId` fixe (BullMQ ≥ 5.76)

Avec `removeOnFail: { count: N }` ou `removeOnComplete: { count: N }`, le hash Redis du job persiste après complétion ou échec. Depuis BullMQ 5.76, tout appel ultérieur à `queue.add` avec le même `jobId` est ignoré silencieusement — le job ne se relance plus.

**Règle** : utiliser `removeOnFail: true` **et** `removeOnComplete: true` sur tous les jobs à `jobId` fixe (`artistes__batch`, `region__all`, `matches__all`, `salle__*`, `region__manuel__*`).

**Fix d'urgence** si les jobs sont bloqués en prod : supprimer les hashes Redis des jobs concernés puis redémarrer le worker :

```bash
redis-cli DEL bull:concerts:artistes__batch bull:concerts:region__all bull:concerts:matches__all
systemctl restart strapontin-worker
```

### Correlation ID

Chaque flux de jobs partage un `correlationId` (UUID v4) pour faciliter le traçage dans les logs pino.

| Origine                                      | Portée du correlationId                                                                                                                    |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `planifierJobsUsers()` (cron, toutes les 2h) | Tous les jobs du cycle : `fetch:artistes:batch`, `fetch:region`, `fetch:salle`, `recalculer:matches`, `purger:concerts`, `notifier:digest` |
| Ajout artiste (route `/artistes`)            | `fetch:artiste` **ou** `recalculer:matches` (selon fraîcheur des données — voir ci-dessous)                                                |
| Ajout salle (route `/salles`)                | `fetch:salle` **ou** `recalculer:matches` (selon présence tmVenueId)                                                                       |
| Fetch manuel (route `/decouverte`)           | `fetch:region` manuel                                                                                                                      |
| Relance admin (route `/admin`)               | `fetch:artistes:batch` + `fetch:region` du cycle                                                                                           |

Le `correlationId` est loggé dans le message de démarrage de chaque handler (`traiterFetchArtiste`, `traiterFetchRegion`, etc.).

### Déduplication des appels API lors de l'ajout d'un artiste

Lors de l'ajout d'un artiste, le serveur vérifie si des concerts existent et ont été mis à jour dans les 2 dernières heures (`concerts.updatedAt > now() - 2h`) :

- **Données fraîches** : on lance uniquement `recalculer:matches` pour cet utilisateur — aucun appel TM/Eventim.
- **Données absentes ou périmées** : on lance `fetch:artiste` avec `jobId: artiste__${normalise}`. BullMQ déduplique les enqueues concurrents — si plusieurs utilisateurs ajoutent le même artiste simultanément, un seul job est exécuté. Après le fetch, `traiterFetchArtiste` recalcule les matches de **tous** les utilisateurs suivant l'artiste.

## Clés Redis

| Clé                                      | Valeur                                 | TTL     | Usage                      |
| ---------------------------------------- | -------------------------------------- | ------- | -------------------------- |
| `strapontin:tm:quota`                    | JSON `{dispo, total, reset, misAJour}` | —       | Quota TM affiché en /admin |
| `strapontin:tm:attraction:{artisteNorm}` | attractionId TM                        | 7 jours | Cache batching             |
| `strapontin:region:fetched:{dept}`       | ISO timestamp                          | 8 jours | Last fetch par département |

## Tests

| Suite                    | Commande                                         | Couverture                                      |
| ------------------------ | ------------------------------------------------ | ----------------------------------------------- |
| Unitaires worker         | `pnpm --filter @strapontin/worker test`          | Jobs handlers (fetch:artiste, recalcul, purge…) |
| Fonctionnels web         | `pnpm --filter @strapontin/web test:fonctionnel` | Actions pages + hooks auth (guard session, 2FA) |
| Unitaires sources        | `pnpm --filter @strapontin/sources test`         | TM pagination, Eventim extraireNomArtiste       |
| Intégration (tunnel SSH) | `pnpm --filter @strapontin/web test:integration` | DB + Redis réels (LXC dev requis)               |
| E2E Playwright (LXC dev) | `pnpm --filter @strapontin/web test:e2e`         | Parcours utilisateur complets                   |

```bash
pnpm -r test   # unitaires + fonctionnels (sans tunnel)
```

## Interface sources (`packages/core`)

`ConcertBrut` et `SourceConcerts` sont définis dans `packages/core/src/types.ts` — ils appartiennent au domaine partagé et non aux sources. `packages/sources` ré-exporte ces types depuis `core` pour rétrocompatibilité.

```typescript
interface SourceConcerts {
  fetchArtiste(nom: string): Promise<ConcertBrut[]>;
  fetchRegion(depts: string[], classifs: string[]): Promise<ConcertBrut[]>;
  fetchSalle?(venueId: string): Promise<ConcertBrut[]>; // optionnel — TM uniquement
}
```

## Stack technique

| Couche          | Technologie                               |
| --------------- | ----------------------------------------- |
| Runtime         | Node.js ≥ 22 (pino 10 requiert ≥ 19)      |
| Frontend        | SvelteKit + TypeScript 6                  |
| UI              | shadcn-svelte (Bits UI) + Tailwind CSS v4 |
| ORM             | Drizzle ORM                               |
| Base de données | PostgreSQL 18                             |
| Jobs            | BullMQ + Redis 8                          |
| Auth            | Better-Auth (email/password)              |
| Email           | Resend                                    |
| Monorepo        | pnpm workspaces                           |
