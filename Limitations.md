# Limitations et comportements connus

Comportements qui ne sont pas des bugs mais des contraintes documentées du système.

---

## Sources de données

### Quota Ticketmaster épuisé

Quand le quota API Ticketmaster est épuisé, les jobs `fetch:artiste`, `fetch:artistes:batch`, `fetch:region` et `fetch:salle` échouent silencieusement (ou avec retry). Les données en base ne sont plus mises à jour jusqu'au reset du quota. Le quota courant est visible dans `/admin`.

### Bandsintown — pas de fetch région

Bandsintown ne supporte pas la recherche par zone géographique. Seul `fetch:artiste` est implémenté. Les concerts Bandsintown n'apparaissent dans `/decouverte` que s'ils ont été fetchés via un artiste suivi.

### Eventim — pas de fetch salle

L'API Eventim ne supporte pas la recherche par `venueId`. Les concerts Eventim d'une salle suivie n'arrivent en base que via `fetch:artiste` (si l'artiste est suivi) ou `fetch:region` (si la salle est dans le bon département).

### Fnac Spectacles — abandonné

Fnac Spectacles est protégé par Cloudflare JS challenge. Playwright timeout systématiquement. Source non implémentée.

### Concerts sans URL de billetterie

La colonne `concerts.url` est nullable. Quand une source ne fournit pas de lien de billetterie, le bouton "Billets" n'est pas affiché. Aucun workaround — l'information n'est simplement pas disponible.

---

## Dédoublonnage

### Doublons résiduels

Le dédoublonnage fuzzy avec un seuil de similarité à 0.85 peut laisser passer des doublons si les noms d'artistes divergent fortement entre les sources (ex. : variations de caractères spéciaux, parenthèses, feat.). À l'inverse, un seuil trop bas génèrerait de faux positifs.

### Salles multi-villes

Certaines grandes salles (Stade de France, Arkea Arena, LDLC Arena) sont référencées avec des villes différentes selon les sources. L'index secondaire sur `(date, salle_normalisée)` corrige la plupart des cas mais pas tous.

---

## Worker et synchronisation

### Worker arrêté

Si `strapontin-worker` est arrêté, les jobs en attente dans la queue Redis sont préservés (BullMQ les conserve). Ils seront traités au redémarrage du worker. En revanche, aucune alerte n'est envoyée pendant l'indisponibilité.

### Délai de propagation

Après l'ajout d'un artiste ou d'une salle, le fetch est déclenché immédiatement mais s'exécute de manière asynchrone. Les concerts peuvent prendre quelques secondes à quelques minutes à apparaître selon la charge de la queue.

### Cron et redémarrage

Si le LXC redémarre, les crons BullMQ ne sont réenregistrés qu'au démarrage du worker. Il n'y a pas de mécanisme de rattrapage des crons manqués — le prochain cycle normal s'exécutera au délai configuré (2h) après le démarrage.

---

## Salles sans tmVenueId

Une salle saisie librement (sans identifiant Ticketmaster) ne déclenche aucun `fetch:salle`. Ses concerts n'arrivent en base que via `fetch:region` (si dans le bon département) ou `fetch:artiste` (si l'artiste est suivi). Ce comportement est intentionnel — voir [[Glossaire#Salle libre]].

---

## Performances

### Recalcul des matches

Le job `recalculer:matches` recalcule `user_matches` pour **tous les utilisateurs** après chaque fetch. Sur un petit nombre d'utilisateurs (usage personnel), ce n'est pas un problème. À grande échelle, il faudrait cibler uniquement les users concernés par le fetch.

### Build sur le LXC

Le LXC dispose de 2 vCPU et 2 Go RAM. Le build SvelteKit (`pnpm build`) est gourmand en mémoire lors de la compilation TypeScript. En cas d'échec OOM, réduire les processus parallèles ou augmenter temporairement la RAM du LXC.

---

## Authentification

### Mot de passe temporaire

Le mot de passe temporaire généré par l'admin est affiché une seule fois dans `/admin`. S'il est perdu, il faut supprimer et recréer le compte. Aucun mécanisme de reset par email n'est implémenté (Resend est présent mais les notifications email ne sont pas encore activées — Phase 2).
