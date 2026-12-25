# Authentification

Comptes, connexion, sessions et double authentification : comment un utilisateur obtient et garde l'accès. Pour les protections associées, voir [[Sécurité]].

## Modèle

- Connexion par identifiant et mot de passe ; ni OAuth ni lien magique.
- Accès sur invitation, sans inscription publique. Deux rôles : utilisateur et administrateur.
- L'email sert au contact (invitation, réinitialisation, notifications), jamais d'identifiant de connexion.

**Identifiant** : 3 à 30 caractères (lettres, chiffres, `.`, `-`, `_`), insensible à la casse, modifiable par l'utilisateur. Le nom affiché, s'il a été personnalisé par un administrateur, n'est pas écrasé par un changement d'identifiant.

**Mot de passe** : 12 caractères au moins, sans règle de complexité (recommandation NIST SP 800-63B), haché en bcrypt.

## Créer un compte

**Premier administrateur.** Sur une instance vide, `/setup` crée un compte administrateur ; la page n'est plus accessible ensuite.

**Invitation.**

1. L'administrateur saisit l'email du futur utilisateur.
2. Un compte provisoire est créé, et un lien « Créer mon compte » valable 7 jours lui est envoyé (affiché dans l'administration si l'envoi d'email n'est pas configuré).
3. Le lien ouvre `/reset-password`, qui reconnaît une invitation : l'invité choisit son identifiant et son mot de passe (72 octets au plus en UTF-8, limite de bcrypt : une lettre accentuée en compte deux).
4. Le compte est activé et l'invité est connecté directement.

**Invitation par un utilisateur.** Depuis `/parametres`, un utilisateur invite une personne par son adresse email ; l'email part aussitôt et **aucun compte n'existe tant que le lien n'est pas activé** (l'invitation vit dans `invitations_utilisateurs`). Le lien ouvre le même `/reset-password` ; à l'activation, le compte est créé avec le rôle utilisateur et garde la trace de son parrain (`users.parrain_id`, visible dans l'administration). Supprimer ou verrouiller le parrain n'a aucun effet sur les comptes qu'il a déjà fait entrer ; une invitation en attente d'un parrain verrouillé ne peut pas être activée.

- **Plafond** : 2 invitations en attente au plus par utilisateur (réglable par un administrateur, de 0, invitation coupée, à 50, par utilisateur ou par défaut). Une invitation activée, expirée (7 jours) ou annulée libère le créneau ; le nombre total d'invitations activées n'est pas plafonné. Deux demandes simultanées ne peuvent pas dépasser le plafond (verrou sur la ligne du parrain).
- **Cadence** : 5 envois par heure et par utilisateur, 30 par jour au total (premier envoi et renvois), comptés dans `envois_invitations` : annuler une invitation ne remet pas la cadence à zéro. Valeurs réglables sans redéploiement (`INVITATIONS_ENVOIS_PAR_HEURE`, `INVITATIONS_ENVOIS_PAR_JOUR`, `INVITATIONS_PLAFOND_DEFAUT` dans `app_config`). Un dépassement répond 429 et est consigné dans `logs_admin` (identifiant du parrain, aucune adresse).
- **Anti-énumération** : une adresse déjà inscrite ou déjà invitée reçoit la même réponse qu'un envoi réussi, sans email ni invitation ; l'envoi compte dans la cadence.

Tant que l'invitation n'est pas utilisée, l'administration affiche « activation en attente ». Une invitation jamais activée est relancée puis supprimée.

## Mot de passe oublié

L'utilisateur saisit son email sur `/forgot-password` ; s'il correspond à un compte, un lien valable une heure lui est envoyé. La réponse est identique dans tous les cas, pour ne pas révéler quels emails ont un compte ; l'envoi du message se fait hors de la requête (fil virtuel), pour que la durée de la réponse ne trahisse pas non plus l'existence du compte. Un échec d'envoi est journalisé sans citer l'adresse.

Un utilisateur qui a oublié son identifiant le demande sur `/forgot-username` (lien « Identifiant oublié ? » de la page de connexion) : l'identifiant est envoyé à l'adresse du compte, avec la même réponse pour toute adresse et le même envoi hors de la requête. L'envoi est limité à 3 demandes par heure pour une adresse et à 30 par heure pour l'ensemble, afin de ménager le quota Resend ; un dépassement est consigné sans citer l'adresse.

## Connexion et sessions

- Sessions enregistrées en base (Spring Session JDBC) : elles survivent aux redémarrages.
- Cookie `SESSION` : `HttpOnly`, `Secure` en production, `SameSite=Lax` (`Strict` empêchait Safari de suivre un lien entrant), 30 jours prolongés à chaque requête sans jamais dépasser 90 jours après la connexion (`DureeSessionAbsolueFilter`), 10 sessions au plus par compte. Un accès sans connexion ne crée aucune session.
- Sans session, une page redirige vers `/login` et l'API répond 401 en JSON ; un accès refusé répond 403, en JSON pour l'API.
- L'activité réelle (une requête par jour et par session) met à jour la date de dernière activité, qui sert à la purge des comptes inactifs.
- Chaque utilisateur voit ses appareils connectés et peut en déconnecter un ; l'identifiant interne de session n'est jamais exposé au navigateur. Un appareil est identifié par son navigateur, son système et son mode (application installée ou onglet, annoncé par le front) : une mise à jour de version ne le change pas, et sans modèle d'appareil un iPad récent se présente comme un Mac et Windows 10 comme Windows 11. Les appareils déjà vus sont mémorisés à part des sessions (`appareils_connus`) : se déconnecter puis revenir ne relance pas l'alerte « nouvelle connexion ».

**Limitation des tentatives** (en fenêtre glissante, en mémoire : le plafond est vrai sur toute période de la durée indiquée) :

| Action                          | Limite                                             |
| ------------------------------- | -------------------------------------------------- |
| Connexion                       | 15 tentatives par 15 min et par adresse            |
| Connexion à un même compte      | 10 mots de passe faux par 15 min pour un même couple identifiant et adresse |
| Demande de réinitialisation     | 15 tentatives par 15 min et par adresse, 3 par heure pour une même adresse email (au-delà, ignorée sans le montrer) |
| Nouveau mot de passe            | 30 tentatives par heure                            |
| Changement de mot de passe      | 5 mots de passe actuels faux par 15 min (budget commun, voir ci-dessous) |
| Désactivation de la double authentification | 5 codes faux par 15 min                            |
| Changement d'adresse email      | 3 par heure et par compte, 2 par jour vers une même adresse |
| Activation de la double authentification | 5 mots de passe actuels faux par 15 min (comptés avec les lignes ci-dessous) |
| Changement d'identifiant ou d'adresse email, suppression du compte | 5 échecs par 15 min sur le mot de passe actuel et, si la double authentification est active, sur son code (comptés ensemble) |

Le changement de mot de passe, l'activation de la double authentification, le changement d'identifiant ou d'adresse email, la suppression du compte et la mise à jour depuis l'administration partagent un seul budget de 5 mots de passe actuels faux par 15 minutes et par utilisateur : une session volée n'a pas un budget par action. La tentative est comptée avant la vérification du mot de passe ou du code : des requêtes simultanées ne passent pas toutes sous le plafond. Les adresses IPv6 comptent par préfixe /64, y compris pour le verrouillage d'un compte. En production, `X-Forwarded-For` n'est accepté que du proxy inverse (Nginx Proxy Manager) et de la boucle locale : un poste du réseau local qui joint directement le port 8080 ne peut pas se faire passer pour une autre adresse. Les refus et le verrouillage d'un compte sont journalisés. L'accès au serveur par une adresse IP plutôt que par son nom de domaine est refusé (403), sauf en développement.

## Double authentification

Facultative, pour tout utilisateur, activée depuis Paramètres → Compte.

- RFC 6238 : HMAC-SHA1, 6 chiffres, fenêtre de 30 s, tolérance d'une fenêtre. Un même code n'est accepté qu'une fois.
- Secret aléatoire de 20 octets, chiffré en base comme les clés de configuration ; QR code généré par le serveur.
- À la connexion, le mot de passe ouvre une session partielle : toute autre page reste bloquée jusqu'au code.
- Cinq codes faux successifs ferment la session et bloquent la double authentification jusqu'à sa réinitialisation par un administrateur.
- Désactivation par l'utilisateur, en saisissant un code valide.

## Ce qu'un administrateur peut faire

Réinitialiser le mot de passe (lien envoyé) ou la double authentification, fermer toutes les sessions d'un utilisateur, verrouiller son compte (connexion refusée, sessions fermées) puis le déverrouiller, le promouvoir administrateur, ou le rétrograder avec un préavis de 7 jours. Le dernier administrateur ne peut être ni rétrogradé, ni verrouillé, ni supprimé.

## Nouveau mot de passe exigé après un incident

Une communication d'incident peut exiger un nouveau mot de passe de tous les comptes. Toutes les sessions sont alors fermées, sauf celle de l'administrateur qui publie ; à la connexion, un mot de passe correct est refusé (403, code `reinitialisation_requise`) tant que l'utilisateur n'en a pas défini un nouveau par « Mot de passe oublié ». Seul ce lien reçu par email lève l'exigence : un changement depuis les paramètres ne suffit pas, l'ancien mot de passe ayant pu fuiter.

## Comptes

- Changer d’identifiant, ou confirmer une nouvelle adresse email, déconnecte les autres appareils ; l'appareil en cours reste connecté, à jour. Le lien de confirmation ouvert sans session renvoie à la page de connexion.
- « Mot de passe oublié » sur un compte invité pas encore activé envoie une nouvelle invitation, qui remplace l’ancienne.
