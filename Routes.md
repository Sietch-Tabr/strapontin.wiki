# Routes

Les pages de l'application et les points d'entrée de l'API, tels que déclarés dans le code. Toute route `/api/**` exige une session, sauf mention contraire ; une requête qui modifie des données doit porter l'en-tête `X-Requested-With: strapontin` et venir de l'application (voir [[Sécurité]]).

## Pages

| Page               | Contenu                                                |
| ------------------ | ------------------------------------------------------ |
| `/login`           | Connexion                                              |
| `/auth/totp`       | Code de double authentification                        |
| `/forgot-password` | Demande de réinitialisation du mot de passe            |
| `/forgot-username` | Demande d'envoi de l'identifiant oublié                |
| `/reset-password`  | Nouveau mot de passe, ou activation d'un compte invité |
| `/setup`           | Création du premier administrateur (instance vide)     |
| `/`                | Accueil : prochains concerts des artistes suivis       |
| `/spectacles`      | Mes spectacles : tous les concerts de l'utilisateur    |
| `/decouverte`      | Concerts des départements choisis                      |
| `/artistes`        | Artistes suivis                                        |
| `/salles`          | Salles suivies                                         |
| `/parametres`      | Préférences, notifications, compte, données            |
| `/parametres/totp` | Activation de la double authentification               |
| `/aide`            | Aide, données personnelles, signalement                |
| `/changelog`       | Nouveautés                                             |
| `/admin`           | Administration (rôle admin) : voir [[Administration]]  |

Toute autre adresse sans extension renvoie l'application, qui affiche la bonne page.

## API publique (sans session)

| Méthode | Route                              | Rôle                                                                                  |
| ------- | ---------------------------------- | ------------------------------------------------------------------------------------- |
| POST    | `/api/auth/login`                  | Connexion                                                                             |
| POST    | `/api/auth/forgot-password`        | Envoi d'un lien de réinitialisation                                                   |
| POST    | `/api/auth/forgot-username`        | Envoi de l'identifiant à l'adresse du compte                                          |
| GET     | `/api/auth/type-token`             | Nature d'un lien reçu (réinitialisation ou invitation)                                |
| POST    | `/api/auth/reset-password`         | Nouveau mot de passe depuis un lien                                                   |
| GET     | `/api/setup`, POST `/api/setup`    | État et création du premier administrateur                                            |
| GET     | `/api/incident`                    | Communication d'incident en cours                                                     |
| GET     | `/api/push`                        | Clé publique VAPID et disponibilité du push                                           |
| GET     | `/manifest.json`                   | Manifeste de l'application installable                                                |
| POST    | `/api/webhooks/resend`             | Événements Resend (signature vérifiée)                                                |
| POST    | `/api/interne/backup-statut`       | Résultat d'une sauvegarde (secret partagé)                                            |
| POST    | `/api/interne/integrite-statut`    | Résultat du contrôle d'intégrité (secret partagé)                                     |
| POST    | `/api/interne/mise-a-jour-statut`  | Issue d'une mise à jour, journal et e-mail (secret partagé)                           |
| POST    | `/api/interne/mise-a-jour-demande` | Demande la version proposée, sans TOTP (secret partagé, **profil dev seulement**)     |
| GET     | `/api/interne/mise-a-jour-etat`    | Versions et dernier état de la mise à jour (secret partagé, **profil dev seulement**) |

## Utilisateur

| Méthode      | Route                                                                   | Rôle                                                           |
| ------------ | ----------------------------------------------------------------------- | -------------------------------------------------------------- |
| GET          | `/api/auth/me`, `/api/session`                                          | Utilisateur connecté                                           |
| POST         | `/api/auth/totp`                                                        | Second facteur (session partielle après le mot de passe)       |
| GET          | `/api/banniere/json`                                                    | Bannière d'information                                         |
| POST         | `/api/auth/logout`                                                      | Déconnexion                                                    |
| GET          | `/api/accueil`                                                          | Concerts de l'accueil                                          |
| POST         | `/api/accueil/marquer-vus`                                              | Les nouveautés sont vues                                       |
| GET          | `/api/spectacles`                                                       | Concerts de l'utilisateur, filtrés et paginés                  |
| PATCH        | `/api/spectacles/matches/{concertId}`                                   | Masquer ou réafficher un concert                               |
| POST         | `/api/spectacles/masquer-artiste`, `/api/spectacles/demasquer-artiste`  | Masquer ou réafficher un artiste                               |
| GET          | `/api/decouverte`                                                       | Concerts des départements                                      |
| GET, POST    | `/api/artistes`                                                         | Lister, rechercher et suivre des artistes                      |
| DELETE       | `/api/artistes/{artisteId}`                                             | Ne plus suivre un artiste                                      |
| GET, POST    | `/api/salles`                                                           | Lister, rechercher et suivre des salles                        |
| DELETE       | `/api/salles/{salleId}`                                                 | Ne plus suivre une salle                                       |
| POST         | `/api/salles/signaler`                                                  | Signaler une erreur sur une salle                              |
| GET          | `/api/user/config`                                                      | Préférences                                                    |
| PATCH        | `/api/user/config/departements`, `/notifications`, `/filtres`, `/theme` | Modifier une préférence                                        |
| GET, POST    | `/api/user/config/onboarding`, `/api/user/config/onboarding-vu`         | Présentation de bienvenue                                      |
| GET          | `/api/user/config/canal-perdu`, `/departements-sans-concert`            | Canal de notification perdu, départements choisis sans concert |
| GET          | `/api/user/profile`                                                     | Profil                                                         |
| PATCH        | `/api/user/identifiant`                                                 | Changer d'identifiant (mot de passe et code TOTP si activé)    |
| POST         | `/api/user/password`                                                    | Changer de mot de passe                                        |
| DELETE       | `/api/user`                                                             | Supprimer son compte (mot de passe et code TOTP si activé)     |
| GET          | `/api/user/appareils`                                                   | Appareils connectés                                            |
| DELETE       | `/api/user/appareils/{appareilId}`                                      | Déconnecter un appareil                                        |
| GET          | `/api/parametres/stats`                                                 | Nombre d'artistes et de salles suivis                          |
| POST         | `/api/parametres/email-change`                                          | Changer d'email (mot de passe et TOTP ; confirmation envoyée)  |
| GET          | `/api/parametres/confirmer-email`                                       | Confirmation du nouvel email (sans session : page de connexion) |
| GET, POST    | `/api/invitations`                                                      | État et liste de ses invitations, inviter une personne         |
| POST         | `/api/invitations/{id}/renvoyer`                                        | Renvoyer une invitation en attente                             |
| DELETE       | `/api/invitations/{id}`                                                 | Annuler une invitation en attente                              |
| POST, DELETE | `/api/push`                                                             | Abonnement et désabonnement push                               |
| GET          | `/api/push/abonnements`                                                 | Abonnements push de l'utilisateur                              |
| POST         | `/api/push/tester`                                                      | Notification de test                                           |
| GET          | `/api/totp/setup`                                                       | Secret et QR code de double authentification                   |
| POST         | `/api/totp/confirmer`, `/api/totp/desactiver`                           | Activer ou désactiver la double authentification               |
| GET          | `/api/preferences`                                                      | Export des préférences                                         |
| POST         | `/api/preferences/importer`                                             | Import des préférences (voir [[Préférences-export-import]])    |
| GET          | `/api/aide/config`                                                      | Réglages de la page Aide                                       |
| POST         | `/api/aide/signalement`                                                 | Signaler un problème                                           |
| GET          | `/api/changelog/nouveaute`                                              | Nouveautés non vues                                            |
| POST         | `/api/changelog/marquer-vue`                                            | Nouveautés vues                                                |
| POST         | `/api/client/erreur`                                                    | Remontée d'une erreur JavaScript (débit limité, sans session : `warn` et plafond commun) |

## Administration (rôle admin)

| Méthode       | Route                                                               | Rôle                                                                              |
| ------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| GET           | `/api/admin/jobs`                                                   | Tableau de bord : jobs, catalogue, quota Ticketmaster                             |
| POST          | `/api/decouverte/fetcher`                                           | Relancer la récupération d'un département                                         |
| POST          | `/api/admin/jobs/relancer`, `/api/admin/relancer`                   | Lancer un job, ou les récupérations                                               |
| GET           | `/api/admin/signalements`                                           | Anomalies à traiter, avec leur catalogue                                          |
| POST          | `/api/admin/signalements/{id}/resoudre`                             | Marquer une anomalie comme traitée                                                |
| POST          | `/api/admin/signalements/{id}/supprimer-concert`                    | Supprimer le concert d'un signalement                                             |
| POST          | `/api/admin/signalements/{id}/aligner-position-wikidata`            | Aligner la position d'une salle sur Wikidata                                      |
| POST          | `/api/admin/signalements/contamination/{salleId}/accepter`          | Faux positif de salle mélangée                                                    |
| POST          | `/api/admin/signalements/doublon/{salleId}/distinctes`              | Déclarer deux salles distinctes                                                   |
| GET           | `/api/admin/concerts-a-confirmer`                                   | Concerts à confirmer                                                              |
| POST          | `/api/admin/concerts-a-confirmer/{uuid}/confirmer`, `/annuler`      | Supprimer ou garder un concert                                                    |
| GET, PATCH    | `/api/admin/salles`, `/api/admin/salles/{uuid}`                     | Référentiel des salles, nom affiché                                               |
| PATCH         | `/api/admin/salles/{uuid}/plusieurs-scenes`                         | Déclarer une salle à plusieurs scènes                                             |
| POST          | `/api/admin/salles/{uuid}/reinitialiser-enrichissement`             | Refaire l'enrichissement d'une salle                                              |
| POST          | `/api/admin/salles/{uuid}/fusionner/{uuidCible}`                    | Fusionner deux salles                                                             |
| GET           | `/api/admin/salles/{uuid}/libelles-sources`                         | Noms de lieu publiés pour une salle                                               |
| GET           | `/api/admin/salles/{uuid}/lieux-sources`                            | Lieux publiés par les billetteries pour une salle                                 |
| POST          | `/api/admin/salles/{uuid}/repartir`                                 | Répartir les concerts d'une salle                                                 |
| GET, PATCH    | `/api/admin/artistes`, `/api/admin/artistes/{uuid}`                 | Référentiel des artistes, nom affiché                                             |
| POST          | `/api/admin/artistes/{uuid}/reinitialiser-enrichissement`           | Refaire l'enrichissement d'un artiste                                             |
| POST          | `/api/admin/artistes/{uuid}/ignorer-intervention`                   | Accepter le nom publié par Ticketmaster                                           |
| PATCH         | `/api/admin/artistes/{uuid}/identifiant-tm`                         | Corriger l'identifiant Ticketmaster                                               |
| POST          | `/api/admin/artistes/{uuid}/fusionner/{uuidCible}`                  | Fusionner deux artistes                                                           |
| GET           | `/api/admin/sources`                                                | État des sources, salles sans lieu ou avec lieu Eventim                           |
| GET           | `/api/admin/couverture-departements`                                | Couverture par département                                                        |
| PUT           | `/api/admin/salles/{salleId}/lieu-eventim`                          | Enregistrer le lieu Eventim d'une salle                                           |
| POST          | `/api/admin/couverture-departements/{dept}/reconnaitre`, `/rouvrir` | Reconnaître ou rouvrir une absence de concerts                                    |
| POST          | `/api/admin/salles/{salleId}/tester-lieu-eventim`                   | Tester un lieu Eventim                                                            |
| POST          | `/api/admin/salles/{salleId}/fetch`                                 | Récupérer les concerts d'une salle                                                |
| GET           | `/api/admin/logs`                                                   | Journaux                                                                          |
| GET, PATCH    | `/api/admin/config`                                                 | Clés de configuration                                                             |
| POST          | `/api/admin/config/tester-tm`, `/api/admin/config/tester-email`     | Tester la clé Ticketmaster, l'envoi d'email                                       |
| POST          | `/api/admin/vapid/generer`                                          | Régénérer les clés VAPID                                                          |
| GET           | `/api/admin/info`                                                   | Informations système                                                              |
| POST          | `/api/admin/notifier-version`                                       | Notifier une nouvelle version                                                     |
| POST, DELETE  | `/api/admin/banniere`                                               | Publier ou retirer la bannière                                                    |
| GET, POST     | `/api/admin/incident`                                               | Communication d'incident en cours, publication                                    |
| POST          | `/api/admin/incident/terminer`                                      | Clore la communication d'incident                                                 |
| GET, POST     | `/api/admin/mise-a-jour`                                            | Versions, état de la mise à jour ; demander l'installation (mot de passe et TOTP) |
| GET           | `/api/admin/webhooks/resend/evenements`                             | Événements de webhook Resend                                                      |
| GET           | `/api/admin/webhooks/resend/evenements/{id}/tentatives`             | Tentatives de livraison d'un événement                                            |
| POST          | `/api/admin/webhooks/resend/evenements/{id}/rejouer`                | Relancer un événement                                                             |
| POST          | `/api/admin/webhooks/resend/rotation-secret`                        | Renouveler le secret de signature                                                 |
| GET           | `/api/admin/webhooks/resend/suppressions`                           | Liste de suppression Resend                                                       |
| GET, POST     | `/api/admin/utilisateurs`                                           | Lister, inviter                                                                   |
| GET           | `/api/admin/invitations/reglages`                                   | Plafond par défaut et cadence des invitations                                     |
| PUT           | `/api/admin/invitations/plafond-defaut`                             | Modifier le plafond par défaut                                                    |
| PUT           | `/api/admin/utilisateurs/{userId}/plafond-invitations`              | Plafond propre à un utilisateur (nul : défaut)                                    |
| DELETE        | `/api/admin/invitations/envois`                                     | Vider la cadence d'envoi (profil dev, tests E2E)                                  |
| DELETE        | `/api/admin/rate-limits/connexion`                                  | Vider les limites de connexion (profil dev, tests E2E)                            |
| DELETE        | `/api/salles/rate-limits/signalement`                               | Vider les limites de signalement (profil dev, tests E2E)                          |
| PATCH, DELETE | `/api/admin/utilisateurs/{userId}`                                  | Modifier (nom, email, promotion), supprimer                                       |
| POST          | `/api/admin/utilisateurs/{userId}/reset-mdp`, `/reset-totp`         | Réinitialiser mot de passe ou double authentification                             |
| POST, DELETE  | `/api/admin/utilisateurs/{userId}/revoquer-admin`                   | Lancer ou annuler une rétrogradation différée                                     |
| POST          | `/api/admin/utilisateurs/{userId}/revoquer-sessions`                | Fermer toutes ses sessions                                                        |
| POST, DELETE  | `/api/admin/utilisateurs/{userId}/verrouiller`                      | Verrouiller ou déverrouiller un compte                                            |

## API interne du worker

Écoute uniquement en local (port 8081) et exige le jeton dérivé du secret de l'application ; seul le module web l'appelle.

| Méthode | Route                        | Rôle                                                                                                             |
| ------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| POST    | `/trigger/artiste`           | Récupérer les concerts de l'artiste ajouté (`artisteId`), ou de tous les artistes suivis sans paramètre (import) |
| POST    | `/trigger/salle`             | Récupérer les concerts de salles (identifiants préfixés)                                                         |
| POST    | `/trigger/job`               | Lancer un job par son type                                                                                       |
| POST    | `/trigger/tout`              | Lancer les récupérations                                                                                         |
| POST    | `/trigger/notifier-version`  | Notifier une nouvelle version                                                                                    |
| GET     | `/trigger/prochaines-exec`   | Prochaines exécutions planifiées                                                                                 |
| GET     | `/trigger/actif`             | Jobs en cours                                                                                                    |
| GET     | `/trigger/simulation-salles` | Simuler la résolution des salles par position (sans écrire)                                                      |

Actuator : port 9090 (web) et 9091 (worker), non exposés publiquement.
