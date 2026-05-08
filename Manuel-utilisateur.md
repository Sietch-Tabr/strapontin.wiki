# Manuel utilisateur

## Première connexion

Strapontin est invite-only. Pour accéder à l'application :

1. L'administrateur crée ton compte depuis `/admin` et te transmet un identifiant + mot de passe temporaire
2. Connecte-toi sur `/login`
3. La page `/first-login` s'affiche automatiquement — choisis ton nom, identifiant et un nouveau mot de passe (12 caractères minimum)
4. Tu arrives sur l'accueil : un message de bienvenue t'invite à ajouter des **artistes** et des **salles** pour voir tes premiers concerts

---

## Suivre des artistes

Depuis **Mes artistes** dans le menu :

1. Tape le nom de l'artiste dans le champ de recherche
2. L'application interroge MusicBrainz et la base locale → une liste de suggestions apparaît avec le nom canonique de chaque artiste
3. Clique sur **Suivre** — les concerts de cet artiste apparaissent dans **Mes spectacles** sous quelques secondes (fetch déclenché immédiatement)
4. Pour ne plus suivre un artiste, clique sur **Supprimer** dans la liste

---

## Suivre des salles

Depuis **Mes salles** dans le menu :

1. Tape le nom de la salle — l'application propose des correspondances depuis Ticketmaster et la base locale
2. Si ta salle n'apparaît pas, utilise la **saisie libre** pour l'ajouter sans identifiant Ticketmaster (les concerts de cette salle remonteront via les fetches région, pas via un fetch dédié)
3. Clique sur **Suivre**
4. Pour retirer une salle, clique sur **Supprimer**

---

## Consulter ses concerts

**Mes spectacles** (`/spectacles`) regroupe tous les concerts qui correspondent à tes artistes ou salles suivis.

### Filtrer et trier

- **Chips en haut** : basculer entre "Mes artistes" / "Mes salles" / "15 prochains jours" / "Indisponibles"
- **Tri** : Par date · Nouveautés (concerts ajoutés récemment en base)
- **Filtres** : classification (musique, théâtre…), genre (Rock, Jazz…), artiste spécifique, mois, budget — chaque sélecteur applique le filtre immédiatement sans cliquer sur un bouton
- **Bouton "Rechercher"** : déclenche la recherche textuelle sur le nom de l'artiste

Le chip **Indisponibles** affiche ou masque les concerts complets (`offsale`), annulés (`cancelled`) et reportés sans date (`postponed`). Il est actif ou non par défaut selon la préférence "Masquer par défaut les concerts indisponibles" dans tes paramètres. Les concerts **reportés avec une nouvelle date** (`rescheduled`) sont toujours visibles car la date reste pertinente.

### Lire un concert

Chaque carte affiche : artiste, date, salle. Si un lien de billetterie est disponible, un bouton **Billets** apparaît.

Un badge coloré indique le statut d'un concert :

| Badge   | Couleur | Signification                                                                                                             |
| ------- | ------- | ------------------------------------------------------------------------------------------------------------------------- |
| Complet | Orange  | Billetterie fermée (`offsale`) — caché par défaut                                                                         |
| Annulé  | Rouge   | Concert annulé (`cancelled`) — caché par défaut                                                                           |
| Reporté | Jaune   | Date déplacée (`rescheduled`) ou à confirmer (`postponed`) — `rescheduled` toujours visible, `postponed` caché par défaut |

### Tournées

Sur la page d'accueil (`/`), si un artiste que tu suis est en tournée (≥ 2 dates à venir), ses concerts sont regroupés sous un badge "Tournée · N dates".

---

## Découvrir des concerts

**Découverte** (`/decouverte`) affiche tous les concerts en base pour ton ou tes départements, indépendamment de tes artistes suivis.

- Filtre par département, catégorie, genre, mois, budget
- Si un département n'a pas été actualisé récemment, une bannière propose de **Actualiser** (relance un fetch) ou d'**Ajouter aux prefs**

---

## Configurer ses préférences

Depuis **Paramètres** (`/parametres`) :

| Préférence             | Description                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Départements           | Les départements pour lesquels tu veux voir des concerts (ex. 75, 92, 93)                                        |
| Rayon                  | Distance en km autour du centroïde du département                                                                |
| Concerts indisponibles | Masquer par défaut les concerts indisponibles — contrôle le chip "Indisponibles" sur l'accueil et Mes spectacles |
| Thème                  | Clair ou sombre                                                                                                  |
| Nom / Mot de passe     | Modifier tes informations de compte                                                                              |

---

## Exporter et importer ses données

### Exporter

Dans `/parametres`, clique sur **Exporter** → télécharge un fichier `strapontin-preferences-YYYY-MM-DD.json` contenant tes artistes, salles et configuration.

### Importer

1. Dans `/parametres`, charge ton fichier JSON d'export
2. Choisis le mode :
   - **Fusionner** : ajoute les artistes/salles/départements sans rien supprimer
   - **Écraser** : remplace tout
3. Coche **Importer la configuration** si tu veux aussi restaurer tes départements, rayon et filtres
4. Valide — un fetch est déclenché automatiquement pour les nouvelles données

---

## Aide et informations légales

Depuis **Paramètres** (`/parametres`), un lien en bas de page ouvre `/aide` qui contient :

- **Usage courant** : guide de prise en main (artistes, salles, spectacles, découverte, notifications, paramètres)
- **Données personnelles** : données collectées, finalité, hébergement, droits (export via Paramètres, suppression via l'admin)
- **Licence** : licence MIT condensée
- **Code source** : lien vers le dépôt Codeberg
- **Signaler un problème** : formulaire intégré (bug, suggestion, question)

---

## Administration (réservé admin)

Depuis `/admin` :

- **Créer un compte** : saisis l'email du nouvel utilisateur → un mot de passe temporaire est généré et affiché une seule fois → transmets-le à l'utilisateur
- **Lister les comptes** : voir tous les utilisateurs enregistrés
- **Supprimer un compte** : supprime l'utilisateur et ses données associées
- **Quota Ticketmaster** : consulte l'état du quota API (disponible / total / date de reset)
