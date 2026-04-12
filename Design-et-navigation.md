# Design et navigation

## Design system

- **shadcn-svelte** (Svelte 5 + Tailwind v4) — les composants sont générés dans le repo via CLI, pas une dépendance externe à mettre à jour
- Basé sur **Bits UI** (headless, accessible WCAG 2.1 AA nativement)
- **Tailwind CSS v4** — configuration via `@theme` dans le CSS (plus de `tailwind.config.js`)
- **Typographie** : Geist ou Inter

## Thème clair / sombre

- Deux thèmes : clair et sombre, sobres dans les deux cas
- Bascule via CSS custom properties + classe `dark` sur `<html>`
- **Persisté en cookie** lu côté serveur SvelteKit → pas de flash de contenu (FOUC)
- Le choix est modifiable dans `/parametres`

## Navigation desktop (≥ 1024px)

Sidebar fixe sur la gauche :

```
Accueil
Mes spectacles
Découverte
Mes artistes
Mes salles
──────────────
Paramètres      ← en bas
```

## Navigation mobile (< 1024px)

Bottom navigation bar avec 3 items fixes :

```
Accueil | Mes spectacles | Découvrir
```

Le bouton `···` ouvre un **drawer** donnant accès à : Artistes, Salles, Paramètres.

## Palette et style

- Neutres (gris, blanc/noir) + une couleur accent unique
- Principe : sobre dans les deux modes, pas de couleurs vives
- Composants headless via Bits UI — le style visuel est entièrement dans le repo
