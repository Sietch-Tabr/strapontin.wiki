# Roadmap

Ce qui est prévu. L'historique des versions n'est pas recopié ici : il est affiché dans l'application (page `/changelog`, source `front/src/pages/changelogVersions.js`) et publié dans les [releases GitHub](https://github.com/Sietch-Tabr/strapontin/releases).

## À venir

### 3.2.5

Liste à jour : `gh issue list --milestone 3.2.5 --state all`.

- #1561 : retirer le support des anciennes archives `.tar.gz` de restauration, pas avant le 11/12/2026.
- #1623 : Le Kilowatt (Vitry-sur-Seine) n'a aucune fiche, sa billetterie est Placeminute et aucune source ne la lit.
- #1664 : `derive-volume`, un cycle exceptionnel haut relève la référence pendant 14 jours et déclenche l'alerte à chaque cycle.
- #1666 : un produit Eventim qui nomme l'artiste suivi après un autre artiste est écarté (Drag Race France, Zazie, Grand Corps Malade, MC Solaar).

## Abandonné

- Flux RSS ou Atom par utilisateur et abonnement calendrier `.ics` : écartés le 12/10/2026 après exploration, un jeton secret dans l'URL serait nécessaire.
