# Sécurité

Les données conservées, les protections en place, la gestion des secrets et la conduite à tenir en cas d'incident. Pour les comptes et la connexion, voir [[Authentification]].

## Données personnelles

| Donnée                                 | Où                                            | Pourquoi                               |
| -------------------------------------- | --------------------------------------------- | -------------------------------------- |
| Email, identifiant, nom affiché        | `users`                                       | Contact, connexion, affichage          |
| Hash du mot de passe (bcrypt)          | `accounts`                                    | Connexion ; jamais en clair            |
| Secret de double authentification      | `users`, chiffré                              | Vérification des codes TOTP            |
| Date de dernière activité              | `users`                                       | Purge des comptes inactifs             |
| Artistes, salles suivis, préférences   | `user_artistes`, `user_salles`, `user_config` | Service rendu                          |
| Sessions et appareils (navigateur, OS) | `SPRING_SESSION`, `session_appareils`         | Connexion, liste des appareils         |
| Abonnements push                       | `push_abonnements`                            | Notifications                          |
| Adresse IP, identifiant, e-mail        | `logs_admin`, 30 jours                        | Connexions, accès refusés, audit admin |

Aucune donnée de paiement : la billetterie se fait chez Ticketmaster ou Eventim.

## Conservation et suppression

**Comptes inactifs** (job `gerer:comptes-inactifs`, chaque nuit à 0h20)

1. Un compte activé dont la dernière activité date de plus de 6 mois reçoit un email de relance.
2. Il dispose ensuite de 15 jours de grâce : toute utilisation de l'application, pas seulement une connexion, annule la purge.
3. Passé ce délai sans activité, le compte et toutes ses données sont supprimés.

La dernière activité est mise à jour par le web, au plus une fois par jour et par session. Un compte sans date d'activité n'est jamais relancé. Chaque relance ou suppression est journalisée ; à partir de 3 comptes touchés la même nuit, l'entrée passe en avertissement, car une telle vague signe plutôt une anomalie de la date d'activité qu'une inactivité réelle.

**Invitations jamais activées** (job `gerer:invites-expires`, chaque nuit à 0h25)

1. Au 6e jour, l'invité reçoit une relance avec un nouveau lien valable 7 jours, dont la date limite figure dans l'email.
2. Le compte invité n'est supprimé qu'une fois tous ses liens expirés.

**Invitations envoyées par un utilisateur** : expirée ou annulée, l'invitation est effacée, adresse invitée comprise, au bout de 30 jours. Supprimer un compte efface aussi les invitations à son adresse.

**Suppression d'un compte** (par l'utilisateur, un administrateur ou une purge) : effacement en cascade de ses sessions, mot de passe, liens en attente, artistes et salles suivis, préférences, correspondances et abonnements push. Les concerts, partagés par tous, restent.

**Journaux** : `logs_admin` est purgé après 30 jours (`purger:logs-admin`, une seule durée pour tous les types d'entrée). Il contient, selon l'événement, l'identifiant et l'adresse IP de chaque connexion réussie ou échouée, des refus de limitation de débit, des défis et activations de la double authentification, des réauthentifications d'administrateur (une saisie de connexion qui n'est le nom d'aucun compte n'y figure que sous forme d'empreinte : ce peut être un mot de passe), et deux adresses e-mail en clair (compte créé par un administrateur, nouvelle adresse demandée par un utilisateur). Les autres adresses e-mail (envois, incidents Resend) n'y figurent que sous forme d'empreinte : SHA-256 tronqué à 64 bits, soit 16 caractères hexadécimaux. Ce n'est pas un pseudonyme : une adresse connue se retrouve par essai. Seuls les administrateurs lisent `logs_admin` (`/api/admin/**` exige le rôle `ADMIN`). La durée de 30 jours est une décision : elle laisse le temps d'enquêter sur une attaque ou un compte compromis ; la modifier suppose de revoir ce paragraphe.

## Protections

**Requêtes forgées depuis un autre site.** Une requête qui modifie des données (`POST`, `PUT`, `PATCH`, `DELETE` sur `/api/**`) est refusée (403) si `Sec-Fetch-Site` indique un autre site, si `Origin` diffère de celle de l'application, ou si l'en-tête `X-Requested-With: strapontin`, posé par le client de l'application, est absent. Un en-tête personnalisé impose une vérification CORS préalable qu'aucun autre site ne peut satisfaire. Seuls les appels entre serveurs (`/api/webhooks/`, `/api/interne/`), authentifiés par signature ou secret, en sont exemptés. Le jeton CSRF de Spring est désactivé : cette protection le remplace sans état côté serveur.

**Sessions et actions sensibles (3.2.3).** Un accès sans connexion ne crée plus de session (aucune requête n'est mémorisée pour être rejouée après la connexion). Une session se ferme au plus tard 90 jours après la connexion, 10 sessions au plus restent ouvertes par compte, et renommer ou supprimer un compte met à jour ou ferme ses sessions. Changer d'identifiant ou d'adresse e-mail et supprimer le compte exigent le mot de passe, et le code de double authentification s'il est activé (5 échecs en 15 minutes, puis refus). Le compteur d'échecs de connexion est propre à chaque couple identifiant et adresse : un tiers ne bloque que sa propre adresse. Le compteur des essais de code de double authentification est incrémenté en une seule instruction SQL, sans course entre requêtes simultanées. Depuis 3.2.4, activer la double authentification est refusé (409) sur un compte qui l'a déjà, un code oublié ne compte plus comme un essai, et la suppression d'un compte ne peut pas retirer le dernier administrateur même si deux administrateurs se suppriment en même temps (une seule instruction SQL qui verrouille les administrateurs).

**Entrées et sorties bornées (3.2.3).** Un corps de requête de plus de 128 Ko (2 Mo pour l'import de préférences) est refusé avant l'authentification (413). Les réponses des services externes sont lues avec une taille maximale (2 Mo pour le JSON, 5 Mo pour une page), les numéros de page hors bornes reçoivent un 400, et les saisies écrites dans les journaux sont neutralisées (retours à la ligne, longueur). Un événement Resend rejoué n'est pas traité deux fois (`webhooks_resend_recus`). Le `robots.txt` des sites de salles est lu selon la RFC 9309 (règle la plus longue, `Allow`, jokers, `Crawl-delay`).

**Accès direct au serveur.** Une requête adressée à une adresse IP plutôt qu'au nom de domaine est refusée (403), ce qui empêche de contourner le reverse proxy. L'adresse du client est celle transmise par le proxy (`X-Forwarded-For`).

**Endpoints `/api/interne/` du web.** Protégés par un secret partagé ; après 10 secrets faux en 15 minutes depuis une même adresse, ils répondent 429.

**API interne du worker.** Elle n'écoute que sur 127.0.0.1 et exige un jeton dérivé par HMAC de `APP_CONFIG_SECRET` : une requête que le serveur web émettrait lui-même vers cette adresse (URL fournie par un utilisateur, par exemple) serait refusée.

**Adresses appelées par le serveur.** Les abonnements push sont limités aux services de push des navigateurs (voir [[Notifications-push]]). Les paramètres des requêtes vers les billetteries sont encodés : un nom d'artiste contenant `&`, `#` ou `+` reste une seule valeur.

**Limites de débit.** Connexion (par adresse et par compte), réinitialisation de mot de passe, changement d'email, de mot de passe et du TOTP (voir [[Authentification]]), recherches d'artistes et de salles (15 par minute et par utilisateur, plafond global par service externe), ajout d'artistes et de salles (100 par heure chacun), import de préférences (30 par heure), signalement d'erreurs JavaScript (20 par heure et par utilisateur, message identique ignoré), récapitulatif des erreurs (8 par jour).

**Validation des entrées.** Tout corps de requête passe par un objet validé (longueurs, formats) ; recherches bornées à 200 caractères ; requêtes SQL toujours paramétrées ; champs utilisateur échappés dans les emails ; identifiants Wikidata contrôlés (`Q` suivi de chiffres) avant tout appel.

**Identifiants reçus du navigateur.** Une salle et un artiste sont partagés entre les comptes : l'identifiant de lieu ou Wikidata joint à un ajout n'est rattaché qu'après confirmation par le serveur (élément Wikidata qui porte ce nom, lieu que la recherche propose sous ce nom).

**Liens envoyés par email.** Jetons aléatoires stockés hachés (SHA-256), préfixés par usage (`reset:`, `invite:`), à durée limitée. Les liens sont construits sur `PUBLIC_BASE_URL`, jamais sur l'en-tête `Host` de la requête ; sans elle, l'envoi est refusé.

**En-têtes HTTP** (valeurs servies en production, relevées sur `https://strapontin.kwaite.fr` ; Nginx Proxy Manager masque et remplace cinq en-têtes de Spring : `Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` et `X-Frame-Options`. Spring pose la même HSTS sans `preload` et une `Permissions-Policy` qui ajoute `payment=()`) :

| En-tête                     | Valeur                                                                                                                                                                                                                                       |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload`                    |
| `Content-Security-Policy`   | `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; manifest-src 'self'; worker-src 'self'; frame-ancestors 'none'; object-src 'none'; base-uri 'self'; form-action 'self'` |
| `X-Frame-Options`           | `DENY`                                                                                                                                                                                                                                       |
| `X-Content-Type-Options`    | `nosniff`                                                                                                                                                                                                                                    |
| `Referrer-Policy`           | `strict-origin-when-cross-origin`                                                                                                                                                                                                            |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` |
| `X-Robots-Tag`              | `noindex, nofollow` (et `robots.txt` interdisant tout)                                                                                                                                                                                       |

Sous WebKit (Safari), chaque liste déroulante produit dans la console une violation `style-src-attr` de cette politique : comportement du moteur, reproduit sur une page vide et absent de Chromium et de Firefox. La politique n'est pas assouplie pour la faire taire.

**Journaux applicatifs.** Jamais de mot de passe, de jeton ni de clé API ; les emails y figurent sous forme d'empreinte ; une clé Ticketmaster présente dans un message d'erreur est masquée.

## Secrets

| Secret                                                                          | Où                                                       |
| ------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Clés Ticketmaster, Resend, VAPID, webhook                                       | `app_config`, chiffré AES-256-GCM                        |
| `APP_CONFIG_SECRET` (clé de ce chiffrement)                                     | `/etc/opt/strapontin/strapontin.env` (root, `chmod 600`) |
| Mot de passe PostgreSQL                                                         | `strapontin.env`                                         |
| Mot de passe du rôle des migrations (`SPRING_FLYWAY_PASSWORD`)                  | `strapontin.env`                                         |
| `BACKUP_INTERNAL_SECRET`, `INTEGRITY_INTERNAL_SECRET`, `UPDATE_INTERNAL_SECRET` | `strapontin.env`                                         |
| Clé SSH de déploiement                                                          | Poste de l'administrateur, aucun secret dans la CI       |

L'application se connecte avec un rôle qui ne peut que lire et écrire les données ; la base et son schéma appartiennent à `strapontin_migration`, utilisé par les seules migrations (`scripts/separer-roles.sh`, appliqué à l'installation et à chaque déploiement). Lors d'un déploiement, la séparation est appliquée après la validation de la nouvelle version ; un échec est signalé et reprend au déploiement suivant. Le passage à la 3.2.7 se fait par un déploiement SSH : lancé par le bouton de l'administration, il s'exécuterait dans le bac à sable de l'ancienne unité, qui ne permet pas la séparation et masque `/root` à la référence AIDE (fausse alerte d'intégrité). Cette séparation protège d'une injection SQL, pas d'une exécution de code sur le serveur (le web et le worker lisent le même fichier d'environnement).

Modifier `PUBLIC_BASE_URL`, `RESEND_API_KEY` ou `RESEND_WEBHOOK_SECRET` depuis `/admin` demande le mot de passe de l'administrateur, et son code TOTP s'il est actif.

Le serveur refuse de démarrer sans `APP_CONFIG_SECRET`. Le changer sans la procédure de rotation rendrait illisibles toutes les clés de configuration et tous les secrets de double authentification.

### Rotation

`scripts/rotation-secrets.sh` (enveloppe de la commande `rotation-secrets` du module `exploitation-controle`), lancé en root sur le LXC, avec `--db`, `--app-config`, `--backup`, `--integrite`, `--mise-a-jour` ou `--tous` :

1. Contrôle d'intégrité préalable : refus si un fichier surveillé a changé hors déploiement (une compromission en cours se traite d'abord).
2. Copie horodatée de `.env` dans `/root/` (droits 600, hors des dossiers surveillés). Le mot de passe PostgreSQL est changé par l'entrée standard de `psql`, jamais en argument, et la sortie de `psql` n'est jamais affichée.
3. Génération des nouveaux secrets ; pour `APP_CONFIG_SECRET`, l'ancien est placé dans `APP_CONFIG_SECRET_PRECEDENT`.
4. Redémarrage et contrôle de santé ; au démarrage, le web rechiffre toute la configuration et les secrets TOTP avec le nouveau secret (journal « rechiffrement APP_CONFIG_SECRET terminé »), puis le script retire l'ancien secret.
5. En cas d'échec (redémarrage en erreur, services qui ne repartent pas, rechiffrement non confirmé), restauration de l'ancien `.env` et de l'ancien mot de passe PostgreSQL, puis redémarrage. Pour `APP_CONFIG_SECRET`, la nouvelle clé reste dans `APP_CONFIG_SECRET_PRECEDENT` (des valeurs ont pu être rechiffrées avec elle) jusqu'à confirmation du rechiffrement au journal ; une nouvelle rotation est refusée tant qu'elle est présente. Un échec après le retrait de l'ancienne clé est signalé sans retour arrière.
6. Régénération de la référence du contrôle d'intégrité, puis affichage des actions à faire hors serveur.

Hors serveur, si la base a pu fuiter : régénérer les clés Ticketmaster et Resend (et le secret de webhook) chez les fournisseurs et les saisir dans l'administration ; régénérer les clés VAPID (cela désabonne tout le monde) ; exiger un nouveau mot de passe de tous les comptes.

## En cas d'incident de sécurité

1. **Contenir.** Verrouiller les comptes suspects et fermer leurs sessions (Administration → Utilisateurs). Lire les journaux (`logs_admin`, `journalctl`) et le dernier contrôle d'intégrité pour dater et délimiter l'incident.
2. **Préserver.** Conserver une copie des journaux et une sauvegarde de la base avant toute correction.
3. **Faire tourner les secrets** exposés (procédure ci-dessus), puis les clés externes concernées.
4. **Prévenir les utilisateurs** par une communication d'incident (Administration → Communication) :
   - message affiché sur toutes les pages, y compris la connexion, jusqu'à sa clôture, masquable par chacun ;
   - envoi facultatif par email (refusé si le quota restant ne couvre pas tous les comptes) et par push ;
   - exigence facultative d'un nouveau mot de passe : toutes les sessions sont fermées sauf celle de l'administrateur, et la connexion reste refusée tant que l'utilisateur n'a pas défini un nouveau mot de passe par le lien reçu par email ;
   - chaque publication est journalisée.
5. **Vérifier** : santé des services, contrôle d'intégrité propre, connexions refusées tant que le nouveau mot de passe n'est pas défini, plus aucune activité suspecte.
6. **Corriger la cause** et la consigner dans un ticket.

## Provenance des mises à jour (3.2.0)

Une version n'est installée depuis l'administration que si ses fichiers viennent bien de la CI du dépôt. Pour chacun des cinq fichiers attestés de la release (`web.jar`, `worker.jar`, `mise-a-jour.jar`, `exploitation-controle.jar`, `exploitation.tar.gz`), le module de mise à jour compare d'abord le SHA-256 à `SHA256SUMS` (sixième fichier, non attesté), puis lit l'attestation de provenance publiée par GitHub pour cette empreinte (API publique, sans jeton) et la vérifie avec Sigstore (`sigstore-java`). Sont **épinglés** : le nom du certificat (le workflow `ci.yml` du dépôt sur le tag `vX.Y.Z` de la version), l'émetteur (GitHub Actions), l'adresse du dépôt, la référence git et le déclencheur (`push`). Un fichier signé sur `main` ne passe donc pas pour une release. La racine de confiance publique de Sigstore est mise à jour en ligne et conservée dans un cache.

- **Téléchargements** : HTTPS seulement, hôtes `github.com`, `api.github.com`, `objects.githubusercontent.com` et `release-assets.githubusercontent.com` (contrôlés à chaque redirection, 5 au plus), aucun identifiant dans l'adresse, 150 Mio au plus par fichier, taille annoncée respectée, empreinte comparée à `SHA256SUMS`, noms de fichiers sans chemin.
- **Versions** : strictement croissantes (SemVer, une pré-version précède sa version finale) ; une version égale ou inférieure à l'installée est refusée.
- **Installateur** : une demande (`demandes/*.json`, déposée par l'application) est retirée avant tout traitement, donc jamais rejouée. L'installateur prend le verrou d'exploitation, compare la version demandée à celle du `web.jar` installé (attribut `Implementation-Version` de son manifeste, que la CI contrôle sur les JARs construits), télécharge dans un dossier 0700, contrôle les sommes puis la provenance de chaque fichier (`web.jar`, `worker.jar`, `mise-a-jour.jar`, `exploitation-controle.jar`, `exploitation.tar.gz`), sauvegarde la base (`backup-local.sh` bloquante, `backup.sh` du NAS sans conséquence, comme `/deploiement-prod`), extrait l'archive d'exploitation, dépose les JARs en `.jar.new` et lance `update.sh` (verrou hérité). L'extraction passe par le `tar` du système après contrôle de chaque entrée : fichiers et dossiers seulement, sous `exploitation/`, aucun chemin absolu, aucun `..`, aucun lien ; chaque fichier doit figurer au manifeste avec la bonne somme et aucun autre ne doit rester. L'état (`etat/mise-a-jour.json` : étape, version cible, résultat, message) est écrit à chaque étape.
- **Côté application (admin)** : `GET /api/admin/mise-a-jour` donne la version en service, la version proposée, le dernier état et la présence d'une demande ; `POST` dépose la demande. L'application ne propose que la release publiée la plus récente et supérieure à l'installée, lue sur l'API publique de GitHub (cache de 10 minutes) et complète (les 6 fichiers attendus) ; les pré-versions ne sont proposées que sur le dev. Aucune version libre n'est acceptée. Réauthentification : mot de passe actuel **et** code TOTP, vérifiés ensemble (l'activation du TOTP est lue en base, jamais dans la session, figée à la connexion) (la réponse ne dit pas lequel est faux) ; un administrateur sans TOTP activé ne peut pas installer. Cinq échecs en quinze minutes bloquent les essais (429) sans verrouiller le compte. Une demande en attente ou une mise à jour en cours depuis moins d'une heure refuse toute nouvelle demande (409). L'application ne peut qu'écrire un fichier dans `/var/opt/strapontin/demandes` (`ReadWritePaths` de l'unité web) : même compromise, elle ne peut faire installer qu'une release attestée de la CI, plus récente que l'installée.
- **Mise à jour du dev sans interface** : `POST /api/interne/mise-a-jour-demande` (demande la version proposée) et `GET /api/interne/mise-a-jour-etat`, protégés par `UPDATE_INTERNAL_SECRET`, sans session ni TOTP, existent **uniquement sur le profil `dev`** (`@Profile("dev")`) : sur la prod, ces routes n'existent pas, et un test de contexte le garantit (profil `prod` et absence de profil : aucun bean). Leur autorisation d'accès libre n'est elle aussi posée que sur ce profil : en prod elles répondent 401 comme toute route inconnue de l'API (une autorisation posée partout les laisserait traverser la sécurité jusqu'au repli de l'application, qui sert la page d'accueil en 200), ce que `SecurityConfigurationRoutesDevTest` vérifie sur la vraie chaîne d'autorisations. La prod garde l'exigence du mot de passe et du TOTP.
- **Compte rendu** : à la fin, le module poste le résultat à `POST /api/interne/mise-a-jour-statut` (secret `UPDATE_INTERNAL_SECRET`, comme les autres endpoints internes) ; l'application l'écrit dans les journaux d'administration et envoie un e-mail à l'administrateur, que la mise à jour ait réussi ou non (une mise à jour réussie non demandée signale une session détournée). Un échec d'envoi ne fait jamais échouer la mise à jour : l'état fichier reste la référence. Le secret est créé par `preparer-mise-a-jour.sh` (provisionnement et chaque déploiement), jamais écrasé ; `rotation-secrets.sh --mise-a-jour` le renouvelle.
- **Dossier des demandes** : inscriptible par le compte applicatif (0750), lu et retiré par le module root. Le module ne lit qu'un fichier ordinaire de moins de 4 Ko, jamais un lien symbolique, dont la version, le demandeur et l'horodatage sont validés ; une demande compromise ne peut donc ni faire lire un autre fichier ni installer autre chose qu'une release attestée plus récente.
- **Essais** : la lecture des releases, la vérification de provenance et l'installateur sont testés hors ligne (fichier modifié, autre workflow, autre référence, autre dépôt, fichier de `main` présenté comme une release, entrée d'archive suspecte, somme différente, sauvegarde en échec : refusés), puis essayés en réel sur le dev (installation nominale, retour arrière automatique après des échecs provoqués). Le JAR exécutable `mise-a-jour.jar` est construit, attesté et publié avec la release. Il est lancé par `strapontin-mise-a-jour.service` (oneshot, root), que démarre `strapontin-mise-a-jour.path` quand un fichier `.json` apparaît dans `/var/opt/strapontin/demandes`. Durcissement : `ProtectSystem=strict` avec écritures limitées aux dossiers de l'application, de l'exploitation, des données variables, des unités, d'AIDE et du NAS, `PrivateTmp`, `ProtectHome`, familles d'adresses restreintes ; `NoNewPrivileges` est absent car la sauvegarde passe par `su` (setuid). La minuterie est activée par `preparer-mise-a-jour.sh`, appelé par le provisionnement et par chaque déploiement.
- **Limite** : l'attestation prouve qu'un fichier a été construit par le workflow du dépôt, pas que son code a été relu. Qui peut publier un tag sur le dépôt peut publier une release valide ; les protections sont le clic de l'administrateur, les versions croissantes, la règle du dépôt sur `main` et le retour arrière automatique de `update.sh`.

## Contrôle d'intégrité des fichiers (AIDE)

Un webshell ou un binaire remplacé ne laisse aucune trace applicative ; AIDE surveille donc les fichiers déployés sur les LXC prod et dev : les JAR (`/opt/strapontin/application`), les scripts et la configuration d'exploitation (`/opt/strapontin/exploitation`), le fichier d'environnement (`/etc/opt/strapontin`), les unités systemd de l'application (web, worker, sauvegardes, intégrité) et leurs drop-ins, ainsi que les tâches planifiées (`/etc/cron*`, `/var/spool/cron`) et les clés SSH autorisées de root (`/root/.ssh/authorized_keys`). L'unité de mise à jour, qui régénère la référence, lit donc `/root` en lecture seule (`ProtectHome=read-only`).

**Installation (3.1.5)** : le code et les scripts appartiennent à root et l'application n'y écrit rien ; son seul dossier inscriptible est `/var/log/strapontin` (journal d'accès, `LogsDirectory=`), avec `/tmp` privé au service ; le journal d'accès n'écrit que la méthode, le chemin sans paramètres et le statut, jamais le jeton d'un lien de réinitialisation ou d'invitation. Les unités web et worker portent `NoNewPrivileges`, `ProtectSystem=strict`, `PrivateTmp` et `ProtectHome` ; le compte de service n'a ni shell de connexion ni dossier personnel. Une application compromise ne peut donc ni remplacer un JAR ou un script que root exécute, ni lire le fichier d'environnement. La disposition suit le FHS 3.0 (paquet de `/opt`) .

- Contrôle quotidien à 4h (`strapontin-integrity.timer`) ; le résultat est envoyé au web (`/api/interne/integrite-statut`), journalisé, et une modification déclenche une alerte email.
- `update.sh` contrôle avant chaque déploiement : un fichier modifié hors des fichiers que le déploiement installe bloque la mise à jour de la référence et lève une alerte. Une simple recopie à contenu identique n'est pas un changement. Un retour aux JAR précédents après échec de santé régénère la référence, comme un déploiement réussi (depuis la 3.1.4 : le retour supprimait les `.jar.prev` attendus, d'où une fausse alerte d'intégrité le lendemain et à chaque déploiement suivant), sauf changement externe déjà détecté.
- Après un déploiement propre, la référence est régénérée.
- Le timer `dailyaidecheck` du paquet Debian est masqué : il analyse tout l'OS et n'envoie qu'un mail local jamais lu.

## Modèle de menace

L'application tourne dans un LXC privé, sur un VLAN isolé, derrière Nginx Proxy Manager.

| Menace                                     | Parade                                                                                                                 |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Accès sans compte                          | Toute route protégée sauf liste blanche ; inscription impossible                                                       |
| Élévation de privilèges                    | Rôle admin exigé sur `/api/admin/**` ; rétrogradation différée, dernier admin protégé                                  |
| Mot de passe deviné                        | Limitation des tentatives, double authentification, verrouillage par un admin                                          |
| Vol de session                             | Cookie `HttpOnly`, `Secure`, `SameSite=Lax` ; sessions fermées à tout changement de mot de passe ; liste des appareils |
| Requête forgée depuis un autre site        | Fetch Metadata, `Origin`, en-tête applicatif                                                                           |
| Appel par le serveur d'une adresse interne | Push limité aux services connus ; API interne à jeton                                                                  |
| Injection SQL, SPARQL, HTML                | Requêtes paramétrées ; identifiants validés ; échappement                                                              |
| Lien email détourné (en-tête `Host`)       | Liens construits sur `PUBLIC_BASE_URL` uniquement                                                                      |
| Jeton de lien volé en base                 | Jetons stockés hachés, à durée limitée                                                                                 |
| Fuite de secrets                           | `.env` hors git ; configuration chiffrée ; rotation outillée                                                           |
| Fichier altéré sur le serveur              | Contrôle d'intégrité quotidien et avant déploiement                                                                    |
| Saturation (quota, base)                   | Plafonds par utilisateur ; limites de débit ; `statement_timeout` PostgreSQL de 30 s                                   |

## Accès au serveur (3.2.1)

Le LXC n'accepte plus de mot de passe SSH, bannit les adresses qui échouent (fail2ban) et filtre son trafic entrant (nftables, refus par défaut). Sur un réseau en double pile, les mêmes règles couvrent l'IPv6 (`RESEAU_IPV6`, `PROXY_INVERSE_IPV6`). Le détail et le contrôle quotidien sont dans la page Exploitation.
