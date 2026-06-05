# Design et navigation

## Design system

- **CSS vanilla** — variables CSS pour le thème clair/sombre, dans `java/web/src/main/resources/static/css/` (`base.css` : variables et reset ; `layout.css` : sidebar, contenu, nav mobile ; `components.css` : composants UI ; `pages.css` : styles par page)
- **Thymeleaf** + Layout Dialect — templates dans `java/web/src/main/resources/templates/`
- **Typo** : police système (stack native)
- Pas de framework CSS externe (Tailwind, Bootstrap…) — CSS BEM en français

## Logo et favicon

Fichiers statiques dans `java/web/src/main/resources/static/images/` :

| Fichier        | Usage                                                                          |
| -------------- | ------------------------------------------------------------------------------ |
| `favicon.png`  | Onglet navigateur (`<link rel="icon">`) — S bois 3D, fond transparent, 351×400 |
| `icon-192.png` | Icône PWA 192×192 — générée depuis `favicon.png` via `sips` (fond blanc)       |
| `icon-512.png` | Icône PWA 512×512 — générée depuis `favicon.png` via `sips`                    |
| `logo.png`     | Pages auth (login, setup) — S sable + cercles concentriques, 639×543           |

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

- `layout/base.html` et `layout/auth.html` : `<link rel="icon">` (favicon navigateur) + `<link rel="apple-touch-icon">` (icône iOS) + `<link rel="manifest">`

## PWA (Web App Manifest)

`/manifest.json` — servi dynamiquement par `ManifestController` (pas de fichier statique). `start_url` dérivé de la requête HTTP pour fonctionner en dev comme en prod.

`/sw.js` — service worker pour le cache offline et les notifications push. Version de cache : `strapontin-v18`.

Stratégie de cache :

- **Images et icônes** : précachées à l'installation + stale-while-revalidate
- **Police Geist** (`/fonts/geist-variable.woff2`) : précachée à l'installation
- **htmx** (`/webjars/htmx.org/2.0.6/dist/htmx.min.js`) : précaché à l'installation
- **CSS et JS** : non précachés (fingerprinting Spring → URLs hashées, incompatibles avec un précachage par chemin fixe) ; gérés en **network-first** par le handler `fetch`
- **Pages HTML** : réseau en priorité via **NavigationPreload** (requête lancée en parallèle du démarrage du SW), fallback `offline.html` après 6 s

Incrémenter `CACHE_NOM` (`strapontin-vN`) si les ressources précachées changent (images, police, version htmx, `sw.js` lui-même).

## Thème

Trois options : `auto` (suit les préférences système), `clair`, `sombre`.

- Bascule via variables CSS + classe `dark` sur `<html>`
- **Persisté en DB** (`user_config.theme`) + **cookie** `theme` (durée 1 an) → synchronisé entre appareils, pas de FOUC
- Résolution au chargement : cookie `theme` en priorité (lu par Thymeleaf via `${#request.cookies['theme']?.value}`) ; si absent, lecture de `user_config.theme` + pose du cookie automatique
- `auto` : le serveur ne pose pas la classe `dark` ; un script inline dans `<head>` (layout) détecte `prefers-color-scheme` côté client avant le premier rendu
- Le choix est modifiable dans `/parametres` — Section Préférences, select 3 valeurs

## Navigation — source de vérité

La navigation est centralisée dans `ModeleGlobalAdvice` (`@ControllerAdvice`) qui expose via `@ModelAttribute` :

| Attribut        | Contenu                                                                     |
| --------------- | --------------------------------------------------------------------------- |
| `navPrincipal`  | Accueil, Mes spectacles, Découverte                                         |
| `navSecondaire` | Mes artistes, Mes salles                                                    |
| `navFooter`     | Paramètres, Aide, Nouveautés                                                |
| `pagesDrawer`   | Set des identifiants de page qui activent le bouton « Plus »                |
| `nbNouveau`     | Nombre de concerts non encore vus dans l'app (`user_matches.vu_le IS NULL`) |

Le lien Admin est rendu directement dans `layout/base.html` avec `sec:authorize="hasRole('ADMIN')"` (pas dans les listes injectées).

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

## Navigation mobile (< 768px)

Bottom navigation bar avec 3 items fixes + bouton `···` :

```
Accueil [N] | Mes spectacles | Découverte | ···
```

Le bouton `···` ouvre un **drawer** natif (`<dialog>`) donnant accès à : Artistes, Salles, Aide, Nouveautés, Paramètres, Admin (si admin), Déconnexion.

- Fermeture : clic sur le backdrop, touche Echap ou swipe vers le bas (seuil 80 px)
- Le `<dialog>` natif garantit le piège de focus et l'attribut `aria-modal`
- Le badge `[N]` sur Accueil (bottom nav mobile **et** sidebar desktop) indique le nombre de concerts non encore vus dans l'app (`user_matches.vu_le IS NULL`). Il disparaît à la visite de `/`.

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

Sur mobile/tablette (< 1024px), la barre d'onglets (`<nav class="param-onglets">`) est remplacée par un `<select class="param-onglets-mobile">` pleine largeur avec chevron explicite (`appearance: none` + SVG inline). Le script JS synchronise la valeur du select avec le hash URL et navigue au changement.

L'onglet actif est géré via la classe `.actif` ajoutée par `initOngletsPage()` dans `app.js` (et non via la pseudo-classe CSS `:target`, incompatible avec les navigations sans rechargement). La première section est activée explicitement si aucun hash n'est présent dans l'URL.

## Architecture JS (app.js)

Navigation SPA-like via **HTMX 2.0.6** (`hx-boost="true"` sur `<body>`) : les clics sur les liens et soumissions de formulaires sont interceptés et exécutés en XHR.

HTMX est chargé via webjar (`/webjars/htmx.org/dist/htmx.min.js`) avec `defer`. Alpine.js a été retiré en v2.2.0 (jamais utilisé après la migration TypeScript → Java).

### Swap ciblé et fragment rendering

Le `<body>` porte `hx-target="#contenu-principal"`, `hx-select="#contenu-principal"` et `hx-swap="outerHTML"`. À chaque navigation HTMX :

1. HTMX envoie la requête avec l'en-tête `HX-Request: true`
2. `HtmxModelAdvice` (@ControllerAdvice) injecte `reqHtmx=true` dans le modèle
3. `layout/base.html` masque la sidebar, la bottom-nav et le drawer (non rendus côté serveur)
4. HTMX extrait `#contenu-principal` de la réponse allégée et remplace l'élément courant

Gain : payload réseau réduit de 30 à 50 % par navigation, rendu Thymeleaf allégé.

Pages auth (`layout/auth.html`) : pas de `hx-boost`, navigation HTML classique.

- **`app.js`** chargé avec `defer`
- **`initTout()`** : fonction centrale appelée sur `DOMContentLoaded` ET sur `htmx:afterSettle` (déclenché après chaque navigation HTMX). Elle réenregistre tous les handlers DOM sans risque de doublon (`#contenu-principal` est remplacé à chaque navigation, les anciens listeners sont détruits avec le DOM).
- **Pas de Turbo Drive** — supprimé en v2.0.4. Les attributs `data-turbo` et `data-turbo-permanent` ne sont pas utilisés.
- **Exception `hx-boost`** : les formulaires multipart (import de données dans `/parametres`) portent `hx-boost="false"` pour éviter l'interférence avec `enctype="multipart/form-data"`.

Les onglets paramètres/admin utilisent un **fragment Thymeleaf partagé** (`layout/fragments/onglets.html`) paramétré par `List<OngletItem>` injecté par le contrôleur.

### Bannière système

Une bannière configurable peut être publiée par l'admin depuis `/admin` (section "Bannière"). Elle s'affiche en haut du contenu principal pour tous les utilisateurs connectés.

**Composant Vue** : `BanniereSysteme.vue` — monté dans `App.vue`, reçoit la bannière via prop.

- **Chargement initial** : `App.vue` lit `GET /api/banniere/json` au `onMounted` et passe l'objet comme prop
- **Mise à jour silencieuse** : `BanniereSysteme` poll `GET /api/banniere/json` toutes les 60 s en interne
- **Types** : `info` (auto-dismiss 10 s), `warning` (auto-dismiss 20 s), `error` (fermeture manuelle uniquement)
- **Dismiss mémorisé** en `sessionStorage` par `banniere.id` — un nouveau message (nouvel ID) est toujours affiché
- **Persistance** : 3 clés dans `app_config` (`BANNER_MESSAGE`, `BANNER_TYPE`, `BANNER_ID`) ; "Effacer" supprime les 3 clés

**Structure HTML et classes CSS** :

```html
<div id="banniere-systeme" class="banniere banniere--{type}">
  <span class="banniere-message">…</span>
  <button class="banniere-fermer">×</button>
</div>
```

| Classe CSS           | Rôle                                   |
| -------------------- | -------------------------------------- |
| `.banniere`          | Conteneur flex, bordure gauche colorée |
| `.banniere--info`    | Fond bleu clair                        |
| `.banniere--warning` | Fond jaune                             |
| `.banniere--error`   | Fond rouge                             |
| `.banniere-message`  | Texte (flex:1, white-space: pre-wrap)  |
| `.banniere-fermer`   | Bouton de fermeture                    |

> L'ID `banniere-systeme` est distinct de la `<section id="banniere">` de la page admin pour éviter les conflits CSS/JS.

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
- Les chips de filtre actifs portent `aria-current="true"`
- Les messages d'erreur portent `role="alert"` pour être annoncés par les lecteurs d'écran
- Les tables utilisent `<thead>` + `<th scope="col">`

### Lien d'évitement (skip link)

Le layout de base (`layout/base.html`) inclut un lien `<a href="#contenu-principal">Aller au contenu</a>` en premier élément. Il est masqué visuellement et visible uniquement au focus clavier. Le `<main>` porte `id="contenu-principal"`.

## Palette et style

- Neutres (gris, blanc/noir) + une couleur accent unique
- Principe : sobre dans les deux modes, pas de couleurs vives
