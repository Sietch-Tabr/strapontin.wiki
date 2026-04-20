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

### Piège : `removeOnFail` + `jobId` fixe

Avec `removeOnFail: { count: N }`, la clé Redis d'un job échoué persiste. Tout appel ultérieur à `queue.add` avec le même `jobId` retourne silencieusement le job échoué sans en créer un nouveau — le job ne se relance plus jusqu'au prochain redémarrage du worker.

**Règle** : utiliser `removeOnFail: true` sur tous les jobs à `jobId` fixe (`artistes__batch`, `region__all`, `matches__all`, `purge__*`).

## Clés Redis

| Clé                                      | Valeur                                 | TTL     | Usage                      |
| ---------------------------------------- | -------------------------------------- | ------- | -------------------------- |
| `strapontin:tm:quota`                    | JSON `{dispo, total, reset, misAJour}` | —       | Quota TM affiché en /admin |
| `strapontin:tm:attraction:{artisteNorm}` | attractionId TM                        | 7 jours | Cache batching             |
| `strapontin:region:fetched:{dept}`       | ISO timestamp                          | 8 jours | Last fetch par département |

## Interface sources (`packages/sources`)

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
