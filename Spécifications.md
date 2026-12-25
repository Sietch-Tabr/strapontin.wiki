# Spécifications fonctionnelles

Ce que fait Strapontin et selon quelles règles. Pour l'usage pas à pas, voir le [[Manuel-utilisateur]] ; pour l'administration, [[Administration]].

## Vue d'ensemble

Strapontin réunit les concerts et spectacles publiés en France par Ticketmaster et Eventim. Un utilisateur suit des artistes et des salles, reçoit automatiquement leurs nouvelles dates et explore l'offre de ses départements. L'accès se fait uniquement sur invitation.

## Fonctions principales

| Fonction               | Description                                                                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Suivre un artiste      | Recherche par nom (suggestions Deezer et base locale). Ses concerts sont récupérés aussitôt, puis à chaque cycle.                                                                                |
| Suivre une salle       | Recherche dans le référentiel, Ticketmaster ou OpenStreetMap. Ses concerts sont récupérés aussitôt si la salle est connue d'une billetterie.                                                     |
| Consulter ses concerts | Accueil (prochains concerts, nouveautés, tournées) et « Mes spectacles » (tous ses concerts, filtres par mois, genre, catégorie, tri).                                                           |
| Découvrir              | Tous les concerts des départements choisis, mêmes filtres.                                                                                                                                       |
| Être notifié           | Email ou push, à chaque nouvelle date, en récapitulatif quotidien à 12h ou hebdomadaire le dimanche à 12h ; prévente, report et annulation signalés.                                                                             |
| Gérer ses préférences  | Départements, concerts disponibles uniquement, thème, notifications, compte et double authentification, export et import JSON.                                                                   |
| Administrer            | Comptes et invitations, santé des jobs et des sources, anomalies à traiter, référentiel, configuration, communication aux utilisateurs, mise à jour de l'application depuis une release publiée. |

## Règles métier

**Correspondances.** Un concert est proposé à un utilisateur si son artiste est suivi, et qu'il a lieu dans l'un des départements choisis quand l'utilisateur en a choisi ; ou si sa salle est suivie, sans condition de département. Les correspondances sont recalculées après chaque cycle de récupération.

**Un concert, une fois.** Les publications d'un même concert, par une ou plusieurs billetteries, sont rapprochées en un seul événement (artiste, date, heure et salle). Voir [[Sources-de-données]].

**Rafraîchissement.** Artistes et salles suivis : 11 cycles par jour, toutes les deux heures de 5h à 23h, plus un à 1h. Départements de la page Découverte : une fois par nuit, à 3h. Un artiste ou une salle ajouté est récupéré immédiatement.

**Concerts disparus.** Un concert absent des billetteries pendant 5 cycles consécutifs est noté absent ; au-delà de 50, il est proposé à l'administrateur pour suppression, jamais supprimé d'office. Une salle que les billetteries ne renvoient plus du tout (au moins trois concerts à venir, tous absents) est signalée, et ses concerts ne sont pas proposés à la suppression.

**Annulation.** Un concert annulé le reste tant qu'aucune vente n'a été observée après l'annulation.

**Concerts passés.** Supprimés 7 jours après leur date.

**Tournée.** Sur l'accueil, un artiste suivi avec au moins deux concerts à venir voit ses dates regroupées.

**Inactivité.** Un compte inutilisé depuis 6 mois est relancé par email, puis supprimé après un délai de grâce sans activité. Toute utilisation de l'application compte comme activité.

## Limites par utilisateur

| Limite           | Valeur |
| ---------------- | ------ |
| Artistes suivis  | 500    |
| Salles suivies   | 200    |
| Abonnements push | 10     |
| Ajouts d'artistes, ajouts de salles | 100 par heure chacun |
| Imports de préférences | 30 par heure |
