# Roadmap

Ce qui est prévu. L'historique des versions n'est pas recopié ici : il est affiché dans l'application (page `/changelog`, source `front/src/pages/changelogVersions.js`) et publié dans les [releases GitHub](https://github.com/Sietch-Tabr/strapontin/releases).

## À venir

### 3.2.3

Tickets ouverts du jalon (liste à jour : `gh issue list --milestone 3.2.3`) :

- #1621 : `purger:salles` tombe en erreur quand une salle orpheline est parente d'une sous-salle.
- #1622 : un titre Eventim à deux artistes (Vitaa & Slimane) reste en double avec la fiche Ticketmaster.
- #1623 : Le Kilowatt (Vitry-sur-Seine) n'a aucune fiche, sa billetterie n'est pas Eventim.
- #1624 : une observation Eventim n'est jamais rafraîchie quand la fiche est aussi publiée par Ticketmaster.
- #1625 : des sessions anonymes de 30 jours sont créées par les accès non authentifiés (`SPRING_SECURITY_SAVED_REQUEST`).
- #1561 : retirer le support des anciennes archives `.tar.gz` de la restauration (pas avant le 11/12/2026).
