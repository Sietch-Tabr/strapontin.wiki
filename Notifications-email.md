# Notifications email

Les emails que l'application envoie, à qui et quand, et les garde-fous qui protègent le quota d'envoi. Les envois passent par Resend ; les gabarits HTML sont dans `EmailTemplates` (web) et `EmailDigestTemplate` (worker).

## Emails envoyés

**Aux utilisateurs**

| Email                                  | Déclencheur                                                                             |
| -------------------------------------- | --------------------------------------------------------------------------------------- |
| Invitation (« Créer mon compte »)      | Un administrateur crée le compte ; lien valable 7 jours                                 |
| Réinitialisation du mot de passe       | « Mot de passe oublié » ou administrateur ; lien valable 1 heure                        |
| Confirmation de nouvel email           | Changement d'email dans les paramètres                                                  |
| Nouveaux concerts                      | Après un cycle, chaque jour à 12h ou le dimanche à 12h ; un concert trouvé par le plateau nomme l'artiste suivi « (avec X) », par email comme en push                                  |
| Connexion depuis un nouvel appareil    | Première connexion depuis un appareil inconnu                                           |
| Échecs de connexion répétés            | Plusieurs échecs de connexion sur son compte                                            |
| Compte verrouillé                      | Verrouillage par un administrateur                                                      |
| Double authentification réinitialisée  | Par un administrateur                                                                   |
| Promotion administrateur               | Rôle admin accordé                                                                      |
| Préavis de révocation administrateur   | Rétrogradation différée lancée (7 jours)                                                |
| Suppression du compte                  | Compte supprimé                                                                         |
| Relance et suppression pour inactivité | 6 mois sans activité, puis fin du délai de grâce                                        |
| Relance d'invitation                   | Invitation jamais activée au 6e jour, avec un nouveau lien valable 7 jours              |
| Notifications push arrêtées            | Dernier appareil push retiré, quels que soient les autres canaux ; une fois par perte   |
| Notifications push jamais activées     | Push coché sans aucun appareil abonné, dès qu'un concert l'attend depuis plus d'un jour |
| Clés push renouvelées                  | Régénération des clés VAPID : les appareils du compte sont supprimés                    |
| Nouvelle version                       | Annonce d'une version aux utilisateurs sans appareil push abonné ; une fois par version |
| Communication d'incident               | Publiée par un administrateur avec le canal email                                       |
| Confirmation d'un signalement de salle | Après le signalement d'une salle manquante                                              |

**Aux administrateurs** (adresse d'alerte configurée, à défaut le premier administrateur créé ; jamais l'adresse d'expédition)

| Email                                         | Déclencheur                                                   |
| --------------------------------------------- | ------------------------------------------------------------- |
| Récapitulatif des erreurs                     | Nouvelles erreurs dans les journaux, au plus 8 par jour       |
| Worker inactif                                | Aucune exécution depuis 3 heures                              |
| Sauvegarde en échec                           | Résultat d'une sauvegarde                                     |
| Intégrité des fichiers                        | Modification détectée par le contrôle quotidien               |
| Rebond ou plainte pour spam                   | Webhook Resend ; au plus un par heure et par type             |
| Signalement d'un utilisateur, salle manquante | Formulaires de l'Aide et de la page Salles                    |
| Quota Resend                                  | 80 % du quota du jour ou du mois                              |
| Mise à jour de l'application                  | Fin d'une mise à jour depuis l'administration, réussie ou non |

Sans clé Resend configurée, aucun email n'est envoyé : les liens d'invitation et de réinitialisation s'affichent alors dans l'administration.

## Récapitulatif des nouveaux concerts

Si un seul des deux canaux (email ou push) échoue, lui seul est retenté au cycle suivant ; un canal coupé depuis n'est plus repris. Un concert suivi à la fois par l'artiste et par la salle part sur chaque canal coché pour l'un des deux.

Par utilisateur, selon ses préférences : à chaque cycle (« dès qu'un concert est annoncé »), une fois par jour à 12h, une fois par semaine le dimanche à 12h, ou jamais ; séparément pour les artistes et les salles suivis, et séparément de la notification push. Il liste les concerts pas encore notifiés, signale prévente, report et annulation, puis les marque comme notifiés.

Un seul message est envoyé par cycle et par utilisateur : les annulations d'abord (une annulation incertaine est annoncée « à confirmer »), puis les nouveaux concerts, puis, le cas échéant, le signalement du dernier appareil push retiré. Des titres de section (« Annulations », puis les annonces) n'apparaissent que si le message mêle les deux. Le sujet dit l'essentiel : « Artiste en concert à Salle, Ville » pour un concert, « Artiste et N autres concerts viennent d'être annoncés » pour plusieurs, « N annulations et M nouveaux concerts » quand les deux se mêlent, « Annulation d'un concert de vos artistes » (suivi de « : à confirmer » si toutes sont incertaines). Chaque message HTML a sa version texte brut.

Les sujets des emails aux utilisateurs ne commencent pas par « Strapontin » (« Votre invitation à créer un compte », « Réinitialisation de votre mot de passe »…) ; ceux des alertes aux administrateurs gardent le préfixe « Strapontin : ». L'alerte de nouvelle connexion donne la date et l'heure de Paris, l'alerte d'échecs répétés le nombre de tentatives et la plage horaire, la relance d'inactivité la date limite de connexion (`EmailTemplatesSecurite`, `EmailCompteTemplate`).

Un nouveau compte reçoit par défaut le récapitulatif hebdomadaire des concerts de ses artistes suivis ; l'accueil propose d'emblée de le désactiver ou d'activer le push. Les comptes créés avant la 3.0.3 gardent leur réglage.

Quand le retrait automatique de son dernier appareil push laisse un utilisateur sans appareil (quels que soient ses autres canaux), ses choix push sont décochés et il reçoit un email qui en donne la cause et ce qu'il doit refaire (réactiver les notifications sur l'appareil, puis recocher les contenus), une seule fois par perte ; un bandeau reste affiché dans l'application jusqu'à ce qu'un appareil soit de nouveau abonné. L'email de nouvelle connexion nomme l'appareil (« PWA sur iPhone ») et garde le User-Agent brut en petit.

## Quota d'envoi

Le compte Resend gratuit autorise 100 emails par jour et 3 000 par mois.

- Le worker bloque les récapitulatifs une fois le quota atteint, et l'écrit en erreur dans les journaux.
- Le web alerte à 80 % du quota, après avoir recalé son compteur sur l'usage réel déclaré par Resend (un envoi hors de l'application resterait sinon invisible).
- Un e-mail bloqué n'est jamais annoncé comme envoyé : mot de passe oublié, identifiant oublié, invitation d'un utilisateur et signalements répondent « momentanément indisponible » (la même réponse pour toute adresse) ; un changement d'adresse n'est pas enregistré ; à la création d'un compte ou à la réinitialisation par un administrateur, le lien lui est affiché.
- Une relance avant suppression d'un compte (inactivité, invitation jamais activée) qui ne part pas laisse le compte en place et écrit une erreur dans les journaux, donc un e-mail à l'administrateur.
- Un concert signalé annulé puis remis en vente est signalé à nouveau.
- Une communication d'incident par email est refusée d'emblée si le quota restant ne couvre pas tous les comptes.
- Le compteur est partagé entre web et worker (`app_config`).

## Rebonds et plaintes

Resend appelle `POST /api/webhooks/resend` (signature Svix vérifiée avec `RESEND_WEBHOOK_SECRET`). Un rebond ou une plainte journalise l'événement et alerte les administrateurs, au plus une fois par heure et par type : cette limite empêche une boucle d'alertes de vider le quota. Un événement dont l'identifiant `svix-id` a déjà été traité est ignoré (mémoire des événements reçus) : une livraison répétée ne déclenche pas une seconde alerte. L'administration permet de consulter les événements, de les relancer, de renouveler le secret et de voir la liste de suppression Resend.

## Mise en place

1. Vérifier le domaine d'envoi dans Resend (enregistrements DNS).
2. Renseigner dans Administration → Configuration : la clé Resend, l'adresse d'expédition (`CONTACT_EMAIL`, sur le domaine vérifié), l'adresse publique de l'application (`PUBLIC_BASE_URL`, indispensable aux liens) et l'adresse d'alerte.
3. Créer le webhook Resend vers `https://<domaine>/api/webhooks/resend` et copier son secret de signature.
4. Envoyer un email de test depuis la Configuration.
