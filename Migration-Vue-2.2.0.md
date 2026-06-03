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

### Epic A — Infrastructure (bloquante)

| Ticket | Titre                                                           |
| ------ | --------------------------------------------------------------- |
| #TBD   | Socle Vue 3 + Vite dans `front/`                                |
| #TBD   | Pipeline Woodpecker (step `build-front`)                        |
| #TBD   | Spring Security SPA (TOTP JSON, SPA fallback, formLogin retiré) |
| #TBD   | PWA + Service Worker                                            |

### Epic B — Auth

| Ticket | Titre                          |
| ------ | ------------------------------ |
| #TBD   | Page login                     |
| #TBD   | Challenge TOTP (endpoint JSON) |
| #TBD   | Forgot / reset password        |
| #TBD   | First-login                    |

### Epic C — Pages principales

| Ticket | Titre                                    |
| ------ | ---------------------------------------- |
| #TBD   | Accueil (concerts, badge Nouveau)        |
| #TBD   | Artistes + Salles                        |
| #TBD   | Spectacles + Découverte (filtres drawer) |
| #TBD   | Aide + Changelog                         |

### Epic D — Paramètres

| Ticket | Titre                                     |
| ------ | ----------------------------------------- |
| #TBD   | Structure onglets + compte + mot de passe |
| #TBD   | Push notifications                        |
| #TBD   | TOTP enrollment                           |
| #TBD   | Filtres et départements                   |

### Epic E — Admin

| Ticket | Titre                              |
| ------ | ---------------------------------- |
| #TBD   | Dashboard config + VAPID + jobs    |
| #TBD   | Logs viewer                        |
| #TBD   | Gestion utilisateurs + invitations |

### Epic F — Nettoyage backend (en dernier)

| Ticket | Titre                                                    |
| ------ | -------------------------------------------------------- |
| #TBD   | Supprimer ViewControllers + dépendances Thymeleaf / HTMX |
| #TBD   | Normaliser toutes les routes sous `/api/`                |

## Ordre d'exécution

```
A (bloquant) → B + C + D (parallélisables) → E → F
```

F uniquement après validation complète de toutes les pages migrées.

## Ce qui disparaît côté Java

| Classe                    | Raison                       |
| ------------------------- | ---------------------------- |
| `XxxViewController` (×12) | Remplacés par Vue Router     |
| `HtmxModelAdvice`         | Plus de requêtes HTMX        |
| `ModeleGlobalAdvice`      | Navigation gérée par Vue     |
| `BanniereController`      | Polling HTML → endpoint JSON |

## Ce qui reste inchangé

Tous les RestControllers, services, repositories, worker, base de données, scripts de
déploiement, tests unitaires Java.
