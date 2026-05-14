# Design et navigation

## Design system

- **shadcn-svelte** (Svelte 5 + Tailwind v4) — les composants sont générés dans le repo via CLI, pas une dépendance externe à mettre à jour
- Basé sur **Bits UI** (headless, accessible WCAG 2.1 AA nativement)
- **Tailwind CSS v4** — configuration via `@theme` dans le CSS (plus de `tailwind.config.js`)
- **Typographie** : Geist ou Inter

## Logo et favicon

Deux fichiers statiques dans `apps/web/static/` :

| Fichier        | Usage                                                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------------------------- |
| `logo.png`     | Pages hors-app (login, setup, first-login, forgot-password, reset-password) — 96×96, coins arrondis (`rounded-2xl`) |
| `favicon.png`  | Onglet navigateur (`<link rel="icon">`) + apple-touch-icon iOS                                                      |
| `icon-192.png` | Icône PWA 192×192 (générée depuis `favicon.png` via `sips`)                                                         |
| `icon-512.png` | Icône PWA 512×512 (générée depuis `favicon.png` via `sips`) — aussi `maskable`                                      |

## PWA (Web App Manifest)

`apps/web/static/manifest.json` — permet l'installation de l'application sur Android, iOS et desktop.

- `display: standalone` — s'ouvre sans barre d'adresse
- `theme_color: #ffffff` — couleur de la barre de statut (cohérente avec le thème clair)
- Icônes : `icon-192.png` et `icon-512.png`
- Déclaré dans `app.html` via `<link rel="manifest">` et `<meta name="theme-color">`

Le volet 2 (Service Worker + notifications push VAPID) est prévu en Phase 7.

## Thème

Trois options : `auto` (suit les préférences système), `clair`, `sombre`.

- Bascule via CSS custom properties + classe `dark` sur `<html>`
- **Persisté en DB** (`user_config.theme`) + **cookie** (durée 1 an) → synchronisé entre appareils, pas de FOUC
- Résolution au chargement : cookie en priorité ; si absent (nouvel appareil), lecture de `user_config.theme` + pose du cookie automatique
- `auto` : le serveur ne pose pas `class="dark"` ; un script inline dans `<head>` détecte `prefers-color-scheme` côté client avant le premier rendu
- Le choix est modifiable dans `/parametres` (3 boutons : Automatique / Clair / Sombre)

## Navigation desktop (≥ 1024px)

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

Bottom navigation bar avec 3 items fixes :

```
Accueil | Mes spectacles | Découverte
```

Le bouton `···` ouvre un **drawer** donnant accès à : Artistes, Salles, Nouveautés, Aide, Paramètres.
Le bouton `···` se surligne (`text-foreground`) quand la page courante est l'une des pages du drawer.

## Conventions boutons

Tous les `<button>` hors contexte de formulaire portent `type="button"` — sans ça, le défaut HTML est `type="submit"`, ce qui peut déclencher la soumission d'un formulaire parent sur certains navigateurs mobiles.

Les boutons à l'intérieur d'un `<form>` et destinés à soumettre n'ont pas de `type` explicite (défaut `submit` intentionnel).

## Accessibilité (RGAA v4.1 / WCAG 2.1 AA)

- Chaque page déclare un `<svelte:head><title>Nom de la page — Strapontin</title></svelte:head>`
- Les champs `<input>` et `<select>` sans label visible ont un `<label class="sr-only">` associé par `for`/`id`
- Toutes les icônes Lucide décoratives portent `aria-hidden="true"` — sans exception (boutons, liens, états vides, bandeaux)
- Les `<nav>` principaux portent `aria-label="Navigation principale"` (Sidebar et BottomNav)
- Les chips de filtre actifs (balises `<a>`) portent `aria-current="true"`
- Les messages d'erreur apparus dynamiquement portent `role="alert"` pour être annoncés par les lecteurs d'écran
- Les tables (ex. journaux admin) utilisent `<thead>` + `<th scope="col">` — les en-têtes peuvent être masqués visuellement (`sr-only`) si le contexte le justifie
- Les popups de sélection (ex. `combobox-depts`) utilisent `role="region"`, `role="listbox"`, `role="option"` — jamais `role="dialog"` pour une simple liste
- Les badges "Nouveau" sont en français (pas "NEW")

### Lien d'évitement (skip link)

Le layout `(app)/+layout.svelte` inclut un lien `<a href="#contenu-principal">` en premier élément de la page. Il est masqué visuellement (`sr-only`) et visible uniquement au focus clavier (`focus:not-sr-only`). Le `<main>` porte `id="contenu-principal"`.

### Focus lors des transitions d'étape

Sur `/login`, lorsque la réponse de connexion indique `twoFactorRedirect: true`, le focus est déplacé automatiquement sur le champ `#code-2fa` via `tick()`. L'utilisateur peut saisir son code sans déplacer sa main vers la souris.

### Focus après suppression d'un élément de liste

Quand un artiste ou une salle est supprimé(e) via `use:enhance`, le focus est déplacé sur le `<h2>` "Artistes suivis" / "Salles suivies" après la mise à jour du DOM (`tick()`). Ce `<h2>` porte `tabindex="-1"` pour être focusable sans apparaître dans la navigation au Tab.

### Confirmation inline (suppression de compte)

La page `/admin` n'utilise pas `window.confirm()`. À la place, un état `confirmationSupprimer` affiche un mini-bandeau inline "Supprimer ? Confirmer / Annuler" avant la soumission du formulaire.

### Drawer mobile — gestion du focus

Le drawer mobile (`BottomNav.svelte`) implémente le pattern ARIA **dialog modal** :

- Le bouton `···` porte `aria-expanded={drawerOuvert}` et `aria-controls="drawer-menu"`
- Le conteneur du drawer porte `role="dialog"`, `aria-modal="true"`, `id="drawer-menu"` et `tabindex="-1"`
- À l'ouverture : le focus est déplacé sur le premier élément focusable du drawer via `tick()` + `querySelector`
- À la fermeture : le focus est restitué au bouton `···` déclencheur
- La navigation au clavier (`Tab` / `Shift+Tab`) est piégée dans le drawer tant qu'il est ouvert

## Palette et style

- Neutres (gris, blanc/noir) + une couleur accent unique
- Principe : sobre dans les deux modes, pas de couleurs vives
- Composants headless via Bits UI — le style visuel est entièrement dans le repo
