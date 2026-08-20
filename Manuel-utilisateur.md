# Manuel utilisateur

## Première connexion

Strapontin est invite-only. Pour accéder à l'application :

1. L'administrateur crée ton compte depuis `/admin` en saisissant ton email
2. Tu reçois un email avec un bouton **"Créer mon compte →"** (lien valable 24 heures)
3. Tu cliques sur le lien — une page s'affiche pour choisir ton **identifiant** et ton **mot de passe** (12 caractères minimum)
4. Ton compte est activé et tu es connecté directement — tu arrives sur l'accueil

À la première connexion, une **modale de bienvenue** (4 cartes : suivi artistes/salles, filtre département, notifications, installation PWA) s'affiche automatiquement une seule fois — navigable via **Suivant**/**Précédent**, se ferme par **Terminer** ou la croix. Rejouable à tout moment depuis **Aide** → **Revoir la présentation de bienvenue**.

Tant que les départements ne sont pas configurés, aucun artiste/salle n'est suivi, et aucune notification n'est activée, une **checklist des premiers pas** reste visible sur **Aide** — elle disparaît d'elle-même une fois les 3 étapes complétées. Après ton tout premier ajout d'artiste ou de salle, un toast rappelle d'activer les notifications dans Paramètres (affiché une seule fois).

---

## Accueil

**Mes prochains concerts** (`/`) est la page de démarrage de l'application. Contrairement à **Mes spectacles**, elle ne montre que les concerts de tes **artistes suivis**, groupés par artiste — jamais les concerts de tes salles suivies (ceux-ci n'apparaissent que sur `/spectacles`).

### Chips

- **Nouveau** : n'affiche que les concerts ajoutés en base depuis moins de 7 jours
- **Indisponibles** : inclut les concerts complets, annulés ou reportés (mêmes statuts que sur `/spectacles`)
- **Masqués** : bascule vers la liste des concerts et artistes que tu as masqués, avec un bouton **Réafficher**

### Groupement par artiste

Chaque artiste suivi ayant au moins un concert à venir forme un groupe avec toutes ses dates. Un groupe avec 2 dates ou plus affiche le badge **Tournée**.

### Badges

- **Nouveau** : sur le groupe si au moins une de ses dates est nouvelle, et sur chaque date individuellement
- **Annulé**, **Reporté**, **Complet**, **Prévente** : mêmes statuts que sur `/spectacles`

### Masquer un concert ou un artiste

- **Masquer** un concert individuel le retire de la liste sans toucher aux autres dates du même artiste
- **Masquer** un artiste entier (bouton sur l'en-tête du groupe) retire toutes ses dates à venir
- Le chip **Masqués** permet de retrouver et réafficher ce qui a été masqué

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
- **Filtres** : classification (musique, théâtre…), genre (Rock, Jazz…), mois, tri — chaque sélecteur applique le filtre immédiatement sans cliquer sur un bouton
- **Bouton "Filtrer"** : déclenche la recherche textuelle sur le nom de l'artiste (seul le champ texte nécessite une soumission du formulaire)

Le chip **Indisponibles** affiche ou masque les concerts complets (`offsale`), annulés (`cancelled`) et reportés sans date (`postponed`). Il est actif ou non par défaut selon la préférence "Masquer par défaut les concerts indisponibles" dans tes paramètres. Les concerts **reportés avec une nouvelle date** (`rescheduled`) sont toujours visibles car la date reste pertinente.

### Masquer un concert ou un artiste

Même mécanisme que sur l'accueil (voir section "Masquer un concert ou un artiste" ci-dessus) : un concert masqué depuis l'accueil ou depuis `/spectacles` disparaît des deux pages. Le chip **Masqués** bascule vers la liste de ce qui a été masqué, avec un bouton **Réafficher** par concert.

### Lire un concert

Chaque carte affiche : artiste, date, salle. Si un lien de billetterie est disponible, un bouton **Billets** apparaît.

Un badge coloré indique le statut d'un concert :

| Badge      | Couleur | Signification                                                                                                                                                                                                  |
| ---------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Complet    | Orange  | Billetterie fermée (`offsale`) — caché par défaut                                                                                                                                                              |
| Annulé     | Rouge   | Concert annulé (`cancelled`) — caché par défaut                                                                                                                                                                |
| Reporté    | Jaune   | Date déplacée (`rescheduled`) ou à confirmer (`postponed`) — `rescheduled` toujours visible, `postponed` caché par défaut                                                                                      |
| À vérifier | Jaune   | Le concert n'a pas été reconfirmé par sa source depuis plusieurs cycles de fetch consécutifs — l'information est peut-être obsolète, mais le concert reste affiché normalement (jamais masqué automatiquement) |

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

Sur Chrome/Edge desktop, une bannière propose automatiquement l'installation (**Installer**/**Plus tard**) après quelques visites — Safari et Firefox ne la déclenchent jamais, seule la méthode manuelle (ci-dessus, carte **Installer l'application**) fonctionne sur ces navigateurs.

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
