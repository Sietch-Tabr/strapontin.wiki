# Migration Vue 2.2.0

## Contexte

La v2 utilise Spring Boot + Thymeleaf + HTMX. L'usage de `hx-boost` comme routeur SPA
cause des frictions structurelles : rebind JS sur `htmx:afterSettle`, fragments Thymeleaf
rigides, `HtmxModelAdvice` conditionnel. La migration remplace la couche Thymeleaf par
Vue 3 (Vite). Le backend Spring Boot REST est inchangé.

## Architecture cible

```
strapontin/
├── front/           ← Vue 3 + Vite
│   ├── src/
│   ├── package.json
│   └── vite.config.js  (outDir → ../java/web/src/main/resources/static/)
├── java/
│   ├── web/         ← Spring Boot REST uniquement (plus de Thymeleaf)
│   └── worker/
└── e2e/
```

Le JAR Spring Boot embarque les assets Vue buildés. Rien ne change côté déploiement
(`scp`, `update.sh`, `woodpecker-deploy.sh`).

## Pipeline Woodpecker

`test` et `build-front` tournent en parallèle. `build` Maven dépend des deux.

```
test ──────────────────────────────┐
                                   ├→ build → backup → deploy
build-front (node:22-alpine) ──────┘
```

```yaml
- name: build-front
  image: node:22-alpine
  volumes:
    - /var/cache/woodpecker/npm:/root/.npm
  commands:
    - cd front && npm ci --cache /root/.npm && npm run build
```

## Protocole par ticket

1. Lire le template Thymeleaf + ViewController + RestController concernés
2. Lire la page wiki correspondante (si elle n'existe pas, la créer avant de continuer)
3. Rédiger la spec : ce que fait la page, API appelées, états, cas limites
4. Attendre validation utilisateur — ne pas coder avant
5. Implémenter en Vue
6. Build + déploiement LXC dev + validation visuelle utilisateur
7. Mettre à jour ou créer les tests E2E pour la page migrée, les faire passer
8. Supprimer le ViewController Thymeleaf
9. Fermer le ticket

**Ne jamais supprimer un ViewController sans validation sur LXC dev.**
**En début de ticket : relire la spec même si elle semble mémorisée — le compactage efface.**

## Epics et tickets

Les numéros de tickets sont remplis au fur et à mesure de leur création.

### Epic A — Infrastructure (bloquante) — #501

| Ticket | Titre                                                           |
| ------ | --------------------------------------------------------------- |
| #507   | Socle Vue 3 + Vite dans `front/`                                |
| #508   | Pipeline Woodpecker (step `build-front`)                        |
| #509   | Spring Security SPA (TOTP JSON, SPA fallback, formLogin retiré) |
| #510   | PWA + Service Worker                                            |

### Epic B — Auth — #502 ✅

| Ticket | Titre                          | État |
| ------ | ------------------------------ | ---- |
| #511   | Page login                     | ✅   |
| #512   | Challenge TOTP (endpoint JSON) | ✅   |
| #513   | Forgot / reset password        | ✅   |
| #514   | First-login                    | ✅   |

`AuthViewController` et `FirstLoginViewController` supprimés. Routes auth gérées par `SpaFallbackController` → Vue SPA. Tests E2E adaptés (global-setup login via POST API direct).

### Epic C — Pages principales — #503 ✅

| Ticket | Titre                                    | État |
| ------ | ---------------------------------------- | ---- |
| #515   | Accueil (concerts, badge Nouveau)        | ✅   |
| #516   | Artistes + Salles                        | ✅   |
| #517   | Spectacles + Découverte (filtres drawer) | ✅   |
| #518   | Aide + Changelog                         | ✅   |
| #536   | Setup (configuration initiale)           | ✅   |

ViewControllers supprimés : `AccueilViewController`, `ArtisteViewController`, `SalleViewController`,
`SpectacleViewController`, `DecouverteViewController`, `AideViewController`, `SetupViewController`.

Nouveaux RestControllers : `AideRestController` (`/api/aide/config`, `POST /api/aide/signalement` avec
rate limiting Caffeine+Bucket4j 3/h par IP) et `ChangelogRestController` (`POST /api/changelog/marquer-vue`).

Fix coexistence Thymeleaf/Vue : `SpaFallbackController` détecte l'en-tête `HX-Request: true` et répond
`HX-Redirect` + HTTP 204. HTMX effectue alors un rechargement complet plutôt qu'un swap partiel vers
`#contenu-principal` introuvable dans `index.html` Vue.

Composable `formaterInstant(instantIso)` ajouté dans `useDates.js` pour les instants Java (fuseaux
Europe/Paris, format "ven 6 juin 20h30").

### Epic D — Paramètres — #504 ✅

| Ticket | Titre                                     | État |
| ------ | ----------------------------------------- | ---- |
| #519   | Structure onglets + compte + mot de passe | ✅   |
| #520   | Push notifications                        | ✅   |
| #521   | TOTP enrollment                           | ✅   |
| #522   | Filtres et départements                   | ✅   |

`ParametresViewController` supprimé. Routes : `/api/parametres/stats`, `/api/parametres/email-change`,
`/api/parametres/confirmer-email`. `TotpEnrollmentController` + `ParametresRestController` créés.

### Epic E — Admin — #505 ✅

| Ticket | Titre                              | État |
| ------ | ---------------------------------- | ---- |
| #523   | Dashboard config + VAPID + jobs    | ✅   |
| #524   | Logs viewer                        | ✅   |
| #525   | Gestion utilisateurs + invitations | ✅   |

`AdminViewController` supprimé. `AdminPage.vue` créée.

### Epic F — Nettoyage backend — #506 ✅

| Ticket | Titre                                                    | État |
| ------ | -------------------------------------------------------- | ---- |
| #526   | Supprimer ViewControllers + dépendances Thymeleaf / HTMX | ✅   |
| #527   | Normaliser toutes les routes sous `/api/`                | ✅   |

Dépendances supprimées de `pom.xml` : `spring-boot-starter-thymeleaf`,
`thymeleaf-extras-springsecurity6`, `thymeleaf-layout-dialect`, `htmx.org` webjar,
`webjars-locator-lite`.

Fichiers supprimés : `templates/` (23 fichiers), `HtmxModelAdvice.java`, `ModeleGlobalAdvice.java`.

`BanniereController` migré vers `@RestController` JSON uniquement (endpoint `/api/banniere/json`).
`SpaFallbackController` simplifié (suppression de la logique HTMX).
`ClientController` nettoyé (suppression du type `htmx-error`).
`SecurityConfiguration` nettoyé (`/admin`, `/admin/**` retirés de `hasRole("ADMIN")` — seul `/api/admin/**` reste).

Templates email Thymeleaf remplacés par `EmailTemplates.java` (text blocks Java 15+, zéro nouvelle
dépendance). 22 tests unitaires couvrent tous les gabarits.

## Ordre d'exécution

```
A (bloquant) → B + C + D (parallélisables) → E → F ✅
```

Migration complète : toutes les Epics terminées.

## Ce qui a disparu côté Java

| Classe                     | Raison                                        |
| -------------------------- | --------------------------------------------- |
| `XxxViewController` (×13)  | Remplacés par Vue Router                      |
| `HtmxModelAdvice`          | Plus de requêtes HTMX                         |
| `ModeleGlobalAdvice`       | Navigation gérée par Vue                      |
| `templates/` (23 fichiers) | Remplacés par Vue SPA + `EmailTemplates.java` |

## Ce qui reste inchangé

Tous les RestControllers, services, repositories, worker, base de données, scripts de
déploiement, tests unitaires Java.
