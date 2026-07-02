# Manuel utilisateur

## Première connexion

Strapontin est invite-only. Pour accéder à l'application :

1. L'administrateur crée ton compte depuis `/admin` en saisissant ton email
2. Tu reçois un email avec un bouton **"Créer mon compte →"** (lien valable 24 heures)
3. Tu cliques sur le lien — une page s'affiche pour choisir ton **identifiant** et ton **mot de passe** (12 caractères minimum)
4. Ton compte est activé et tu es connecté directement — tu arrives sur l'accueil

---

## Suivre des artistes

Depuis **Mes artistes** dans le menu :

1. Tape le nom de l'artiste dans le champ de recherche
2. L'application interroge la base locale, Wikidata puis Deezer → une liste de suggestions apparaît, avec une description sous le nom (badge « wikidata ») pour t'aider à distinguer les homonymes
3. Clique sur **Suivre** — les concerts de cet artiste apparaissent dans **Mes spectacles** sous quelques secondes (fetch déclenché immédiatement)
4. Pour ne plus suivre un artiste, clique sur **Supprimer** dans la liste

Un nom d'attraction de type « hommage à » ou « tribute to » n'est pas accepté à l'ajout — suis directement l'artiste original.

---

## Suivre des salles

Depuis **Mes salles** dans le menu :

1. Tape le nom de la salle — l'application propose des correspondances depuis la base locale, OpenStreetMap (badge « osm ») et Ticketmaster (badge « TM »)
2. Si ta salle n'apparaît pas, utilise la **saisie libre** pour l'ajouter sans identifiant Ticketmaster (les concerts de cette salle remonteront via les fetches région, pas via un fetch dédié)
3. Clique sur **Suivre**
4. Pour retirer une salle, clique sur **Supprimer**

---

## Consulter ses concerts

**Mes spectacles** (`/spectacles`) regroupe tous les concerts qui correspondent à tes artistes ou salles suivis.

### Filtrer et trier

- **Chips en haut** : basculer entre "Mes artistes" / "Mes salles" / "15 prochains jours" / "Indisponibles"
- **Tri** : Par date · Nouveautés (concerts ajoutés récemment en base)
- **Filtres** : classification (musique, théâtre…), genre (Rock, Jazz…), artiste spécifique, mois — chaque sélecteur applique le filtre immédiatement sans cliquer sur un bouton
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

- Filtre par département, catégorie, genre, mois
- Bouton **Actualiser** pour relancer un fetch du département affiché

---

## Configurer ses préférences

Depuis **Paramètres** (`/parametres`) :

| Préférence                               | Description                                                                                                                                |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Départements                             | Les départements pour lesquels tu veux voir des concerts (ex. 75, 92, 93). Pour la Corse : 2A ou 2B.                                       |
| Concerts disponibles uniquement          | Masque les concerts dont la billetterie est fermée (annulés, complets…) sur l'accueil et Mes spectacles. N'affecte pas la page Découverte. |
| Thème                                    | Automatique (suit la préférence de l'appareil) / Clair / Sombre                                                                            |
| Nom / Email / Identifiant / Mot de passe | Modifier tes informations de compte                                                                                                        |

---

## Exporter et importer ses données

### Exporter

Dans `/parametres`, section "Données", clique sur **Télécharger (JSON)** → télécharge un fichier `strapontin-preferences-YYYY-MM-DD.json` contenant tes artistes, salles et configuration.

### Importer

1. Dans `/parametres`, section "Données", charge ton fichier JSON d'export
2. Choisis le mode :
   - **Fusionner** : ajoute les artistes/salles sans rien supprimer, union des départements
   - **Écraser** : remplace tous les artistes et salles
3. Coche **Importer la configuration** si tu veux aussi restaurer tes départements, filtres et préférences de notification
4. Valide

Les salles du fichier qui n'existent pas encore dans la base de l'instance cible sont ignorées silencieusement (elles apparaîtront après le prochain fetch région les couvrant).

---

## Aide et informations légales

Depuis **Aide** (`/aide`) :

- **Usage courant** : guide de prise en main
- **Données personnelles** : données collectées, finalité, hébergement, droits (export via Paramètres, suppression via l'admin)
- **Licence** : licence MIT condensée
- **Code source** : lien vers le dépôt Codeberg
- **Signaler un problème** : formulaire intégré (bug, suggestion, question) — envoi email à l'admin via Resend

---

## Administration (réservé admin)

Depuis `/admin` :

- **Créer un compte** : saisis l'email du nouvel utilisateur → un email d'invitation est envoyé (lien valable 7 jours). Sans Resend configuré, le lien est affiché dans le dialog pour transmission manuelle.
- **Lister les comptes** : voir tous les utilisateurs enregistrés avec leur rôle et leur statut
- **Modifier un compte** : nom d'affichage, email et rôle. Tout changement de rôle déclenche un dialog de confirmation.
- **Promouvoir administrateur** : le nouvel admin reçoit un email de notification automatique.
- **Rétrograder un administrateur** : la rétrogradation est différée de 7 jours ; l'admin concerné reçoit un email de préavis. La révocation peut être annulée pendant ce délai depuis la liste des utilisateurs. Impossible de rétrograder le seul administrateur restant.
- **Réinitialiser le mot de passe** : envoie un lien de reset par email (ou l'affiche si Resend non configuré)
- **Réinitialiser la 2FA** : permet de débloquer un compte dont l'application TOTP est inaccessible
- **Supprimer un compte** : supprime l'utilisateur et toutes ses données associées (cascade) — un email de notification est envoyé à l'utilisateur supprimé
- **Quota Ticketmaster** : consulte l'état du quota API (disponible / total / date de reset)
- **Configuration** : modifier les clés API depuis l'IHM (TICKETMASTER_API_KEY, RESEND_API_KEY, VAPID…)
- **Logs système** : consulter les 200 derniers événements (auth, admin, worker)
