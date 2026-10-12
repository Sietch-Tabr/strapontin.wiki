# Administration

Guide de la page `/admin`, réservée au rôle administrateur : ce que montre chaque onglet et comment traiter ce qu'il signale. Les points d'entrée de l'API sont dans [[Routes]].

## Les huit onglets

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
  - _Marquer comme traité_ ; un contrôle se referme aussi de lui-même quand la donnée est corrigée ;
  - _Voir la fiche_ ouvre la salle ou l'artiste dans le Référentiel.
- **Concerts à confirmer** : concerts que les billetteries ne publient plus depuis longtemps. Les garder remet leur compteur à zéro ; les supprimer est définitif.

### Référentiel

Salles et artistes connus de l'application (bascule en haut de l'onglet), avec leur statut, leurs sources et leurs identifiants Wikidata ou Deezer.

- Modifier le nom affiché (il remplace celui trouvé automatiquement ; vide, l'enrichissement reprend la main).
- Réinitialiser l'enrichissement pour qu'il soit refait au prochain passage nocturne.
- Fusionner deux doublons : concerts, abonnements et sources passent à celui conservé.
- Salles : répartir les concerts d'une salle par nom de lieu publié.
- Artistes : corriger l'identifiant Ticketmaster, ou accepter un écart de nom jugé normal.

### Sources

État des sources de données (Ticketmaster, Eventim, Deezer, Wikidata), puis les salles sans aucun lieu de billetterie et celles interrogées sur Eventim. Pour une salle, on saisit le nom exact du lieu tel qu'Eventim l'affiche, on le teste (nombre de concerts trouvés) avant de l'enregistrer, et on peut lancer sa récupération.

### Logs

Journal des événements de l'application (connexions, actions d'administration, jobs, erreurs), filtrable par niveau et par source. Les messages d'information sont masqués par défaut.

### Configuration

Clés de l'application (chiffrées en base) : Ticketmaster, Resend et son secret de webhook, adresse d'expédition, adresse publique de l'application, destinataire des alertes, lien affiché pour signaler un problème, clés VAPID. Aussi : les événements de webhook Resend (et leur relance), la liste de suppression d'emails Resend.

Régénérer les clés VAPID invalide tous les abonnements push : les utilisateurs doivent se réabonner.

### Communication

- **Bannière d'information** visible de tous les utilisateurs.
- **Notification de nouvelle version** : push aux utilisateurs qui l'ont activée (déplacée depuis Configuration en 3.0.4).
- **Communication d'incident**, placée en dernier sous « Communication exceptionnelle », nettement séparée : message affiché sur toutes les pages, y compris la connexion, avec envoi facultatif par email et par push, et exigence facultative d'un nouveau mot de passe. Dans ce dernier cas, toutes les sessions sont fermées (sauf celle de l'administrateur qui publie) et la connexion est refusée tant que le mot de passe n'a pas été réinitialisé par email. Un modèle de message est proposé ; la publication reste bloquée tant que ses champs entre crochets ne sont pas remplis.

### Utilisateurs

- Inviter un utilisateur par email (lien valable 7 jours, affiché à l'écran si l'envoi d'email n'est pas configuré).
- Modifier le nom, l'email et le rôle. Promouvoir un administrateur est immédiat ; le rétrograder passe par une révocation différée de 7 jours, avec préavis par email et possibilité d'annuler.
- Réinitialiser le mot de passe ou la double authentification, révoquer les sessions, verrouiller ou déverrouiller un compte, le supprimer.
- Le dernier administrateur ne peut pas être rétrogradé.

## Alertes envoyées aux administrateurs

| Alerte                            | Quand                                                                   |
| --------------------------------- | ----------------------------------------------------------------------- |
| Récapitulatif des erreurs         | Toutes les 15 minutes s'il y a de nouvelles erreurs, au plus 8 par jour |
| Worker inactif                    | Aucune exécution depuis 3 heures                                        |
| Quota d'emails Resend             | 80 % du quota du jour ou du mois atteint                                |
| Contrôle d'intégrité des fichiers | Modification détectée sur le serveur                                    |
| Sauvegardes                       | Échec d'une sauvegarde                                                  |

Elles sont envoyées à l'adresse d'alerte configurée, à défaut au premier administrateur créé.
