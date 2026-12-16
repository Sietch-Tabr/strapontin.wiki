# Roadmap

Ce qui est prévu. L'historique des versions n'est pas recopié ici : il est affiché dans l'application (page `/changelog`, source `front/src/pages/changelogVersions.js`) et publié dans les [releases GitHub](https://github.com/Sietch-Tabr/strapontin/releases).

## À venir

### 3.2.5

Liste à jour : `gh issue list --milestone 3.2.5 --state all`.

- #1561 : retirer le support des anciennes archives `.tar.gz` de restauration (fait, sauvegardes `.sql.gz` seules).
- #1623 : Le Kilowatt (Vitry-sur-Seine) n'a aucune fiche, sa billetterie est Placeminute (fait, page de la salle lue par `SiteKilowatt`).
- #1664 : `derive-volume`, un cycle exceptionnel haut relève la référence pendant 14 jours et déclenche l'alerte à chaque cycle (fait).
- #1666 : un produit Eventim qui nomme l'artiste suivi après un autre artiste est écarté (fait).
- #1667 : les ligatures `œ` et `æ` effacent une lettre des clés normalisées (fait, migrations V116 et V117 pour le `ı`, et contrôle d'invariants).
- #1668 : des salles du Luxembourg sont publiées par Eventim (fait, filtre à la lecture, purge existante pour les fiches déjà en base et signalement des salles sans département).
- #1654 : une série dont la fiche Ticketmaster n'est plus revue restait en double avec la fiche Eventim d'un autre titre (fait, décompte des salles à plusieurs scènes sans les fiches périmées).
- #1669 : récupération d'un identifiant oublié par email (fait, `/forgot-username`).
- #1670 : les erreurs client des pages sans session ne sont pas consignées (fait, `POST /api/client/erreur` ouverte sous plafond commun).

## Abandonné

- Flux RSS ou Atom par utilisateur et abonnement calendrier `.ics` : écartés le 12/10/2026 après exploration, un jeton secret dans l'URL serait nécessaire.
