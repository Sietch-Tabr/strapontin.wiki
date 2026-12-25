# Manuel utilisateur

Utiliser Strapontin au quotidien : suivre des artistes et des salles, consulter et filtrer ses concerts, régler ses notifications et son compte. L'administration a son propre guide : [[Administration]].

## Première connexion

Strapontin fonctionne sur invitation.

1. Un administrateur crée ton compte ; tu reçois un email « Créer mon compte » (lien valable 7 jours).
2. Le lien ouvre une page où tu choisis ton identifiant et ton mot de passe (12 caractères au moins).
3. Ton compte est activé et tu arrives sur l'accueil.

Une présentation en quatre étapes s'affiche la première fois ; elle se rejoue depuis Aide. Tant que tu n'as ni département, ni artiste ou salle suivi, ni notification activée, une liste des premiers pas reste visible dans Aide.

## Suivre des artistes et des salles

**Mes artistes.** Tape un nom : des suggestions s'affichent (base locale, Wikidata, Deezer), avec une description pour distinguer les homonymes. **Suivre** ajoute l'artiste ; ses concerts apparaissent en quelques secondes. Les hommages et tributes ne sont pas acceptés : suis l'artiste original.

**Mes salles.** Tape un nom : suggestions de la base locale, d'OpenStreetMap (badge « osm ») et de Ticketmaster (badge « TM »). Si la salle n'apparaît pas, ajoute-la directement par son nom ; ses concerts arriveront dès qu'une billetterie la publie.

Jusqu'à 500 artistes et 200 salles.

## Consulter ses concerts

**Accueil.** Les prochains concerts de tes artistes suivis, groupés par artiste ; un artiste avec au moins deux dates affiche le badge « Tournée ». Le badge « Date à confirmer » s'y affiche aussi, comme sur Découverte, avec son explication pour les lecteurs d'écran. Les concerts des salles suivies n'y figurent pas.

**Mes spectacles.** Tous tes concerts, artistes et salles suivis. Un pass valable plusieurs jours s'affiche « Date à confirmer » tant que la séance n'est pas connue.

- Raccourcis : Mes artistes, Mes salles, 15 prochains jours, Indisponibles.
- Filtres : catégorie, genre, mois ; tri par date ou par nouveauté ; recherche par nom d'artiste.
- **Masquer** retire un concert, ou toutes les dates d'un artiste, après confirmation ; le raccourci « Masqués » permet de les réafficher.
- Une soirée à plusieurs artistes apparaît sous l'artiste que tu suis, avec la mention de la tête d'affiche.

**Badges.**

| Badge      | Signification                                                                          |
| ---------- | -------------------------------------------------------------------------------------- |
| Nouveau    | Concert que tu n'as pas encore vu ; le badge disparaît après ton passage sur l'accueil |
| Prévente   | La vente n'est pas encore ouverte au public                                            |
| Complet    | Billetterie fermée                                                                     |
| Reporté    | Nouvelle date connue, ou date à confirmer                                              |
| Annulé     | Concert annulé                                                                         |
| À vérifier | La billetterie ne publie plus ce concert depuis plusieurs passages ; il reste affiché  |

Les concerts complets, annulés ou reportés sans date sont masqués par défaut (voir les préférences) et visibles avec le raccourci « Indisponibles », dont l'état suit toujours ce qui est affiché ; un message prévient s'il n'y a aucun concert indisponible à ajouter.

## Découvrir

**Découverte** montre tous les concerts de tes départements, même ceux d'artistes que tu ne suis pas : filtres par département, catégorie, genre et mois. Ses concerts sont mis à jour chaque nuit ; un administrateur peut relancer la récupération avec **Actualiser**.

## Paramètres

**Préférences.** Départements (codes séparés par des virgules ; 2A et 2B pour la Corse), affichage des seuls concerts disponibles, thème (automatique, clair, sombre). Le thème enregistré sur ton compte s'applique à chaque appareil à la connexion. Les actions qui effacent des données demandent une confirmation, et un nom d'artiste sans lettre latine ni chiffre est refusé à l'ajout.

Les départements limitent les concerts de tes artistes suivis ; ceux de tes salles suivies sont toujours affichés.

**Notifications.**

- Par email : jamais, à chaque nouvelle date, récapitulatif quotidien à 12h ou récapitulatif hebdomadaire le dimanche à 12h ; séparément pour tes artistes et tes salles.
- Par push : à activer sur chaque appareil, si ton navigateur le permet.
- Nouvelle version de l'application : option indépendante du canal, par push sur tes appareils abonnés, sinon par email ; une seule annonce par version. Désactivée avec la fréquence « jamais ».

**Compte.**

- Email, avec confirmation par un lien envoyé à la nouvelle adresse. Ton mot de passe est demandé, et le code de ton application d'authentification si la double authentification est activée.
- Identifiant : 3 à 30 caractères, lettres, chiffres, point, tiret, souligné. Même demande de mot de passe (et de code) pour le changer.
- Mot de passe : 12 caractères au moins ; le changer te déconnecte.
- Double authentification : à activer en scannant un QR code avec une application d'authentification, puis en confirmant avec ton mot de passe et le premier code affiché.
- Appareils connectés et abonnements push : liste, et révocation un par un. Dix appareils au plus restent connectés ensemble, et une session se ferme au plus tard 90 jours après la connexion.

**Invitations.** Tu peux inviter une personne par son adresse email : elle reçoit un lien valable 7 jours pour créer son compte, et aucun compte n'existe tant qu'elle ne l'a pas activé. Tu as au plus 2 invitations en attente (une invitation activée, expirée ou annulée libère sa place) ; le nombre restant s'affiche avant la saisie. Tu suis l'état de chaque invitation (en attente, activée, expirée, annulée), tu peux la renvoyer ou l'annuler. Les envois sont limités à 5 par heure ; annuler une invitation ne remet pas cette limite à zéro. Une invitation expirée ou annulée est effacée au bout de 30 jours. Si l'adresse a déjà un compte, tu reçois la même réponse qu'un envoi réussi.

**Données.**

- Export de tes artistes, salles et réglages au format JSON, et import avec fusion ou remplacement : voir [[Préférences-export-import]].
- Suppression de ton compte, après confirmation par ton mot de passe (et ton code de double authentification s'il est activé). Le dernier administrateur ne peut pas supprimer le sien.

## Quand la connexion est mauvaise

- **Connexion lente** (bandeau bleu) : une demande met plus de trois secondes à aboutir. L'application attend ; le bandeau disparaît dès la réponse.
- **Données gardées** : si le serveur ne répond pas à temps, l'application affiche les dernières listes que tu as consultées (accueil, Mes spectacles, Découverte, artistes, salles) avec leur ancienneté. Elles se remplacent d'elles-mêmes au retour de la connexion.
- **Serveur injoignable** : l'application n'obtient aucune réponse (serveur arrêté, réseau coupé). Les données affichées peuvent ne pas être à jour ; elle réessaie seule et recharge la page dès que le serveur répond.
- **Vous êtes hors ligne** : au premier lancement, sans aucune liste gardée, l'écran remplace les pages jusqu'au retour du serveur.

## Aide

La page Aide regroupe la prise en main, les données personnelles (ce qui est collecté et pourquoi), la licence, le lien vers le code source, et un formulaire pour signaler un problème ou faire une suggestion.

**Installer l'application.** Sur Chrome et Edge, une bannière propose l'installation après quelques visites. Sur Safari et Firefox, passer par le menu du navigateur (« Ajouter à l'écran d'accueil »).

## Compte inactif

Un compte inutilisé pendant 6 mois reçoit un email de relance, puis est supprimé après un délai de grâce s'il reste inutilisé. Toute utilisation de l'application, pas seulement la connexion, compte comme activité.
