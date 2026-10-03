# Limitations connues

Ce que l'application ne fait pas, ou fait imparfaitement, par conception ou par contrainte des sources.

## Sources

**Quota Ticketmaster.** Quand le quota journalier approche de sa fin, les cycles planifiés sont suspendus ; en dessous d'un seuil critique, tout appel Ticketmaster est annulé. Les concerts ne sont plus mis à jour jusqu'à la remise à zéro du quota. L'état du quota est visible dans l'administration.

**Eventim sans identifiant de lieu.** Eventim ne publie aucun identifiant stable de salle : un lieu est reconnu par son nom et son code postal. Une salle suivie n'est interrogée chez Eventim que si son lieu Eventim a été renseigné dans l'administration (onglet Sources).

**Noms d'artistes de spectacles.** Le nom canonique d'un artiste est recherché sur Deezer, qui ne référence que des musiciens. Les spectacles (théâtre, humour) et les concerts Eventim sans catégorie gardent donc le nom publié par la billetterie.

**Sources abandonnées.** Bandsintown (accès refusé depuis avril 2026), MusicBrainz (adresse du serveur bloquée) et Digitick (plus aucune salle couverte) ne sont plus utilisées.

**Concerts sans lien de billetterie.** Le bouton « Billets » n'apparaît que si la source fournit un lien.

## Rapprochement des concerts et des salles

**Doublons résiduels.** Deux publications du même concert peuvent rester distinctes si les noms divergent trop et qu'aucune position ne permet de les rapprocher (salle renommée en profondeur par une billetterie, par exemple). Les contrôles nocturnes en signalent une partie dans « À traiter ».

**Positions approximatives.** Une billetterie publie parfois le centre-ville plutôt que l'adresse exacte (écart mesuré jusqu'à 7 km). Une salle n'est écartée pour cause de distance qu'au-delà de 20 km.

**Homonymes sans position.** Sans position de part et d'autre, deux salles homonymes d'un même département peuvent encore être confondues.

## Fonctionnement

**Délai d'apparition.** Après l'ajout d'un artiste ou d'une salle, la récupération est immédiate mais asynchrone : les concerts apparaissent en quelques secondes à quelques minutes.

**Jobs manqués.** Les jobs sont planifiés en mémoire : un cycle prévu pendant un arrêt du worker n'est pas rattrapé, le suivant reprend normalement.

**Recalcul des correspondances.** Les correspondances de tous les utilisateurs sont recalculées après chaque cycle, ce qui convient à un petit nombre de comptes.

**Import de préférences.** Une salle importée inconnue de l'instance est créée sans lieu de billetterie : ses concerts n'arrivent que lorsqu'une source la publie ou qu'un lieu Eventim lui est associé.
