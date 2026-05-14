# Sécurité

## Données personnelles stockées

| Donnée               | Table               | Pourquoi                                             |
| -------------------- | ------------------- | ---------------------------------------------------- |
| Email                | `users`             | Identifiant de connexion unique                      |
| Nom affiché          | `users`             | Affiché dans l'interface                             |
| Hash du mot de passe | `accounts.password` | Géré par Better-Auth (bcrypt) — jamais en clair      |
| IP + User-Agent      | `sessions`          | Stockés par Better-Auth pour la gestion des sessions |
| Artistes suivis      | `user_artistes`     | Données de préférences culturelles                   |
| Salles suivies       | `user_salles`       | Données de préférences culturelles                   |
| Configuration        | `user_config`       | Départements, rayon, filtres                         |

**Aucune donnée de paiement** n'est stockée. L'application redirige vers les sites de billetterie externes.

Les données de préférences (artistes, salles, départements) constituent des **données comportementales** — elles ne sont pas chiffrées au repos car elles ne sont pas considérées comme sensibles dans le contexte d'un usage personnel.

---

## Authentification et sessions

- **Better-Auth** gère l'intégralité du cycle d'authentification — création de session, rotation de token, expiration
- Les mots de passe sont hashés par Better-Auth avant stockage (bcrypt)
- Les sessions sont validées côté serveur à chaque requête via le layout SvelteKit
- `BETTER_AUTH_SECRET` doit être un secret aléatoire fort (≥ 32 caractères) — utilisé pour signer les tokens de session et dériver la clé de chiffrement de `app_config`. **Fail-fast** : le serveur refuse de démarrer si cette variable est absente.
- Les tokens de session sont transmis via cookie HTTP-only

### Rate limiting login

Activé via l'option `rateLimit` native de Better-Auth (`apps/web/src/lib/auth.ts`) :

| Route                  | Fenêtre | Tentatives max | Comportement en cas de dépassement |
| ---------------------- | ------- | -------------- | ---------------------------------- |
| `/sign-in/username`    | 15 min  | 5              | HTTP 429                           |
| Toutes les routes auth | 10 s    | 100            | HTTP 429 (limite souple globale)   |

Storage en mémoire (suffisant pour une instance unique).

---

## Protection CSRF

SvelteKit applique une protection CSRF native sur toutes les `form actions` : il vérifie que l'en-tête `Origin` correspond au domaine de l'application. Ce comportement est actif par défaut — aucune configuration manuelle requise.

## Blocage accès direct IP

Le hook `bloquerAccesDirectIP` (premier dans la chaîne `sequence`) vérifie le header `Host` de chaque requête. En production, si l'hôte ne correspond pas au domaine attendu (dérivé de `PUBLIC_BASE_URL`), la requête est rejetée avec un `403`. Ce mécanisme empêche de contourner Nginx Proxy Manager en accédant directement à `http://192.168.20.79:3000`.

En mode dev (`dev === true`), cette vérification est ignorée pour permettre l'accès via `localhost` ou le LXC dev.

## Proxy de confiance

Derrière Nginx Proxy Manager, configurer les variables d'environnement adapter-node pour que SvelteKit utilise les headers de proxy pour l'IP cliente (rate limiting, logs) :

```
ADDRESS_HEADER=X-Forwarded-For
XFF_DEPTH=1
```

`XFF_DEPTH=1` indique qu'il y a exactement un proxy de confiance (NPM) devant l'app.

## Variable ORIGIN

```
ORIGIN=https://strapontin.kwaite.fr
```

SvelteKit adapter-node utilise `ORIGIN` pour valider l'origine des requêtes de formulaire (CSRF). Sans cette variable, la vérification se base sur le header `Host`, moins fiable derrière un proxy.

---

## Gestion des secrets

| Secret                | Stockage             | À ne jamais faire                         |
| --------------------- | -------------------- | ----------------------------------------- |
| Clés API (TM, Resend) | `.env` sur le LXC    | Committer dans git                        |
| `BETTER_AUTH_SECRET`  | `.env` sur le LXC    | Committer dans git, logger                |
| `DATABASE_URL`        | `.env` sur le LXC    | Committer dans git, exposer dans les logs |
| Clé SSH Woodpecker    | Secret Woodpecker CI | Stocker dans le repo                      |

Le fichier `.env` est dans `.gitignore`. Un `.env.example` versionné liste les variables sans valeurs.

---

## Logs

- Logger **pino** — aucune donnée sensible ne doit apparaître dans les logs
- Règles appliquées :
  - Pas de log de mot de passe, token, ou clé API
  - Pas de log de données personnelles (email, nom) sauf niveau `debug` en dev local
  - Format lazy `%s` — pas de template literals dans les appels logger (évite l'évaluation accidentelle d'objets sensibles)

---

## Headers de sécurité HTTP

Appliqués à toutes les réponses via le hook `securiser` dans `hooks.server.ts`. Ces headers sont aussi posés par Nginx Proxy Manager en production — SvelteKit les pose en fallback (accès direct au LXC, LXC dev, NPM absent) :

| Header                      | Valeur                                                                                                                                                                                                                            | Protection                                            |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| `X-Content-Type-Options`    | `nosniff`                                                                                                                                                                                                                         | Interdit le MIME sniffing                             |
| `X-Frame-Options`           | `DENY`                                                                                                                                                                                                                            | Interdit l'intégration dans une iframe (clickjacking) |
| `Referrer-Policy`           | `strict-origin-when-cross-origin`                                                                                                                                                                                                 | Limite les informations envoyées dans le Referer      |
| `Permissions-Policy`        | `camera=(), microphone=(), geolocation=()`                                                                                                                                                                                        | Désactive les APIs sensibles du navigateur            |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains` (2 ans — non posé en dev)                                                                                                                                                                   | Force HTTPS pour 1 an                                 |
| `X-Robots-Tag`              | `noindex, nofollow`                                                                                                                                                                                                               | Aucune indexation par les moteurs de recherche        |
| `Content-Security-Policy`   | Générée par SvelteKit (`csp.mode: 'nonce'` dans `svelte.config.js`) — `default-src 'self'; script-src 'self' 'nonce-{valeur}'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; worker-src 'self'; frame-ancestors 'none'` | Restreint les sources de contenu autorisées (XSS)     |

Le header CSP est généré par SvelteKit à chaque requête. Un nonce aléatoire est injecté sur tous les scripts inline (hydratation, script thème). Le hook `securiser` ne pose plus ce header manuellement.

`'unsafe-inline'` reste sur `style-src` (requis par Tailwind CSS v4). Le script de détection thème (`app.html`) utilise `%sveltekit.nonce%`.

---

## Indexation et robots

L'application est invite-only — aucune indexation n'est souhaitée.

- `static/robots.txt` : `Disallow: /` pour tous les agents (crawlers, moteurs de recherche, bots IA)
- `X-Robots-Tag: noindex, nofollow` : double protection au niveau HTTP

---

## Validation des entrées utilisateur

| Entrée                                   | Limite                                          | Route(s)                                             |
| ---------------------------------------- | ----------------------------------------------- | ---------------------------------------------------- |
| Paramètre de recherche `q`               | 100 chars (`.slice`)                            | `/spectacles`, `/decouverte`, `/salles`, `/artistes` |
| Filtre `genre`                           | 50 chars                                        | `/spectacles`                                        |
| Tableaux `genres[]`, `classifications[]` | 20 valeurs max                                  | `/decouverte`                                        |
| Nom d'artiste (import)                   | 200 chars                                       | `/parametres` import                                 |
| Nom normalisé artiste (import)           | 200 chars, non vide, re-normalisé depuis le nom | `/parametres` import                                 |
| Identifiant de salle (import)            | 200 chars                                       | `/parametres` import                                 |
| `tmVenueId` (import)                     | regex `^[A-Za-z0-9]{1,30}$`                     | `/parametres` import                                 |
| Endpoint push                            | 2 048 chars                                     | `/api/push` POST                                     |
| Clés push (`p256dh`, `auth`)             | 256 chars chacune                               | `/api/push` POST                                     |

### Cap par utilisateur

| Ressource        | Limite  | Vérification              | Code HTTP |
| ---------------- | ------- | ------------------------- | --------- |
| Artistes suivis  | 500 max | Action `ajouter` + import | 400       |
| Salles suivies   | 200 max | Action `ajouter` + import | 400       |
| Abonnements push | 10 max  | `POST /api/push`          | 429       |

Ces caps préviennent l'épuisement du quota TM quotidien et le flood de la table `push_abonnements` par des ajouts en masse depuis un compte authentifié.

---

## Modèle de menace

L'application tourne dans un LXC privé, derrière Nginx Proxy Manager, sur un réseau VLAN isolé. Elle n'est pas exposée directement sur internet — seul Nginx Proxy Manager l'est.

| Vecteur                      | Mitigation                                                                                |
| ---------------------------- | ----------------------------------------------------------------------------------------- |
| Accès non authentifié        | Toutes les routes `/(app)/` protégées par le layout SvelteKit                             |
| Élévation de privilèges      | Vérification `role === "admin"` côté serveur dans les routes `/admin`                     |
| Injection SQL                | Drizzle ORM — requêtes paramétrées, pas de SQL brut                                       |
| DoS via ILIKE                | Paramètre `q` borné à 100 chars dans toutes les routes de recherche                       |
| Abus de quota TM             | Cap 500 artistes / 200 salles par utilisateur                                             |
| Flood `push_abonnements`     | Cap 10 abonnements par utilisateur (HTTP 429) + validation longueur endpoint/clés         |
| HTML injection email         | Champs utilisateur échappés via `echapperHtml()` avant insertion dans les emails HTML     |
| Exposition des secrets       | `.env` hors git, secrets CI dans Woodpecker                                               |
| Accès SSH non autorisé       | Clé dédiée Woodpecker, `authorized_keys` restreint sur le LXC                             |
| Clickjacking / MIME          | Headers de sécurité HTTP sur toutes les réponses                                          |
| Contournement proxy (IP LXC) | Hook `bloquerAccesDirectIP` — vérifie le header `Host`, rejette si ≠ `PUBLIC_BASE_URL`    |
| IP cliente falsifiée         | `ADDRESS_HEADER=X-Forwarded-For` + `XFF_DEPTH=1` — SvelteKit lit l'IP depuis le bon proxy |
| Admin sans 2FA sur `/api/*`  | Guard `hooks.server.ts` sans exclusion — redirige vers `/parametres#deux-facteurs`        |
| Account takeover via admin   | `modifierCompte` : interdit l'auto-modification + vérification unicité email              |
| Import artiste fantôme       | `normalise` re-calculé depuis le nom à l'import — valeur importée ignorée                 |
| IDOR SSE jobId               | `/api/fetch-region-status` : allowlist jobIds globaux + validation pattern dynamique      |

---

## Suppression des données

La suppression d'un compte (`/admin`) déclenche un `CASCADE DELETE` sur toutes les tables liées : `sessions`, `accounts`, `verifications`, `user_artistes`, `user_salles`, `user_config`, `user_matches`. Les concerts eux-mêmes ne sont pas supprimés (ils sont partagés entre tous les utilisateurs).
