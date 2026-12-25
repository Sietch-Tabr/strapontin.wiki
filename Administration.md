# Administration

Guide de la page `/admin`, réservée au rôle administrateur : ce que montre chaque onglet et comment traiter ce qu'il signale. Les points d'entrée de l'API sont dans [[Routes]].

## Les neuf onglets

### Tableau de bord

Une carte par tâche automatique (job), regroupées par thème : récupération des concerts, correspondances et notifications, qualité des données, comptes et sécurité, purges. Chaque carte donne le rôle du job, sa dernière exécution, sa durée, son résultat et sa prochaine exécution, et permet de le lancer à la main.

Un job inconnu du catalogue apparaît sous « À classer » et laisse une ligne d'avertissement dans les journaux.

Le quota Ticketmaster du jour y figure aussi : au-dessous de 500 appels restants, les cycles planifiés sont suspendus ; au-dessous de 50, tout appel Ticketmaster est annulé.

### À traiter

Tout ce qui attend une décision :

- **Anomalies détectées** par les contrôles automatiques, chacune décrite en clair avec la salle ou l'artiste concerné. Selon le cas :
  - _Répartir les concerts_ d'une salle qui mélange plusieurs lieux réels (vers une salle existante ou nouvelle, choisis par le nom publié par la billetterie) ; la fenêtre liste aussi tous les lieux des billetteries rattachés à la salle, Ticketmaster compris, présélectionnés d'après les noms choisis, et nomme ceux qui resteraient en place. Les deux salles sont ensuite déclarées distinctes : aucune fusion automatique ne les réunit ;
  - _Faux positif_ ou _Salles distinctes_ : la décision est mémorisée, la même anomalie n'est plus signalée ;
  - _Accepter le nom publié_ par Ticketmaster pour un artiste (nom de scène) ;
  - _Supprimer le concert_ (après confirmation) pour une date de festival attribuée à tort ou un concert en double sur deux salles distinctes ; le concert est nommé (artiste, date, salle) ;
  - _Marquer comme traité_ : la décision est mémorisée pour tous les types de signalement (deux fiches au même créneau, un produit Eventim sur deux fiches, un candidat Wikidata écarté, des lieux dispersés, deux salles au même lieu, etc.) : le signalement ne revient pas la nuit suivante tant que l'entité et ses lieux ou fiches concernés ne changent pas ; un contrôle se referme aussi de lui-même quand la donnée est corrigée ;
  - _Comparer et fusionner_ (doublon, même lieu, Wikidata partagé par deux salles) ouvre les deux salles côte à côte dans le Référentiel, déjà sélectionnées pour la fusion ; l'autre salle est nommée dans l'anomalie ;
  - _Aligner sur Wikidata_ pose sur la salle la position de son élément Wikidata (anomalie « Position de source éloignée de Wikidata », qui indique l'élément, les deux positions et l'écart de chaque lieu de billetterie : la position d'un lieu est réécrite par sa billetterie à chaque cycle, c'est donc la salle qui se corrige) ;
  - les adresses et les éléments Wikidata des détails s'ouvrent dans un nouvel onglet ;
  - _Voir la fiche_ ouvre la salle ou l'artiste dans le Référentiel.
  - « Salle dont plusieurs fiches ne sont plus renvoyées » : au moins trois fiches à venir absentes cinq fois. Quand toutes les fiches à venir de la salle sont dans ce cas, aucune n'est proposée à la suppression, la billetterie ayant sans doute changé.
  - Signalements d'intégrité ajoutés en 3.2.5 : « Nom amputé d'une lettre » (une clé normalisée à venir a perdu une lettre latine du nom brut) et « Salle sans département » (une salle sans département ne peut être rapprochée ni par position ni par filtre).
- **Concerts à confirmer** : concerts que les billetteries ne publient plus depuis longtemps. Les garder (_Annuler (garder)_) remet leur compteur à zéro et les déclare maintenus : ils ne sont plus jamais proposés à la suppression ; les supprimer est définitif. Une colonne _Situation_ indique ce que les billetteries en savent : _Même produit à une autre date_ (le produit Eventim est vivant sur une autre fiche de la salle, l'ancienne fiche est un doublon à supprimer), _Annoncé par une autre billetterie_ (vue depuis moins de sept jours, à garder) ou _Introuvable partout_ (à vérifier sur le site de la salle avant de supprimer).

### Référentiel

Salles et artistes connus de l'application (bascule en haut de l'onglet), avec leur statut, leurs sources et leurs identifiants Wikidata ou Deezer.

- Modifier le nom affiché (il remplace celui trouvé automatiquement ; vide, l'enrichissement reprend la main).
- Déclarer une salle à plusieurs scènes (case de la même fenêtre) : deux spectacles différents au même créneau y sont normaux, le contrôle des créneaux doubles ne les signale plus et la fusion nocturne ne les rapproche pas sur le seul créneau.
- Réinitialiser l'enrichissement pour qu'il soit refait au prochain passage nocturne.
- Fusionner deux doublons : concerts, abonnements et sources passent à celui conservé.
- Salles : répartir les concerts d'une salle par nom de lieu publié ; gérer son lieu Eventim (_Lieu Eventim_ : voir, saisir le nom exact tel qu'Eventim l'affiche, le tester avant de l'enregistrer, lancer sa récupération) ; filtrer les salles « sans source », un état normal (salle ajoutée à la main) et non une anomalie.
- Le statut « À vérifier » ou « Invalide » d'une salle nomme la source, le nombre de fetchs consécutifs sans résultat et la date de début, et dit s'il s'agit d'un identifiant probablement périmé ou d'une salle sans concert à venir. « À vérifier » : moins de 24 h de suspicion ; « Invalide » : plus. Pour un artiste, « Invalide » signifie que le nom publié par Ticketmaster ne correspond plus (date indiquée).
- Artistes : corriger l'identifiant Ticketmaster, ou accepter un écart de nom jugé normal.

### Sources

État des sources de données (Ticketmaster, Eventim, chaque site de salle avec ses salles, son dernier passage et son état, Deezer, Wikidata), puis la couverture par département : les départements sans aucun concert à venir, relevés chaque nuit, à examiner ou dont l'absence a été reconnue légitime (le département redevient à examiner s'il retrouve puis reperd ses concerts). Le lieu Eventim d'une salle se gère depuis le Référentiel.

### Journaux

Journal des événements de l'application (connexions, actions d'administration, jobs, erreurs), filtrable par niveau et par source. Un même avertissement (même source et même message) n'est écrit qu'une fois par 24 heures, qu'il vienne de l'application web ou des jobs : les accès non authentifiés à l'API, répétés par des sondages, ne noient plus le journal (l'adresse IP et le navigateur ne sont gardés que pour la première occurrence du jour). Les messages d'information sont masqués par défaut. Une erreur du navigateur indique la page, le mode d'affichage (application installée ou navigateur), l'état de la connexion et la visibilité de l'onglet ; une erreur masquée par le navigateur (« Script error. », script d'une autre origine ou extension, sans adresse ni pile d'appel) est consignée en avertissement et n'envoie pas d'alerte.

### Configuration

Clés de l'application (chiffrées en base) : Ticketmaster, Resend et son secret de webhook, adresse d'expédition, adresse publique de l'application, destinataire des alertes, lien affiché pour signaler un problème, clés VAPID. Aussi : les événements de webhook Resend (et leur relance), la liste de suppression d'emails Resend.

Régénérer les clés VAPID invalide tous les abonnements push : les utilisateurs doivent se réabonner.

### Communication

- **Bannière d'information** visible de tous les utilisateurs.
- **Notification de nouvelle version** : push aux utilisateurs qui l'ont activée (email pour ceux sans appareil abonné) (déplacée depuis Configuration en 3.0.4).
- **Communication d'incident**, placée en dernier sous « Communication exceptionnelle », nettement séparée : message affiché sur toutes les pages, y compris la connexion, avec envoi facultatif par email et par push, et exigence facultative d'un nouveau mot de passe. Dans ce dernier cas, toutes les sessions sont fermées (sauf celle de l'administrateur qui publie) et la connexion est refusée tant que le mot de passe n'a pas été réinitialisé par email. Un modèle de message est proposé ; la publication reste bloquée tant que ses champs entre crochets ne sont pas remplis.

### Utilisateurs

- Inviter un utilisateur par email (lien valable 7 jours, affiché à l'écran si l'envoi d'email n'est pas configuré).
- Modifier le nom, l'email et le rôle. Promouvoir un administrateur est immédiat ; le rétrograder passe par une révocation différée de 7 jours, avec préavis par email et possibilité d'annuler.
- Réinitialiser le mot de passe ou la double authentification, révoquer les sessions, verrouiller ou déverrouiller un compte, le supprimer.
- Le dernier administrateur ne peut être ni rétrogradé, ni verrouillé, ni supprimé.
- Invitations par les utilisateurs : la carte d'un compte indique qui l'a invité (`@parrain`) et permet de régler le nombre d'invitations en attente de ce compte (de 0, invitation coupée, à 50, ou retour à la valeur par défaut) ; le plafond par défaut se règle en tête de l'onglet. Chaque modification est consignée dans les logs. La cadence (5 envois par heure et par utilisateur, 30 par jour) se règle par `INVITATIONS_ENVOIS_PAR_HEURE` et `INVITATIONS_ENVOIS_PAR_JOUR` dans la configuration applicative.

### Mise à jour

Installe une nouvelle version de l'application sans passer par le serveur. L'onglet donne la version en service et, si une version publiée plus récente est disponible, un bouton « Installer la version X » (une seule version est proposée : la plus récente ; les pré-versions ne le sont que sur le dev).

- **Confirmation** : l'installation exécute du code sur le serveur, elle demande donc votre mot de passe **et** le code de votre application d'authentification. Sans double authentification activée sur votre compte, le bouton reste inactif et l'onglet vous y invite. Cinq essais ratés en quinze minutes bloquent la confirmation (le compte n'est pas verrouillé).
- **Avancement** : sept étapes s'affichent avec leur état (vérification, téléchargement, contrôle de la provenance, sauvegarde de la base, extraction, installation et redémarrage, contrôle de la version installée). L'application redémarre pendant l'installation : l'affichage reprend seul. En cas d'échec, l'étape et le motif sont indiqués et l'application reste sur sa version précédente (retour arrière automatique).
- **Après une réussite** : dans la page qui a suivi l'installation, un message confirme la version installée et un bouton « Recharger l'application » charge le nouveau front. Une fois la page rechargée, l'onglet se réduit à une ligne « Dernière mise à jour : version X installée le … » ; le détail des étapes n'est conservé que pour un échec, jusqu'à la prochaine demande.
- **Alertes** : un e-mail est envoyé à l'administrateur à chaque mise à jour terminée, réussie ou non ; une mise à jour réussie que vous n'avez pas demandée indique une session détournée.

Détail technique et garanties (provenance vérifiée, sauvegarde préalable, retour arrière) : [[Sécurité]].

Les actions qui effacent des données demandent une confirmation, « Annuler » présélectionné.

## Alertes envoyées aux administrateurs

| Alerte                            | Quand                                                                   |
| --------------------------------- | ----------------------------------------------------------------------- |
| Récapitulatif des erreurs         | Toutes les 15 minutes s'il y a de nouvelles erreurs, au plus 8 par jour |
| Worker inactif                    | Aucune exécution depuis 3 heures                                        |
| Quota d'emails Resend             | 80 % du quota du jour ou du mois atteint                                |
| Contrôle d'intégrité des fichiers | Modification détectée sur le serveur                                    |
| Sauvegardes                       | Échec d'une sauvegarde                                                  |
| Mise à jour de l'application      | Fin d'une mise à jour, réussie ou non                                   |
| Rebond ou plainte Resend          | Un événement de ce type reçu, au plus une fois par heure et par type    |

Elles sont envoyées à l'adresse d'alerte configurée, à défaut au premier administrateur créé. Les dates et heures qu'elles citent sont celles de Paris (`DatesAlerte`).
