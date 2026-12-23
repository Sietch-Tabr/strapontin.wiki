# Roadmap

Ce qui est prévu. L'historique des versions n'est pas recopié ici : il est affiché dans l'application (page `/changelog`, source `front/src/pages/changelogVersions.js`) et publié dans les [releases GitHub](https://github.com/Sietch-Tabr/strapontin/releases).

## À venir

### 3.2.8

- [#1683](https://github.com/Sietch-Tabr/strapontin/issues/1683) : conteneurs utilisables en IPv6 sur un réseau en double pile.
- [#1684](https://github.com/Sietch-Tabr/strapontin/issues/1684) : un concert annulé ne revient plus en vente quand Ticketmaster cesse de le renvoyer.
- [#1685](https://github.com/Sietch-Tabr/strapontin/issues/1685) : concerts des salles qui vendent sur leur propre billetterie.

Liste des jalons à venir : `gh api -X GET repos/{owner}/{repo}/milestones -f state=open`.

## Abandonné

- Flux RSS ou Atom par utilisateur et abonnement calendrier `.ics` : écartés le 12/10/2026 après exploration, un jeton secret dans l'URL serait nécessaire.
