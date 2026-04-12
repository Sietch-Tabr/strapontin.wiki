# Schéma de base de données

Les migrations sont dans `packages/core/migrations/`, générées par Drizzle ORM.

```bash
# Générer une migration après modification du schéma Drizzle
pnpm --filter @strapontin/core db:generate

# Appliquer les migrations
pnpm --filter @strapontin/core db:migrate
```

## Tables Better Auth (gérées par la lib)

Ces tables sont créées et maintenues automatiquement par Better-Auth. Ne pas les modifier manuellement.

| Table           | Rôle                                                                     |
| --------------- | ------------------------------------------------------------------------ |
| `users`         | Utilisateurs — colonnes Better Auth + colonne `role` (`user` \| `admin`) |
| `sessions`      | Sessions actives                                                         |
| `accounts`      | Comptes d'auth (stocke le hash du mot de passe côté credential)          |
| `verifications` | Tokens de vérification email / reset password                            |

`users.id` est de type `text` (Better Auth génère ses propres IDs, pas UUID).

## Tables applicatives

| Table           | Rôle                                                                                         |
| --------------- | -------------------------------------------------------------------------------------------- |
| `concerts`      | Source de vérité concerts — `classification` (music/theatre) + `genre` (Rock/Pop…) depuis TM |
| `user_artistes` | Artistes suivis par user                                                                     |
| `user_salles`   | Salles suivies par user — `tmVenueId` (ID Ticketmaster, nullable)                            |
| `user_config`   | Préférences par user (départements, rayon, filtres…)                                         |
| `user_matches`  | Index concerts ↔ users — calculé par le worker après chaque fetch                            |
| `fetch_jobs`    | Historique et planning des jobs BullMQ                                                       |

## Notes importantes

- **`user_matches`** est un index calculé, pas une source de vérité. Il est entièrement recalculé par le job `recalculer:matches` après chaque fetch. Ne pas y écrire manuellement.
- **`user_salles.tmVenueId`** est nullable : une salle peut être saisie librement sans ID Ticketmaster. Seules les salles avec `tmVenueId` déclenchent un `fetch:salle`.
- Les concerts passés depuis plus de 7 jours sont purgés quotidiennement par le job `purger:concerts`.
