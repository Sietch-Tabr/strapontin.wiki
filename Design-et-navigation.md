# Design et navigation

## Design system

- **CSS vanilla** — variables CSS pour le thème clair/sombre, dans `front/src/styles/` (`base.css` : variables et reset ; `layout.css` : sidebar, contenu, nav mobile ; `components.css` : composants UI ; `pages.css` : styles par page). Importés dans `main.js` → fingerprinting Vite vers `/assets/index-*.css`
- **Vue 3 + Vite** — SPA, templates dans `front/src/`
- **Typo** : police système (`system-ui, -apple-system, sans-serif`) — pas de police web embarquée
- Pas de framework CSS externe (Tailwind, Bootstrap…) — CSS BEM en français

## Logo et favicon

Fichiers statiques dans `java/web/src/main/resources/static/images/` :

| Fichier        | Usage                                                                          |
| -------------- | ------------------------------------------------------------------------------ |
| `favicon.png`  | Onglet navigateur (`<link rel="icon">`) — S bois 3D, fond transparent, 351×400 |
| `icon-192.png` | Icône PWA 192×192 — générée depuis `favicon.png` via `sips` (fond blanc)       |
| `icon-512.png` | Icône PWA 512×512 — générée depuis `favicon.png` via `sips`                    |
| `logo.webp`    | Pages auth (login, setup) — S sable + cercles concentriques, 639×543           |

Régénérer les icônes PWA après modification de `favicon.png` :

```bash
STATIC=java/web/src/main/resources/static/images
sips --padToHeightWidth 400 400 "$STATIC/favicon.png" --out "$STATIC/tmp-sq.png"
sips -Z 192 "$STATIC/tmp-sq.png" --out "$STATIC/icon-192.png"
sips --padToHeightWidth 512 512 "$STATIC/favicon.png" --out "$STATIC/tmp-sq.png"
sips -Z 512 "$STATIC/tmp-sq.png" --out "$STATIC/icon-512.png"
rm "$STATIC/tmp-sq.png"
```

Déclaration dans les layouts :

- `java/web/src/main/resources/static/index.html` : `<link rel="icon">` (favicon navigateur) + `<link rel="apple-touch-icon">` (icône iOS) + `<link rel="manifest">`

## PWA (Web App Manifest)

`/manifest.json` — servi dynamiquement par `ManifestController` (pas de fichier statique). `start_url` dérivé de la requête HTTP pour fonctionner en dev comme en prod.

Champs clés :

| Champ                        | Valeur                                                |
| ---------------------------- | ----------------------------------------------------- |
| `categories`                 | `["entertainment", "lifestyle"]`                      |
| `launch_handler.client_mode` | `navigate-existing` (réutilise l'onglet existant)     |
| Icône `any`                  | `icon-192.png` (192x192) + `icon-512.png` (512x512)   |
| Icône `maskable`             | `icon-512.png` (512x512) — entrée séparée obligatoire |
| `shortcuts`                  | 3 raccourcis (depuis v2.2.2, voir ci-dessous)         |

Raccourcis d'application (`shortcuts`, depuis v2.2.2) — accessibles par appui long sur l'icône installée :

| Nom               | URL              |
| ----------------- | ---------------- |
| Mes spectacles    | `/spectacles`    |
| Découverte        | `/decouverte`    |
| Nouveaux concerts | `/?nouveau=true` |

Les champs `purpose` doivent être des entrées distinctes (`"any"` et `"maskable"` séparément) — la valeur combinée `"any maskable"` est invalide au sens des tests Lighthouse et Playwright.

`/sw.js` — service worker compilé par `vite-plugin-pwa` (mode `injectManifest`) depuis `front/src/sw.js`. Artifact de build gitignored, régénéré à chaque `npm run build`.

Stratégie de cache (3 couches cohérentes) :

| Asset                               | Cache HTTP (Spring)            | Cache SW (Workbox)                      |
| ----------------------------------- | ------------------------------ | --------------------------------------- |
| `/assets/**` (JS/CSS fingerprinted) | `max-age=31536000, immutable`  | Workbox précache (22 entrées, hash MD5) |
| `/images/**`                        | `max-age=604800, public` (7 j) | Workbox précache (hash MD5)             |
| `/icons/**`                         | `max-age=604800, public` (7 j) | Workbox précache (hash MD5)             |
| `/sw.js`, `/index.html`             | `no-cache, must-revalidate`    | —                                       |
| Pages HTML                          | réseau (NetworkPreload)        | Offline inlinée après 6 s               |

Le précache Workbox est injecté automatiquement via `self.__WB_MANIFEST` : hashes de contenu pour images/icônes (URLs stables), hash dans l'URL pour les assets Vite. Aucun bump manuel requis — Workbox détecte les changements à chaque build.

Aucune police web — pas d'asset `/fonts/**` à précacher.

### Mise à jour du service worker

`sw.js` appelle `self.skipWaiting()` dans l'événement `install` → le nouveau SW prend le contrôle immédiatement sans attendre la fermeture des onglets. `activate` appelle `clients.claim()` pour prendre le contrôle des clients existants.

Quand le nouveau SW prend le contrôle (`controllerchange`), `App.vue` affiche un overlay plein écran (fond `var(--bg)`, icône `icon-192.png` avec animation de pulsation, texte "Mise à jour en cours…") puis recharge via `window.location.reload()`. L'overlay masque la transition de cache qui produisait un écran blanc. Logique extraite dans `front/src/composables/useMiseAJourServiceWorker.js` (v2.6.6) — fonction pure prenant le conteneur service worker en paramètre, testable en Vitest sans jsdom (`navigator.serviceWorker` n'étant jamais disponible en E2E dev, servi en HTTP sur IP privée).

## Thème

Trois options : `auto` (suit les préférences système), `clair`, `sombre`.

- Bascule via variables CSS + classe `dark` sur `<html>`
- **Persisté en DB** (`user_config.theme`) + **cookie** `theme` (durée 1 an) → synchronisé entre appareils, pas de FOUC
- Résolution au chargement : cookie `theme` lu côté client par `App.vue` au `onMounted` ; si absent, lecture de `user_config.theme` + pose du cookie automatique
- `auto` : le serveur ne pose pas la classe `dark` ; un script inline dans `<head>` (layout) détecte `prefers-color-scheme` côté client avant le premier rendu
- Le choix est modifiable dans `/parametres` — Section Préférences, select 3 valeurs

## Navigation — source de vérité

La navigation est déclarée statiquement dans les composants Vue (`SidebarNav.vue`, `BottomNav.vue`). Le badge de nouveautés (`nbNouveau`) et le rôle sont chargés par `App.vue` via `GET /api/session` (`fr.strapontin.web.securite.SessionController.session()`, retourne `SessionDto(role, nbNouveau)`) et propagés aux composants de navigation via prop. Il disparaît à la visite de `/`. Le lien Admin est conditionné par ce même rôle.

## Navigation desktop (≥ 768px)

Sidebar fixe sur la gauche :

```
Accueil
Mes spectacles
Découverte
Mes artistes
Mes salles
──────────────
[Admin]         ← si role=admin
Nouveautés
Aide
Paramètres      ← en bas
```

## Navigation mobile (< 1024px)

Bottom navigation bar avec 3 items fixes + bouton `···` :

```
Accueil [N] | Mes spectacles | Découverte | ···
```

Le bouton `···` ouvre un **drawer** natif (`<dialog>`) donnant accès à : Artistes, Salles, Aide, Nouveautés, Paramètres, Admin (si admin), Déconnexion.

- Fermeture : clic sur le backdrop, touche Echap ou swipe vers le bas (seuil 80 px)
- Le `<dialog>` natif garantit le piège de focus et l'attribut `aria-modal`
- Le badge `[N]` sur Accueil (bottom nav mobile **et** sidebar desktop) indique le nombre de concerts non encore vus dans l'app (`user_matches.vu_le IS NULL`). Il disparaît à la visite de `/`.
  - **Restreint aux matchs artiste** (#817, v2.6.4) : la requête `SessionController.session()` filtre `EXISTS (... user_artistes ...)` — un utilisateur ne suivant que des salles a toujours `nbNouveau = 0`, même avec des concerts jamais vus visibles sur `/spectacles`. Cohérent avec `AccueilService.marquerVus` (même restriction, #799) : l'accueil n'affiche jamais les matchs salle, donc ni le comptage ni le marquage-vu n'incluent cette source. Décision actée : étendre aux salles nécessiterait un mécanisme dédié pour marquer un match salle comme vu (aucun n'existe aujourd'hui), sans quoi le badge resterait bloqué en permanence pour un utilisateur salle-only.
  - Un badge distinct "nouveautés" (point simple, sans compteur) apparaît sur le lien `/changelog` de la nav quand `user_config.changelog_version_vue` diffère de la version courante de l'application (v2.6.4, #820) — mécanisme indépendant de `nbNouveau`, effacé à la visite de `/changelog` (`POST /api/changelog/marquer-vue`).

## Responsive mobile — approche technique

L'application utilise une DOM unique (pas de blocs HTML dupliqués) et des **container queries** CSS pour adapter la mise en page aux petits écrans.

### overflow-x

`.main-content` porte `overflow-x: clip` (et non `hidden`) pour éviter le débordement horizontal sans créer de nouveau BFC — ce qui aurait cassé les éléments `position: sticky`.

### Tables responsive (container queries)

Les tables de concerts (`/spectacles`) et de logs (`/admin`) passent en layout **carte** sous leur seuil respectif :

| Conteneur               | Classe CSS                    | Seuil    |
| ----------------------- | ----------------------------- | -------- |
| `.spectacles-conteneur` | `container-type: inline-size` | ≤ 600 px |
| `.logs-conteneur`       | `container-type: inline-size` | ≤ 560 px |

Chaque `<td>` porte un attribut `data-label` affiché en pseudo-élément `::before` dans le layout carte. Les cellules vides reçoivent la classe `cel-vide` et sont masquées (`display: none`) pour éviter les lignes creuses.

### Filtres progressifs (`/spectacles` et `/decouverte`)

Le formulaire de filtres est masqué par défaut sur mobile/tablette (< 1024px). Un bouton `#btn-filtres` l'affiche/masque en ajoutant la classe `visible`. Le script JS compte les filtres actifs et ouvre automatiquement le formulaire si au moins un filtre est actif.

### Onglets paramètres/admin sur mobile

Sur mobile/tablette (< 1024px), la barre d'onglets (`<nav class="param-onglets">`) est remplacée par un `<select class="param-onglets-mobile">` pleine largeur avec chevron explicite (`appearance: none` + SVG inline). Le composant synchronise la valeur du select avec le hash URL au changement (`router.replace({ hash })`).

L'onglet actif est géré par Vue via `ref ongletActif` et `:class="{ actif: ongletActif === onglet.ancre }"` sur les liens de navigation. Aucun sélecteur CSS `:has()` — uniquement du binding Vue. La première section est activée si aucun hash n'est présent.

### Architecture des pages à onglets (KeepAlive + v-if)

`AdminPage.vue` et `ParametresPage.vue` sont des orchestrateurs légers (~70 lignes) qui délèguent l'affichage à des sous-composants autonomes :

```
AdminPage.vue
├── <KeepAlive><AdminJobs       v-if="ongletActif === '#jobs'" /></KeepAlive>
├── <KeepAlive><AdminLogs       v-if="ongletActif === '#logs'" /></KeepAlive>
├── <KeepAlive><AdminConfig     v-if="ongletActif === '#configuration'" /></KeepAlive>
├── <KeepAlive><AdminBanniere   v-if="ongletActif === '#banniere'" /></KeepAlive>
└── <KeepAlive><AdminUtilisateurs v-if="ongletActif === '#utilisateurs'" /></KeepAlive>

ParametresPage.vue
├── <KeepAlive><ParametresPreferences   v-if="ongletActif === '#preferences'" /></KeepAlive>
├── <KeepAlive><ParametresNotifications v-if="ongletActif === '#notifications'" /></KeepAlive>
├── <KeepAlive><ParametresCompte        v-if="ongletActif === '#compte'" /></KeepAlive>
└── <KeepAlive><ParametresDonnees       v-if="ongletActif === '#donnees'" /></KeepAlive>
```

- Chaque sous-composant fetch ses données dans `onMounted` — chargement lazy à la première visite de l'onglet.
- `KeepAlive` préserve l'état (formulaires en cours) lors des allers-retours entre onglets.
- Chaque `<section class="admin-section">` / `<section class="parametres-section">` porte un `id` correspondant à l'ancre (ex. `id="jobs"`) pour les tests E2E.

## Indicateur de chargement

Composant `front/src/components/EtatChargement.vue` — spinner SVG + prop `texte` (défaut : `Chargement…`). Attributs `role="status"` + `aria-live="polite"` pour l'accessibilité.

Pattern appliqué dans toutes les pages et composants qui fetchent dans `onMounted` :

```js
const chargement = ref(true)

async function charger() {
  try { … }
  finally { chargement.value = false }
}
onMounted(charger)
```

```vue
<EtatChargement v-if="chargement" />
<template v-else>…contenu chargé…</template>
```

Style : `.etat-chargement` + `.etat-chargement .spinner` dans `components.css` — animation `@keyframes tourner` définie dans `pages.css`.

Couverture : toutes les pages principales (Accueil, Artistes, Salles, Spectacles, Découverte, TOTP) et tous les onglets admin/paramètres.

## Architecture Vue 3 — navigation inter-pages

Navigation via **Vue Router 5** — `front/src/router/`. Transitions entre pages via **View Transitions API** (`useNavigation.js`) avec fallback `router.push()` si non supporté.

Pages auth (`/login`, `/mot-de-passe-oublie`, `/setup`) : servies par Spring Boot directement (pas dans le router Vue) — navigation HTML classique.

### Bannière système

Une bannière configurable peut être publiée par l'admin depuis `/admin` (section "Bannière"). Elle s'affiche en overlay fixe au-dessus du contenu pour tous les utilisateurs connectés, sans décaler la page.

**Composant Vue** : `BanniereSysteme.vue` — monté dans `App.vue`, consomme le composable `useBanniere.js`.

- **Chargement initial** : `App.vue` appelle `chargerBanniere()` (export nommé de `useBanniere.js`) au `onMounted`
- **Mise à jour silencieuse** : poll `GET /api/banniere/json` toutes les 60 s
- **Types** : `info` (auto-masquage 10 s), `warning` (auto-masquage 20 s), `error` (fermeture manuelle uniquement)
- **Réapparition** : les types `info` et `warning` réapparaissent à chaque changement de page Vue Router (sauf fermeture manuelle)
- **Dismiss mémorisé** en `sessionStorage` par `banniere.id` — un nouveau message (nouvel ID) est toujours affiché ; une fermeture manuelle (bouton ×) est définitive pour la session
- **Persistance** : 3 clés dans `app_config` (`BANNER_MESSAGE`, `BANNER_TYPE`, `BANNER_ID`) ; "Effacer" supprime les 3 clés

**Positionnement** :

- **Desktop** : `position: fixed; top: 0; left: var(--sidebar-w)` — couvre la zone de contenu, pas la sidebar ; arrondi en bas
- **Mobile** : `position: fixed; top: 0; left: 0` — pleine largeur, respecte `safe-area-inset-top` (encoche iOS), pas d'arrondi

**Structure HTML et classes CSS** :

```html
<div class="banniere-overlay banniere-overlay--{type}">
  <svg class="banniere-icone">…</svg>
  <span class="banniere-message">…</span>
  <button class="banniere-fermer">×</button>
  <div class="banniere-progression"></div>
  <!-- absente pour type error -->
</div>
```

| Classe CSS                   | Rôle                                            |
| ---------------------------- | ----------------------------------------------- |
| `.banniere-overlay`          | Conteneur fixe, hors flux, animation slide-down |
| `.banniere-overlay--info`    | Fond bleu clair, icône `icon-info`              |
| `.banniere-overlay--warning` | Fond jaune, icône `icon-triangle-alert`         |
| `.banniere-overlay--error`   | Fond rouge, icône `icon-circle-x`               |
| `.banniere-icone`            | Icône SVG contextuelle (1 rem)                  |
| `.banniere-message`          | Texte (flex:1, white-space: pre-wrap)           |
| `.banniere-fermer`           | Bouton de fermeture                             |
| `.banniere-progression`      | Barre de progression CSS (3 px, `currentColor`) |

> La `<section id="banniere">` de la page admin est un élément distinct — pas de conflit CSS.

### Breakpoints de navigation

| Breakpoint | Navigation                 |
| ---------- | -------------------------- |
| < 1024px   | Bottom nav + drawer dialog |
| ≥ 1024px   | Sidebar fixe 240px         |

## Conventions boutons

Tous les `<button>` hors contexte de formulaire portent `type="button"`. Les boutons de soumission dans un `<form>` n'ont pas d'attribut `type` explicite (défaut HTML `submit` intentionnel).

## Accessibilité (WCAG 2.1 AA)

- Chaque page déclare un `<title>Nom de la page — Strapontin</title>` dans `<head>`
- Les champs `<input>` et `<select>` ont un `<label>` associé par `for`/`id`
- Les icônes décoratives portent `aria-hidden="true"`
- Les `<nav>` principaux portent `aria-label="Navigation principale"`
- Les liens de navigation actifs portent `:aria-current="estActif ? 'page' : undefined"` (v2.5.3) — `SidebarNav`, `BottomNav`, `DrawerNav`
- Les chips de filtre actifs portent `aria-current="true"`
- Les messages d'erreur portent `role="alert" aria-live="assertive"` pour être annoncés immédiatement par les lecteurs d'écran
- Les messages de confirmation portent `role="status"` (annonce polie)
- Les tables utilisent `<thead>` + `<th scope="col">`
- `LoginPage` contient un `<h1 class="sr-only">Connexion</h1>` (v2.5.3, WCAG 2.4.6)
- `DrawerNav` : `aria-modal="true"` sur le `<dialog>` mobile (v2.5.3, WCAG 4.1.2)
- Cibles tactiles dans le drawer : `min-height: 44px` (v2.5.3, WCAG 2.5.5)
- `.btn-texte` : couleur `var(--fg-muted)` — ratio ≥ 4,5:1 (v2.5.3, WCAG 1.4.3)
- Focus des inputs : `outline: 2px solid var(--primary); outline-offset: 2px` (v2.5.3, WCAG 1.4.11)

### Lien d'évitement (skip link)

Le `<main>` dans `App.vue` porte `id="contenu-principal"`. Depuis v2.2.2, `App.vue` rend en première position un lien d'évitement `<a href="#contenu-principal" class="lien-evitement">Aller au contenu</a>`, visuellement masqué (`position: absolute; left: -9999px`) et révélé au focus clavier (`.lien-evitement:focus`). Il permet de sauter la navigation pour atteindre directement le contenu (WCAG 2.4.1). Depuis v2.5.3, le contour de focus utilise `var(--primary)` (ratio > 12:1) au lieu de `var(--accent)` (ratio 1:1).

### Taille de police respectant la préférence navigateur

Depuis v2.2.2, la racine CSS utilise `font-size: 100%` (au lieu d'une valeur fixe en `px`), pour respecter la taille de police choisie par l'utilisateur dans son navigateur. Les tailles de texte de l'interface ne descendent jamais sous `0.75rem` afin de rester lisibles (WCAG 1.4.4).

## Palette et style

- Neutres (gris, blanc/noir) + une couleur accent unique
- Principe : sobre dans les deux modes, pas de couleurs vives
