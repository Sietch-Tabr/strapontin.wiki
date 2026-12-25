# Roadmap

Ce qui est prévu. L'historique des versions n'est pas recopié ici : il est affiché dans l'application (page `/changelog`, source `front/src/pages/changelogVersions.js`) et publié dans les [releases GitHub](https://github.com/Sietch-Tabr/strapontin/releases).

## À venir

### 3.2.8

- [#1683](https://github.com/Sietch-Tabr/strapontin/issues/1683) : conteneurs utilisables en IPv6 sur un réseau en double pile.
- [#1684](https://github.com/Sietch-Tabr/strapontin/issues/1684) : un concert annulé ne revient plus en vente quand Ticketmaster cesse de le renvoyer.
- [#1685](https://github.com/Sietch-Tabr/strapontin/issues/1685) : concerts des salles qui vendent sur leur propre billetterie.
- [#1687](https://github.com/Sietch-Tabr/strapontin/issues/1687) : restauration, mise à jour et contrôle d'intégrité : échecs signalés.
- [#1688](https://github.com/Sietch-Tabr/strapontin/issues/1688) : contrôles d'accès et limites du module web.
- [#1689](https://github.com/Sietch-Tabr/strapontin/issues/1689) : données personnelles conservées ou journalisées.
- [#1690](https://github.com/Sietch-Tabr/strapontin/issues/1690) : notifications ni perdues ni répétées.
- [#1691](https://github.com/Sietch-Tabr/strapontin/issues/1691) : salles et artistes qui ne sont plus confondus.
- [#1692](https://github.com/Sietch-Tabr/strapontin/issues/1692) : absences, dérive de volume et suivi des tâches fiabilisés.
- [#1693](https://github.com/Sietch-Tabr/strapontin/issues/1693) : e-mails et signalements non partis signalés.
- [#1694](https://github.com/Sietch-Tabr/strapontin/issues/1694) : parcours de compte et de connexion.
- [#1695](https://github.com/Sietch-Tabr/strapontin/issues/1695) : saisies préservées, échecs de chargement et confirmations.
- [#1696](https://github.com/Sietch-Tabr/strapontin/issues/1696) : thème, mode hors ligne et accessibilité.
- [#1697](https://github.com/Sietch-Tabr/strapontin/issues/1697) : code mort, requêtes et documentation.

Liste des jalons à venir : `gh api -X GET repos/{owner}/{repo}/milestones -f state=open`.

## Abandonné

- Flux RSS ou Atom par utilisateur et abonnement calendrier `.ics` : écartés le 12/10/2026 après exploration, un jeton secret dans l'URL serait nécessaire.
