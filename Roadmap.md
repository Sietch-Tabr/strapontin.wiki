# Roadmap

Ce que chaque version apporte aux utilisateurs et aux administrateurs, de la plus récente à la plus ancienne. Le détail technique de chaque changement se trouve dans l’historique git et les demandes de fusion.

## À venir

### 3.2.2 — en préparation

- **Concerts et salles** : un lot de la récupération par région n'échoue plus en entier à cause d'une salle dont le nom répète un mot (« Courbevoie Courbevoie ») ; les spectacles d'un théâtre dont la première page de résultats Ticketmaster n'a aucun concert (Essaïon) sont lus jusqu'au bout ; un lieu Eventim renommé est retrouvé par son code postal ; les soirées à deux plateaux du Triton sont lues.
- **Salles** : deux lieux distincts d'une commune à nom composé (Brie-Comte-Robert) ne sont plus confondus ; une salle renommée (L'Échappée, ex-Théâtre de Châtillon) n'existe plus en double quand une même séance les relie ; une salle dont la position est périmée après un déménagement est signalée aux administrateurs.
- **Concerts** : un concert annoncé sous un titre à deux artistes (Vitaa & Slimane) est une seule fiche, que l'on suive l'un ou l'autre.
- **Sécurité** : les adresses e-mail des journaux sont remplacées par une empreinte SHA-256 tronquée à la place d'un code de 32 bits qui pouvait confondre deux adresses ; la durée de conservation (30 jours) et la nature des données personnelles de `logs_admin` sont documentées.
- **Qualité** : l'analyse statique ajoute SpotBugs, contrôle les captures d'exceptions génériques et le refus des paramètres nuls, et la lecture des réponses JSON externes est typée.
- **Exploitation** : la chaîne d'intégration continue relance une commande Maven refusée par Maven Central (limite de débit, HTTP 429) au lieu d'exiger une relance manuelle du run, sans changer les fichiers livrés.
- **Exploitation** : la réconciliation Wikidata (salles et artistes) utilise le nouveau service de requêtes de Wikimedia, qui remplace celui arrêté le 30 juin 2027 : plus de requêtes de 20 à 30 s ni de dépassements de délai sur un cycle normal.
- **Exploitation** : l'alerte de baisse de volume reste affichée tant que le niveau n'est pas rétabli.
- **Robustesse** : un signalement ou une bannière sans type, un verrouillage de compte sans nom d'utilisateur, un résultat Nominatim ou Deezer incomplet, un champ Ticketmaster absent et une version d'application inconnue n'interrompent plus l'opération ; la restauration refuse un chemin d'environnement sans dossier avant toute action.

## Versions

### 3.2.1 — 23 novembre 2026

- **Concerts et salles** : les spectacles d'un lieu dont les premières pages de résultats sont des visites de musée (Institut du Monde Arabe) sont de nouveau rafraîchis ; les événements du Triton republiés sous une adresse suffixée sont lus ; deux productions de même titre dans deux salles proches (Casse-Noisette) ne sont plus signalées comme une séance en double ; la ville d'une salle suit sa commune réelle quand son code postal la confirme (Le K à Tinqueux).
- **Application** : au chargement complet d'une page, la session, la bannière système et l'alerte de canal de notification perdu ne sont plus demandées deux fois au serveur ; la bannière et l'alerte se relisent toujours à chaque changement de page.
- **Administration** : une séance suivie que sa billetterie ne renvoie plus depuis environ deux jours apparaît dans « À traiter » (« Fiche suivie que sa billetterie ne renvoie plus ») pour être vérifiée sur le site de la salle avant qu'elle ne soit proposée à la suppression.
- **Administration** : « Marquer comme traité » est conservé pour tous les types de signalement : les lieux dispersés et les salles au même lieu traités à la main ne reviennent plus la nuit suivante.
- **Salles** : un élément Wikidata qui est une œuvre d'art (statue, sculpture, peinture) n'est plus rattaché à une salle, et un rattachement déjà posé est invalidé par le contrôle nocturne.
- **Performances** : la recherche texte de Découverte répond en moins d'une milliseconde au lieu de 66 ms sur la copie de production du dev (même résultat) ; la normalisation des noms est environ deux fois plus rapide ; un index jamais utilisé (3 Mo, mis à jour à chaque écriture d'événement) est retiré. Des bancs de mesure rejouables sur noms réels (normalisation, correspondance floue) servent de référence aux futurs changements.
- **Exploitation** : l'alerte de baisse de volume d'un cycle se compare à la médiane des cinq derniers cycles et ne se déclenche plus à volume normal.
- **Exploitation et sécurité** : PostgreSQL 19 (la production y est passée le 23/11, application indisponible une vingtaine de secondes ; procédure de migration avec sauvegarde vzdump) ; réglages PostgreSQL définis une fois, appliqués et contrôlés chaque nuit ; `pg_stat_statements` pour identifier les requêtes coûteuses sans journaliser de paramètres ; SSH par clé seulement, fail2ban et pare-feu nftables ; contrôle quotidien du retard de mises à jour système et mise à jour hebdomadaire planifiable avec sauvegarde vzdump.
- **Dépendances** : Spring Boot 4.2.0 (Spring Framework 7.1, Spring Security 7.2, Spring Data 2026.1, HikariCP 7.1), Flyway 13.13.0, Logback 1.6.8, Guava 33.8.0, resend-java 4.31.0. Les en-têtes du proxy inverse se configurent par `server.request.header.forwarded.strategy`.

### 3.2.0 — 18 novembre 2026

- **Administration** : un onglet « Mise à jour » installe la dernière version publiée sur GitHub. Les fichiers sont vérifiés (sommes et provenance Sigstore épinglée sur le workflow du dépôt et le tag de la version), la base est sauvegardée avant tout remplacement, l'avancement s'affiche étape par étape, l'application revient seule à sa version précédente en cas d'échec et un e-mail rend compte du résultat. L'installation exige le mot de passe et le code de double authentification de l'administrateur ; cinq essais ratés en quinze minutes bloquent la confirmation.
- **Application** : un serveur arrêté ou muet affiche « Serveur injoignable », distinct de « Connexion lente » ; les vérifications faites en arrière-plan ne signalent plus de lenteur.
- **Exploitation et sécurité** : les six commandes d'exploitation (sauvegardes locale et NAS, restauration, rotation des secrets, contrôle d'intégrité, déclenchement de jobs) passent du shell à un module Java testé, les scripts n'en étant que des enveloppes. La restauration contrôle le fichier avant d'arrêter les services et s'arrête à la première erreur SQL ; la rotation des secrets revient en arrière si les services ne repartent pas et passe le mot de passe PostgreSQL par l'entrée standard, jamais en argument ; une seule opération à la fois sur un LXC (verrou d'exploitation) ; le dev se met à jour sans interface par une API interne réservée à son profil.
- **Projet** : le code, les tickets, le wiki et l'intégration continue sont sur GitHub (dépôt public). La CI construit, atteste et publie les versions (`SHA256SUMS`, quatre JAR, archive d'exploitation), et le déploiement livre ces fichiers attestés.

### 3.1.5 — 16 novembre 2026

- **Accueil** : la liste des prochains concerts, ou une roue de chargement, s'affiche aussitôt même sur une connexion lente ; le marquage « vu » ne la retarde plus et le badge « Nouveau » est visible lors de la visite où il apparaît.
- **Concerts et salles** : les spectacles Eventim de la catégorie « Sports mécaniques » (freestyle moto) sont rafraîchis comme les autres spectacles sportifs ; une salle retenue par clé forte n'est plus écartée pour un code postal différent (plus de salle provisoire) ; deux spectacles distincts au même créneau d'un théâtre à plusieurs scènes ne sont plus réunis sur une fiche (critère de titres durci : deux mots communs couvrant les trois quarts du plus court).
- **Application** : l'identité déclarée à Nominatim et Wikidata (nom, version courante, adresse du projet, contact de la configuration) n'est définie qu'à un endroit ; le lien du code source de l'aide suit la même source. Un compte sans droits d'administration qui ouvre `/admin` est ramené à l'accueil, sans appel refusé en arrière-plan.
- **Exploitation et sécurité** : arborescence des LXC conforme au FHS 3.0 (code et scripts à root, fichier d'environnement sous `/etc/opt`, sauvegardes sous `/var/opt`, journaux sous `/var/log`), unités web et worker durcies (`NoNewPrivileges`, `ProtectSystem=strict`, `PrivateTmp`, `ProtectHome`), compte de service sans shell, migration annulable au premier déploiement ; une seule liste des scripts livrés, avec contrôle de dérive des fichiers, des unités et de la configuration AIDE ; sauvegardes du dev et de la prod distinctes sur le NAS (préfixes `strapontin-dev_`, `strapontin-prod_`), le dev ne lançant plus de sauvegarde NAS à son démarrage ; `provision.sh` aligné sur les LXC en service.
- **Dépendances** : BouncyCastle 1.87, org.json 20260814, logback 1.6.7, vue-router 5.5.1, vite 8.3.8, eslint 10.15.0 (exception OSV minimatch retirée), @vitejs/plugin-vue 6.0.11, @unplugin-pwa/vite 0.0.6, lucide-static 1.73.0, postcss-html 2.0.1, Playwright 1.65.1.

### 3.1.4 — 10 novembre 2026

- **Invitations** : un utilisateur invite une personne par son adresse email depuis Paramètres (onglet Inviter) ; aucun compte n'existe avant l'activation du lien, le compte créé garde son parrain ; deux invitations en attente au plus (réglable par compte et par défaut dans l'administration), 5 envois par heure et par utilisateur et 30 par jour au total, un état par invitation, renvoi et annulation ; une adresse déjà inscrite reçoit la même réponse qu'un envoi réussi.
- **Notifications** : l'annonce d'une nouvelle version passe par email pour qui n'a aucun appareil push abonné, une seule fois par version quel que soit le canal ; perdre son dernier appareil push ne décoche plus cette option ; l'onboarding en parle.
- **Concerts et salles** : la ville d'une salle n'est plus remplacée par la commune voisine quand ses concerts nomment sa ville ; un lieu de billetterie n'est plus rattaché à une salle de code postal différent par simple inclusion de nom ; les produits Ticketmaster de prestation, d'hospitalité ou d'accès prioritaire ne sont plus des concerts ; les spectacles sportifs et les combats d'Eventim restent rafraîchis (les matchs d'équipe restent écartés) ; un produit Eventim dont la date ou l'heure change reste sur sa fiche ; les variantes d'intitulé d'un même programme au même créneau (Madeleine) sont fusionnées et un titre égal au nom du lieu prend le nom de l'ensemble qui joue ; les lieux Ticketmaster dont les fiches avaient atteint le seuil d'absences avant leur premier passage sont réinterrogés. Un concert ne se répète plus, et aucun ne manque, à la frontière de deux pages de Découverte et de Mes spectacles (tri total). La récupération par région ne compte plus d'absence aux fiches de théâtre et d'humour qu'elle ne demande pas : mesuré sur le dev, un seul passage en ajoutait une à 358 fiches Ticketmaster sur 798. Deux fiches de matchs Eventim (finale de la Coupe de France de hockey, Champagne Basket / ADA Blois) ont été retirées de la production après accord.
- **Administration** : tout signalement dont la condition a disparu se ferme seul, avec un test qui échoue si un contrôle signale sans prévoir sa fermeture ; nouveaux signalements (ville de salle contredite par sa position, prestation prise pour un concert, fiche recréée puis refusionnée chaque nuit) ; la liste des utilisateurs indique le parrain de chaque compte.
- **Exploitation et code** : sauvegardes écrites en une seule passe (dump compressé et `.env` à côté, plus de journaux), restauration des deux formats vérifiée par `scripts/tester-sauvegardes.sh` ; une règle, une valeur ou un accès n'est plus défini qu'à un endroit (cadenceur partagé, jeton interne, publication d'anomalies, envoi push, suivis, règles communes, quota Resend, `app_config`, fusion d'événements, tâches planifiées, pagination et dialogues front) avec des tests de garde, et détection de duplication bloquante (CPD côté Java, plafond côté front). `update.sh` régénère la référence d'intégrité AIDE aussi après un retour aux JAR précédents (le retour supprimait les `.jar.prev` attendus et provoquait une fausse alerte d'intégrité, `scripts/tester-update.sh`) ; un cycle de beans au démarrage du web (méthodes `@Bean` de `WebConfiguration` désormais statiques) est contrôlé par test. La suite E2E (1 487 tests, 14,5 minutes avec le traçage au premier retry) couvre en plus la pagination, les dialogues du référentiel, les invitations, le bandeau de canal perdu, la désactivation du TOTP et le signalement d'aide ; les limites de connexion et la cadence d'invitations sont remises à zéro en dev par le `global-setup`. Le profil lit l'état du TOTP en base.
- **Licence** : le dépôt passe de MIT à l'AGPL-3.0 ; une version modifiée proposée en ligne doit mettre son code source à disposition.
- **Dépendances** : jsoup 1.24.1, resend 4.30.0, spotless 3.11.0, logback 1.6.6, org.json 20260719 (avis GHSA-ghc9-756g-vrcv), vue 3.5.45, vite 8.3.7, stylelint 18, Playwright 1.65.0, osv-scanner 2.7.1.

### 3.1.3 — 2 novembre 2026

- **Concerts** : la ville d'une salle suit la commune réelle même quand sa position vient déjà de Wikidata (Le Transbordeur est à Villeurbanne, pas à Lyon) ; une séance publiée à l'ouverture des portes par une billetterie et au début du spectacle par l'autre reste une seule fiche (Zimmer90 à l'Élysée Montmartre) ; une séance que la billetterie ne renvoie plus sans heure est rapprochée de la séance horodatée de l'autre billetterie (Sting au festival Aluna) ; un concert qu'Eventim republie dans une autre salle ne laisse plus l'ancienne fiche affichée à côté de la nouvelle (Brooke Combe) ; un accès prioritaire ou une visite vendus seuls ne sont plus affichés comme des concerts, un billet combiné avec un spectacle reste affiché et son titre annonce la visite (Grand Rex, Priority Pass) ; un artiste affiche la même classification sur toutes ses fiches, la plus fréquente (Sellig, Vincent Dedienne) ; un concert intitulé « Artiste à l'Accor Arena » par la billetterie garde le nom de l'artiste (Sidiki Diabaté) ; un élément Wikidata à plusieurs identifiants Deezer n'en fixe aucun au hasard (Genesis) ; un lieu voisin n'est plus rattaché à une salle que la même billetterie nomme déjà autrement (Les Caves Saint-Sabin et La Comédie Bastille) ; une salle sans ville reçoit la commune de sa position (Opéra-Comique) et le vélodrome Amédée Détraux est à Baie-Mahault.
- **Administration** : un signalement d'écart de coordonnées Wikidata se ferme quand la salle reçoit son élément ; une erreur du navigateur indique la page et les conditions, et une erreur masquée par le navigateur n'envoie plus d'alerte ; un lieu Eventim est réinterrogé après trois jours sans observation.

### 3.1.2 — 1 novembre 2026

- **Concerts** : les billets de visite d'un musée, les entrées de parc et les produits de parking ne deviennent plus des concerts ; un spectacle que la billetterie republie à une autre date ou à une autre heure reste une seule fiche ; une fiche absente n'est plus fusionnée dans une autre date de la même série et une fiche gardée par un administrateur n'est jamais absorbée ; une séance publiée sans heure par une billetterie et avec une heure par l'autre n'apparaît plus en double ; une fiche revue n'est plus marquée absente ni à confirmer.
- **Salles** : deux salles dont les noms ne diffèrent que par un article collé (« Essaion » / « Théâtre de l'Essaion ») sont reconnues comme un seul lieu ; la ville d'une salle suit sa commune réelle (Le K est à Tinqueux) ; le nom d'une salle ne change plus deux fois par jour quand deux billetteries l'écrivent presque pareil.
- **Administration** : les concerts à confirmer indiquent leur situation (même produit vivant ailleurs, annoncé par une autre billetterie, introuvable) ; les signalements « séance dans deux salles » et « créneau double » ne concernent plus des productions homonymes de salles éloignées ni les théâtres à plusieurs salles, et un type de signalement qui déborde est signalé dans le journal ; un artiste dont le nom est publié plus long par Eventim n'est plus signalé à tort.
- **Application** : hors ligne juste après une connexion, sans donnée gardée, l'écran « Vous êtes hors ligne » s'affiche tout de suite, sans messages d'erreur, puis l'application se recharge au retour de la connexion.

### 3.1.1 — 27 octobre 2026

- **Appareils et connexions** : un même nom d'appareil (« PWA sur iPhone », « Chrome sur Android ») dans l'email de nouvelle connexion, la liste des sessions et les appareils de notification ; une mise à jour du navigateur ou du système ne déclenche plus l'alerte de nouvelle connexion, un nouveau navigateur, système ou mode (application installée) en déclenche toujours une.
- **Notifications push** : à la perte du dernier appareil, les choix push sont décochés et l'utilisateur est prévenu par email quels que soient ses autres canaux ; un appareil n'est retiré pour un échec passager qu'après cinq envois sur cinq jours, et jamais quand tout le service échoue. L'envoi repose sur `com.interaso:webpush` : `web-push`, `httpclient` 4 et `jose4j` sont retirés.
- **Sécurité** : le secret TOTP de l'administrateur, resté en clair, est chiffré au démarrage ; un secret en clair ou illisible est signalé.
- **Concerts** : une date annulée chez Eventim est indisponible, les fusions nocturnes ne sont plus défaites par Ticketmaster, un spectacle annulé n'absorbe plus son remplaçant, les hommages restent détachés de l'artiste imité, les séances déclarées dans deux salles sont signalées, les absences Eventim se comptent par lieu et les fiches hors horizon sont reprises par lieu.
- **Salles** : un lieu détruit ou une gare n'est plus retenu comme élément Wikidata, une salle reçoit la position et la commune de son élément Wikidata, un identifiant Eventim d'un autre artiste est signalé.
- **Exploitation** : `fetch:region` à 3 h et la réconciliation nocturne à 4 h 15 (plus aucun job quotidien dans la plage du changement d'heure) ; les avertissements npm et build sont déclarés avec leur cause et la pipeline échoue sur tout écart ; l'analyse des vulnérabilités admet une exception datée (27 novembre 2026) pour une dépendance du service worker sans correctif, à lever quand la chaîne de génération sera remplacée.

### 3.1.0 — 24 octobre 2026

- **Java 27** : l’application tourne sur Java 27 (Spring Boot 4.1.2), avec les en-têtes d’objets compacts et la prise en charge de TLS hybride post-quantique par défaut.
- **Concerts** : Une fiche suit son produit Eventim ou la page de son site de salle quand le titre ou l’horaire change, au lieu de doubler. Une date reportée par Ticketmaster est notifiée de nouveau et la date d’origine encore publiée ailleurs n’apparaît plus comme un autre concert. Les spectacles de théâtre et d’humour des départements suivis sont revus chaque jour, les fiches hors périmètre sont purgées, un hommage n’est plus rattaché à l’artiste imité, y compris par la récupération par lieu.
- **Salles et artistes** : Plus de renommage en alternance entre deux libellés d’une source, la commune accolée au nom n’en fait plus une sous-salle, la position suit Wikidata dès quelques centaines de mètres, la commune des sites de salles est lue même avec un trait d’union, « Rose » n’est plus « ROSÉ » et un humoriste ne reçoit plus le Deezer d’un musicien homonyme. Les recherches Nominatim et Wikidata avec accent ou virgule ne renvoyaient rien (double encodage) et fonctionnent de nouveau.
- **Notifications** : Paramètres > Notifications est mieux présenté, signale les modifications non enregistrées et demande quoi en faire à la sortie.
- **Administration** : L’onglet Sources liste chaque site de salle avec son dernier passage propre ; « Annuler (garder) » garde une séance pour de bon ; une décision prise sur un signalement n’est plus rouverte la nuit suivante ; nouveaux signalements (produit Eventim en double, fiches figées, salle sans commune). Les horaires des jobs sont réunis dans un seul registre.
- **Outillage** : Chaque mise en production est précédée d’une analyse des vulnérabilités connues des dépendances (Java et front) ; une bibliothèque vulnérable et inutilisée de l’envoi des notifications push a été retirée.
- **Fiabilité** : Plus de clé de session dupliquée à la première rafale de requêtes d’une session neuve ; l’email d’invitation invite au lieu d’annoncer un compte déjà créé.

### 3.0.6 — 18 octobre 2026

- **Concerts** : Quatre sources hors Ticketmaster et Eventim sont lues sur leur propre site, une fois par jour en journée : Le Triton, l'EMB de Sannois, L'Usine à Chapeaux et la billetterie Allmol Tickets (Antilles, Guyane). Un concert annoncé à deux heures voisines ou republié après un changement de salle n'apparaît plus en double, et le concert d'un hommage n'est plus rattaché à l'artiste imité.
- **Couverture** : Un département ou une salle suivie mal couverte par nos billetteries (outre-mer surtout) est présenté comme tel, au lieu d'« aucun concert ». Les départements sans concert sont relevés chaque nuit et visibles de l'admin, qui peut déclarer l'absence légitime.
- **Notifications** : Aucun push entre 22 h et 7 h (reprise à 7 h), digests à 12 h, réglages canal par canal avec la liste des appareils et leur dernier refus, notification de nouvelle version, format d'envoi push corrigé.
- **Hors ligne** : Les dernières données connues s'affichent sans connexion ou en connexion lente, avec leur ancienneté, et sont remplacées d'elles-mêmes au retour du réseau ; elles sont effacées à la déconnexion.
- **Sécurité** : Limites d'essais en fenêtre glissante partout (connexion par adresse et par compte, mot de passe oublié, changement d'email, de mot de passe, du TOTP, recherches), clés d'adresse IPv6 ramenées au /64, `X-Forwarded-For` accepté du seul proxy inverse en production.
- **Interface** : Boutons de formulaire à la largeur de leur libellé, formulaires de Compte alignés, actions discrètes soulignées, import « Fusionner » ou « Remplacer » expliqué, bouton principal moins éclatant en thème sombre, recherche d'artistes insensible aux espaces et résultats distinguables.
- **Administration** : Anomalies plus exploitables (adresses cliquables, autre salle nommée, comparaison puis fusion, position alignée sur Wikidata), lieu Eventim géré depuis le Référentiel des salles, statuts « À vérifier » et « Invalide » expliqués.
- … et d'autres changements, dans la page « Nouveautés » de l'application.

### 3.0.5 — 15 octobre 2026

- **Notifications** : La fréquence « Jamais » coupe aussi le push : les cases push sont décochées, côté serveur comme dans le formulaire et à l'import des préférences, et les comptes concernés sont alignés.
- **Concerts** : Un concert n'est plus absorbé par celui d'une autre salle donné le même soir sous un intitulé identique ; une salle n'alterne plus entre le nom Ticketmaster et le nom Eventim d'un concert fusionné.
- **Salles** : Les rues et impasses trouvées sur Wikidata ne sont plus retenues comme identifiant d'une salle ; une position de billetterie très éloignée de la fiche Wikidata est signalée.
- **Interface** : Charte graphique étendue à tous les éléments : couleurs, tailles de texte, espacements, rayons et thème sombre ne viennent plus que de variables communes, avec des rôles partagés (cadres, textes secondaires, liens de navigation, champs compacts) et un contrôle automatique complet. Le rendu reste le même, à quelques pixels près dans l'administration.
- **Administration** : Filtres de niveau des logs recolorés ; l'alerte de l'enrichissement des salles ne signale plus qu'une source en panne ou qui ne renvoie plus rien ; l'écart entre requêtes Wikidata passe à 4 secondes, ce qui supprime le refus (429) observé à chaque cycle de découverte.
- **Outillage** : Mises à jour de Vue, Vitest, lucide-static et okapibarcode.
- … et d'autres changements, dans la page « Nouveautés » de l'application.

### 3.0.4 — 12 octobre 2026

- **Concerts** : Une soirée à plusieurs artistes (festival, plateau partagé) apparaît pour chacun d'eux, et les suiveurs de chaque artiste du plateau sont notifiés.
- **Concerts** : Les départements d'outre-mer sont interrogés chez Ticketmaster ; un département choisi sans aucun concert est signalé à l'utilisateur. Un concert sans ville reprend celle de sa salle.
- **Accueil** : Filtre « Indisponibles » fidèle à ce qui est affiché, masquage confirmé, bouton « Masquer » toujours aligné à droite.
- **Interface** : Charte graphique formalisée et contrôlée automatiquement (un rôle de bouton, un style) ; la bannière d'information retrouve ses couleurs et ses animations.
- **Notifications** : Un appareil push en échec répété est retiré après cinq échecs, la cause est expliquée à l'utilisateur ; un push jamais activé est signalé.
- **Salles** : Deux salles d'une même ville ne sont plus réunies par le seul nom de la ville, ni deux théâtres par le seul mot « Comédie » (29 rapprochements erronés de moins sur les données réelles).
- **Administration** : Communication réorganisée (nouvelle version, incident à part), concerts signalés nommés et supprimables depuis À traiter, signalements sans faux positifs.
- … et d'autres changements, dans la page « Nouveautés » de l'application.

### 3.0.3 — 7 octobre 2026

- **Notifications** : Nouveau récapitulatif hebdomadaire (dimanche 10h), réglage par défaut d'un nouveau compte ; l'accueil propose d'activer l'email et le push.
- **Notifications** : La notification de test et le push des communications d'incident sont de nouveau envoyés ; un utilisateur privé de tout canal en est averti.
- **Interface** : Le bouton « Filtres » fonctionne sur mobile ; la recherche par nom a son propre bouton ; les messages sont rédigés sans termes techniques.
- **Compte** : L'identifiant et le mot de passe ont chacun leur consigne à la création du compte, et une seule règle d'identifiant s'applique partout.
- **Salles** : Un même lieu publié sous deux noms ne forme plus qu'une salle ; une salle interne est rattachée à son lieu ; la position suit la fiche Wikidata.
- **Concerts** : Une soirée de festival où l'artiste ne joue pas ne lui est plus attribuée.
- **Administration** : Répartition des salles sur tous les lieux des billetteries, fusions qui gardent tous les lieux, signalements nommés et expliqués.
- … et d'autres changements, dans la page « Nouveautés » de l'application.

### 3.0.2 — 5 octobre 2026

- **Sécurité** : Les notifications push ne peuvent plus être envoyées qu'aux services de push des navigateurs.
- **Compte** : Un compte utilisé régulièrement n'est plus considéré comme inactif : l'utilisation de l'application compte, pas seulement la connexion.
- **Concerts** : Un concert reporté par Ticketmaster n'apparaît plus en double : sa date et son heure sont mises à jour.
- **Salles** : Les salles sont reconnues grâce à l'adresse publiée par la billetterie : deux salles homonymes de villes différentes ne sont plus confondues.
- **Administration** : Nouvel onglet « À traiter » : les anomalies sont décrites en clair, avec la salle ou l'artiste concerné, et se traitent sur place, comme les concerts à confirmer.
- **Accessibilité** : Les fenêtres de confirmation et le champ des départements sont correctement annoncés par les lecteurs d'écran.
- **Salles** : Plusieurs salles qui mélangeaient les concerts de lieux différents (Comédie Bastille et Comédie de Paris, Théâtre Montmartre-Galabru et Élysée Montmartre, églises de l'Île Saint-Louis…) ont été séparées.
- … et 28 autres changements, dans la page « Nouveautés » de l’application.

### 3.0.1 — 29 septembre 2026

- **Sécurité** : En cas d'incident de sécurité, un message d'information s'affiche désormais sur toutes les pages, y compris la page de connexion, et peut être accompagné d'un email ou d'une notification push.
- **Concerts** : Les concerts à Paris et dans les départements les plus actifs étaient partiellement récupérés dans la page Découverte : ils le sont désormais en totalité.
- **Salles** : La source Digitick, qui ne couvrait plus aucune salle, a été retirée : le badge Digitick n'apparaît plus sur les salles.
- **Administration** : Nouvelle communication d'incident de sécurité dans l'onglet Bannière.
- **Sécurité** : Si un nouveau mot de passe est exigé suite à un incident, l'application vous redirige vers Paramètres → Compte jusqu'à ce qu'il soit changé.
- **Concerts** : Les concerts Eventim d'un département ne se limitaient plus qu'aux tout prochains jours : ils couvrent de nouveau les mois à venir.
- … et 6 autres changements, dans la page « Nouveautés » de l’application.

### 3.0.0 — 23 septembre 2026

- **Sécurité** : Un compte peut désormais être verrouillé par un administrateur en cas de besoin (ex. compromission suspectée) — l'utilisateur concerné ne peut plus se connecter tant que le verrou n'est pas levé.
- **Compte** : Un compte inactif depuis longtemps reçoit désormais un email de relance avant toute suppression pour inactivité, avec un délai de grâce.
- **Paramètres** : Une nouvelle option dans Paramètres → Notifications permet d'être notifié par push lors de la sortie d'une nouvelle version de l'application.
- **Concerts** : Plusieurs cas rares de concerts affichés en double (rapprochement automatique entre sources) ont été corrigés.
- **Sécurité** : Une alerte email est envoyée en cas de connexion depuis un nouvel appareil, ou de tentatives de connexion répétées échouées sur un compte.
- **Concerts** : Un concert pouvait, dans de rares cas, ne jamais afficher sa salle — il est désormais rattaché automatiquement dès que possible.

### 2.9.1 — 18 septembre 2026

- **Concerts** : Un nom d'artiste contenant une apostrophe (ex. Youssou N'Dour) pouvait ne pas être reconnu comme le même artiste selon la source d'origine des concerts.
- **Salles** : La ville affichée pour un concert pouvait redevenir incorrecte lors d'un nouveau cycle de récupération, après avoir déjà été corrigée.
- **Administration** : Le signalement automatique de salles en doublon dans le référentiel ne signale plus à tort deux salles légitimement distinctes reliées par une hiérarchie complexe/sous-salle, ni une salle dont l'identifiant technique n'est que son propre nom complété d'une ville.
- **Concerts** : Un complexe multi-salles suivi (ex. La Seine Musicale) pouvait afficher certains concerts en double lorsque les sources ne s'accordaient pas sur la sous-salle exacte.
- **Concerts** : La page Spectacles ou Découverte pouvait échouer à se charger lors d'une première visite sans aucun filtre actif.

### 2.9.0 — 10 septembre 2026

- **Administration** : Un nouvel onglet « Signalements » recense les incohérences détectées automatiquement dans le référentiel (salles, artistes) et permet de les résoudre manuellement.
- **Salles** : Deux salles distinctes dont le nom ne diffère que par un mot très court (ex. un simple article) ne sont plus mélangées à tort lors du rapprochement automatique.
- **Administration** : Un événement webhook Resend (email) en échec de livraison peut désormais être rejoué manuellement depuis la configuration.

### 2.8.8 — 9 septembre 2026

- **Apparence** : Le thème « Automatique » suit à nouveau la préférence sombre/claire du système — il restait bloqué en clair depuis la dernière mise à jour.

### 2.8.7 — 4 septembre 2026

Corrections internes, sans changement visible.

### 2.8.6 — 2 septembre 2026

Corrections internes, sans changement visible.

### 2.8.5 — 1er septembre 2026

Corrections internes, sans changement visible.

### 2.8.4 — 31 août 2026

- **Notifications** : Dans un digest regroupant plusieurs artistes, une séparation visuelle plus nette apparaît désormais entre les concerts d'artistes différents (email et notification push).
- **Compte** : Un problème de connexion réseau lors d'une demande de réinitialisation de mot de passe affiche désormais un message d'erreur clair, au lieu du message de confirmation habituel.
- **Notifications** : La mention « Prévente » apparaît désormais dans la notification push même quand plusieurs concerts sont regroupés dans le même digest — jusqu'ici visible uniquement dans l'email.
- **Notifications** : Une offre VIP/pack liée à un concert n'est plus notifiée à tort comme une ouverture de vente standard.

### 2.8.3 — 27 août 2026

Corrections internes, sans changement visible.

### 2.8.2 — 26 août 2026

- **Concerts** : Un concert marqué « À vérifier » n'est plus affiché indéfiniment si aucune source ne le reconfirme jamais — il est retiré après plusieurs jours de silence continu.

### 2.8.1 — 21 août 2026

- **Administration** : Un écart purement cosmétique entre le nom suivi et le nom retourné par Ticketmaster (espace, article) ne fait plus apparaître à tort un artiste comme « Invalide » dans le référentiel Artistes.
- **Administration** : Un nom de scène déjà explicitement accepté (bouton « Ignorer ») n'est plus resignalé indéfiniment à chaque vérification nocturne — seul un nouveau changement de nom déclenche à nouveau l'alerte.

### 2.8.0 — 20 août 2026

- **Premiers pas** : Une présentation de bienvenue s'affiche automatiquement à votre première connexion (suivi, filtres, notifications, installation) — rejouable à tout moment depuis Aide → « Revoir la présentation de bienvenue ».
- **Application installée (PWA)** : Sur Chrome/Edge desktop, une bannière propose désormais l'installation de l'application après quelques visites.
- **Premiers pas** : Une checklist des premiers pas reste visible sur Aide tant que vous n'avez pas configuré vos départements, suivi un artiste ou une salle, et activé une notification.
- **Premiers pas** : Un rappel s'affiche après votre tout premier ajout d'artiste ou de salle pour vous inviter à activer les notifications.

### 2.7.11 — 19 août 2026

Corrections internes, sans changement visible.

### 2.7.10 — 18 août 2026

Corrections internes, sans changement visible.

### 2.7.9 — 12 août 2026

- **Navigation** : Un clic sur un lien de navigation depuis une page défilée remonte désormais en haut de la page cible, au lieu de conserver la position de défilement précédente.

### 2.7.8 — 5 août 2026

- **Compte** : Nouvel écran dans Paramètres → Compte : consultez vos appareils connectés (session actuelle repérée) et révoquez-en un à distance.
- **Concerts** : Un badge « À vérifier » signale désormais un concert que la source n'a pas reconfirmé depuis plusieurs vérifications — l'information est peut-être obsolète, mais le concert reste affiché normalement.
- **Administration** : Un admin peut désormais déconnecter à distance toutes les sessions actives d'un utilisateur.
- **Compte** : Vos abonnements aux notifications push sont désormais listés et révocables individuellement au même endroit.

### 2.7.7 — 31 juillet 2026

- **Application installée (PWA)** : Un message d'erreur pouvait rester caché derrière la barre de navigation en bas d'écran sur mobile — corrigé.
- **Administration** : Un artiste mal rattaché à un lien de billetterie erroné peut désormais être corrigé directement, sans passer par une fusion.
- **Application installée (PWA)** : Après un redémarrage de l'application hors connexion, un clic sur le menu pouvait vous déconnecter à tort alors que votre session restait valide — corrigé.

### 2.7.6 — 23 juillet 2026

- **Concerts** : Un artiste suivi ("Furies") pouvait réafficher les concerts d'un homonyme même après correction manuelle — corrigé durablement, plus seulement en surface.
- **Administration** : Certains humoristes ne pouvaient jamais recevoir de lien Wikidata dans le référentiel Artistes — corrigé.
- **Administration** : Fusionner deux salles ou artistes ayant chacun un identifiant du même type de billetterie ne laissait plus qu'un seul identifiant, plutôt que de les faire coexister indéfiniment.

### 2.7.5 — 22 juillet 2026

- **Salles** : Plusieurs salles enregistrées deux fois sous des noms légèrement différents (avec ou sans le nom de la ville) faisaient apparaître leurs concerts en double — fusionnées.
- **Concerts** : Certains artistes suivis pouvaient afficher les concerts d'un spectacle hommage ou d'un homonyme plutôt que les leurs — corrigé.
- **Concerts** : Des spectacles d'humour pouvaient s'afficher sous le nom d'un musicien sans rapport — corrigé.

### 2.7.4 — 20 juillet 2026

- **Navigation** : Un clic sur un lien juste après une mise à jour de l'application, sans avoir rechargé la page, pouvait bloquer la navigation sur la page en cours — corrigé.
- **Salles** : Plusieurs grandes salles bien connues (Palais Garnier, Accor Arena, Le Bataclan…) ne pouvaient jamais afficher leur lien Wikidata dans le référentiel — corrigé.

### 2.7.3 — 19 juillet 2026

Corrections internes, sans changement visible.

### 2.7.2 — 18 juillet 2026

- **Navigation** : L'indicateur de nouveauté sur « Nouveautés » est désormais un point doré discret plutôt qu'un point rouge, moins associé à une erreur qu'à une actualité.
- **Salles** : Deux salles portant le même nom mais situées dans des villes différentes pouvaient être fusionnées à tort, mélangeant leurs concerts — corrigé.
- **Application installée (PWA)** : Le filet de secours affiché en cas de problème de chargement pouvait ne jamais apparaître pour un visiteur non encore connecté — corrigé.

### 2.7.1 — 17 juillet 2026

- **Concerts** : Certains concerts d'une salle suivie restaient bloqués sur un statut ou un prix ancien sans jamais se mettre à jour — corrigé.
- **Concerts** : Certains concerts (ex. AC/DC au Metronum, Dorothée au Palais des Congrès de Paris) n'étaient jamais rattachés à leur salle malgré un nom bien identifiable — corrigé.

### 2.7.0 — 17 juillet 2026

- **Administration** : Dans le référentiel Artistes, un statut « À vérifier » ne s'affiche plus jamais à tort : seul un statut « Invalide » confirmé par une vérification active apparaît désormais, l'ancien indicateur intermédiaire générait trop de faux positifs sur des artistes pourtant bien actifs.
- **Navigation** : Sur mobile, un appui sur un lien du menu « plus » pouvait parfois refermer le menu au lieu de naviguer — corrigé.
- **Concerts** : Certains concerts d'une salle suivie via plusieurs sources (billetteries) n'apparaissaient plus en double lorsque l'orthographe du nom variait légèrement d'une source à l'autre.
- **Salles** : Ajouter une salle dont l'identifiant Wikidata était déjà associé à une autre salle provoquait une erreur au lieu de l'ajouter normalement — corrigé.
- **Notifications** : Les notifications email de nouveaux concerts pouvaient échouer silencieusement à chaque cycle — corrigé.
- **Application installée (PWA)** : La page affichée lors d'un tout premier lancement hors ligne respecte désormais le thème sombre au lieu d'afficher un flash blanc.
- … et 2 autres changements, dans la page « Nouveautés » de l’application.

### 2.6.6 — 5 juillet 2026

Corrections internes, sans changement visible.

### 2.6.5 — 5 juillet 2026

- **Administration** : Régénérer les clés VAPID affiche désormais immédiatement le nombre d'abonnements push invalidés par le changement.
- **Administration** : L'onglet Bannière affiche désormais l'état actuellement publié (message et type) plutôt que de laisser l'admin deviner.
- **Administration** : Le libellé « Jamais connecté » a été remplacé par « Aucune session active », plus fidèle pour un utilisateur dont la session a simplement expiré.

### 2.6.4 — 5 juillet 2026

- **Compte** : Un identifiant contenant un point ou un tiret est maintenant accepté à l'enregistrement, comme annoncé par le formulaire.
- **Accueil / Mes spectacles** : Le badge « Nouveau » est désormais cohérent entre l'accueil et Mes spectacles.
- **Aide** : Le message de confirmation après l'envoi d'un signalement s'affiche désormais avant la fermeture du formulaire.
- **Notifications push** : Cliquer sur une notification fonctionne à nouveau correctement dans tous les cas de configuration.
- **Bannière système** : Une bannière refermée automatiquement réapparaît de nouveau à la page suivante, comme annoncé — elle restait auparavant masquée jusqu'au rechargement complet.
- **Qualité des données** : Fusionner deux fiches d'un même artiste dans l'administration ne laisse plus de concert en double.
- … et 13 autres changements, dans la page « Nouveautés » de l’application.

### 2.6.3 — 4 juillet 2026

- **Accueil** : Le badge « Nouveau » de vos concerts n'est plus effacé à tort par une simple visite de l'accueil quand il concernait une salle suivie — il reste visible jusqu'à consultation réelle dans Mes spectacles.
- **Qualité des données** : Deux séances distinctes du même spectacle le même jour (matinée et soirée) ne sont plus fusionnées à tort en une seule.
- **Notifications** : Un concert n'est plus marqué à tort comme notifié quand seul l'un de vos deux canaux (email/push) a réellement réussi à vous prévenir.
- **Sécurité** : Changer son mot de passe déconnecte désormais aussi vos sessions actives sur les autres appareils.
- **Accueil** : Cliquer sur une notification puis changer de filtre sur l'accueil ne re-déclenche plus un défilement automatique intempestif vers le concert d'origine.
- **Qualité des données** : Les doublons résiduels entre Ticketmaster/Eventim et Digitick sont désormais nettoyés, pas seulement entre Ticketmaster et Eventim.

### 2.6.2 — 3 juillet 2026

- **Salles** : Les suggestions à la recherche d'une salle reconnaissent désormais aussi les salles classées différemment sur OpenStreetMap (ex. stades, salles polyvalentes) — une salle de concert n'était pas toujours proposée selon sa catégorisation, tandis que des lieux non pertinents (bornes de recharge…) pouvaient s'afficher à tort.
- **Artistes** : Rechercher un artiste avec un terme partiel affiche désormais correctement « Vous suivez déjà » quand un artiste correspondant est déjà dans vos suivis, plutôt que « Aucun résultat ».
- **Administration** : Les cartes Ticketmaster, Eventim et Deezer de l'onglet Sources affichent désormais le nombre de salles/artistes suivis via chaque source, comme c'était déjà le cas pour Digitick et Wikidata.
- **Qualité des données** : Les salles dont le nom contient une apostrophe (ex. « L'Empreinte ») peuvent désormais être rapprochées correctement des données OpenStreetMap, qui utilisent parfois une apostrophe typographique différente de celle de nos sources.
- **Fiabilité** : Sur la PWA installée sur iPhone, les notifications ne sont plus masquées par la barre de navigation du bas.
- **Interface** : Les anciennes versions de cette page se replient désormais automatiquement — seule la dernière reste visible par défaut.
- … et 2 autres changements, dans la page « Nouveautés » de l’application.

### 2.6.1 — 2 juillet 2026

- **Ajout d'artistes et de salles** : Les suggestions à l'ajout d'un artiste affichent désormais une description (source Wikidata) pour vous aider à choisir le bon artiste parmi plusieurs homonymes.
- **Qualité des données** : Les artistes non-musiciens (humoristes notamment) peuvent désormais être enrichis avec leur fiche Wikidata.
- **Fiabilité** : Correction d'un écran noir pouvant apparaître au tout premier lancement de l'application installée (PWA) sans connexion — un message clair s'affiche désormais.
- **Administration** : Un job de maintenance jamais encore exécuté est désormais visible et peut être déclenché manuellement depuis l'onglet « Jobs ».
- **Ajout d'artistes et de salles** : Les suggestions à l'ajout d'une salle s'appuient désormais aussi sur OpenStreetMap, en complément de Ticketmaster — plus de salles proposées, badge « osm » sur les résultats correspondants.
- **Qualité des données** : Amélioration du rapprochement automatique des salles dont le nom a changé au fil du temps (renommages commerciaux).
- … et 2 autres changements, dans la page « Nouveautés » de l’application.

### 2.6.0 — 2 juillet 2026

- **Qualité des données** : Les noms des salles et des artistes sont désormais progressivement enrichis avec leur nom canonique (source Wikidata/OpenStreetMap), pour plus de cohérence dans l'affichage.
- **Administration** : Nouveaux onglets « Salles » et « Artistes » dans l'administration : vue d'ensemble du référentiel, correction manuelle du nom affiché, fusion de doublons.
- **Qualité des données** : Un job nocturne détecte automatiquement les identifiants de salles/artistes devenus invalides chez Ticketmaster et tente de les retrouver.
- **Administration** : Wikidata apparaît désormais dans l'onglet « Sources » de l'administration, avec le nombre de salles et d'artistes enrichis.
- **Administration** : Filtre « Sans Wikidata » et bouton « Réinitialiser » dans les onglets « Salles »/« Artistes » pour repérer et corriger facilement les entrées non enrichies ou mal associées.

### 2.5.7 — 1er juillet 2026

- **Qualité des données** : Les concerts issus de Digitick sont désormais correctement rattachés à un artiste suivi, ce qui les fait apparaître dans vos correspondances et notifications.
- **Qualité des données** : Correction d'un bug pouvant empêcher certains concerts d'être enregistrés quand deux sources (Ticketmaster et Eventim) nommaient la même salle différemment lors d'un même cycle de fetch.

### 2.5.6 — 30 juin 2026

- **Sécurité** : Le compteur d'échecs du code d'authentification à deux facteurs est maintenant persisté en base de données. Après 5 tentatives incorrectes, le compte est verrouillé de façon permanente et un administrateur doit réinitialiser la 2FA pour le déverrouiller.

### 2.5.5 — 30 juin 2026

- **Performances** : La page Découverte se charge plus rapidement : les requêtes de filtres disponibles (genres, mois, classifications) et les données de synchronisation sont maintenant calculées en parallèle.

### 2.5.4 — 29 juin 2026

- **Notifications** : Les notifications push peuvent désormais être activées indépendamment des emails — il n'est plus nécessaire d'avoir une fréquence email active pour recevoir des notifications sur l'appareil.

### 2.5.3 — 29 juin 2026

- **Accessibilité** : La page de connexion indique désormais son titre aux lecteurs d'écran (h1 invisible à l'affichage, lisible pour les technologies d'assistance).
- **Accessibilité** : Les messages d'erreur et de succès sur la page de connexion sont automatiquement lus par les lecteurs d'écran dès leur apparition.
- **Accessibilité** : Les liens de navigation (sidebar, barre mobile, menu « Plus ») indiquent aux technologies d'assistance quel est le lien correspondant à la page active (<code>aria-current="page"</code>).
- **Accessibilité** : Le menu « Plus » sur mobile est maintenant déclaré comme un dialogue modal, empêchant les lecteurs d'écran de parcourir le contenu situé derrière.
- **Accessibilité** : Le lien « Aller au contenu principal » (navigation clavier) s'affiche avec un contour visible au focus — le ratio de contraste est passé de 1,09:1 à plus de 12:1.
- **Accessibilité** : L'indicateur de focus sur les champs de saisie est désormais un contour solide (2 px, couleur primaire) au lieu d'un halo semi-transparent peu visible.
- … et 2 autres changements, dans la page « Nouveautés » de l’application.

### 2.5.2 — 29 juin 2026

Corrections internes, sans changement visible.

### 2.5.1 — 29 juin 2026

Corrections internes, sans changement visible.

### 2.5.0 — 29 juin 2026

- **Aide** : La page Aide indique désormais que la suppression de compte se fait directement depuis Paramètres → Compte, sans passer par l'administrateur.
- **Paramètres** : Le champ de modification d'identifiant accepte maintenant les points (.) et tirets (-), en cohérence avec la validation serveur.

### 2.4.1 — 29 juin 2026

- **Compte** : Les identifiants de connexion peuvent désormais contenir des points (.) et des tirets (-) en plus des lettres, chiffres et underscores.
- **Concerts** : Des concerts d'un artiste homonyme ou dont le nom contient celui d'un artiste suivi (ex. « Anuv Jain » lors d'un fetch de « Jain ») pouvaient s'afficher à tort — corrigé.
- **Administration** : La liste des utilisateurs affiche maintenant le nombre d'artistes et de salles suivis par chaque compte.
- **Compatibilité** : Sur certains navigateurs (Chrome, Safari), la mise à jour de l'application PWA pouvait laisser la page bloquée sur l'écran « Mise à jour en cours… » — corrigé.
- **Administration** : Un lien Signal (groupe ou contact) peut être configuré depuis Admin > Configuration. S'il est renseigné, il apparaît sur la page Aide.

### 2.4.0 — 28 juin 2026

- **Concerts** : Digitick est désormais intégré comme source de concerts : les salles configurées avec un identifiant Digitick récupèrent automatiquement leur programme depuis web.digitick.com — couverture des salles non disponibles via Ticketmaster ou Eventim (ex. L'Empreinte, Savigny-le-Temple).
- **Salles** : Les salles Digitick configurées apparaissent désormais dans les résultats de recherche avec un badge « Digitick », même avant l'import de leurs premiers concerts. Elles sont également identifiées dans « Mes salles ».
- **Administration** : L'onglet Sources permet désormais de créer, modifier et supprimer des salles Digitick directement (nom, slug, ville, département) — sans passer par un import manuel. Le bouton « Tester » vérifie que le slug retourne bien des concerts avant la création.
- **Compatibilité** : Lors d'une recherche de salle, une même salle pouvait apparaître en double si elle était liée à plusieurs sources (Digitick et Eventim) — corrigé.
- **Administration** : Les concerts des salles configurées (Ticketmaster, Eventim, Digitick) sont désormais rechargés périodiquement en arrière-plan — sans attendre une action manuelle ou l'ajout d'une salle par un utilisateur.
- **Compatibilité** : Sur iPhone, une mise à jour de l'application affichait un écran entièrement blanc pendant la transition. Un écran de chargement (icône + "Mise à jour en cours…") s'affiche désormais pendant cette courte transition.
- … et 6 autres changements, dans la page « Nouveautés » de l’application.

### 2.3.0 — 25 juin 2026

- **Interface** : Un indicateur de chargement (animation) s'affiche désormais pendant la récupération des données sur toutes les pages — plus d'écran vide ou de message "aucun résultat" trompeur pendant le chargement.
- **Concerts** : Les artistes dont le nom contient des caractères nordiques ou slaves non convertibles (Ø, Ł, Đ, Ŋ) ne recevaient aucun concert — ces lettres sont désormais correctement transcrites lors de la recherche (ex. MØØNSPELL → Moonspell).
- **Administration** : Un nouvel onglet « Sources » dans l'administration affiche l'état de chaque source de données : quota API Ticketmaster avec jauge de consommation, dernier fetch Eventim, statut Deezer et nombre de salles configurées pour Digitick.
- **Salles** : Sept salles existaient en double (une version Ticketmaster, une version Eventim avec un nom légèrement différent) — les concerts dupliqués dans la découverte disparaissent, et les préférences sont conservées.
- **Compatibilité** : Sur Safari (macOS et iOS), naviguer vers le site depuis un lien (email, autre application) ne provoquait plus de redirection vers la page de connexion — la session est désormais correctement conservée.
- **Concerts** : Les concerts découverts via la recherche régionale Eventim n'apparaissaient plus — une incompatibilité entre les catégories Ticketmaster et Eventim empêchait tout résultat. La recherche régionale Eventim est à nouveau fonctionnelle.
- … et 16 autres changements, dans la page « Nouveautés » de l’application.

### 2.2.5 — 18 juin 2026

- **Interface** : Les fenêtres de confirmation (suppression, réinitialisation…) s'affichent désormais centrées à l'écran.
- **Compte et sécurité** : Il n'est plus possible de supprimer son compte lorsqu'on est le seul administrateur de l'instance — un message d'erreur l'indique clairement.
- **Concerts** : Un concert dont le nom de l'artiste varie légèrement entre deux récupérations (ex. ajout d'un numéro ou d'un article) n'apparaît plus en double.
- **Salles** : La recherche de salle fonctionne désormais avec les apostrophes, accents et tirets — taper « l'empreinte » ou « zénith » retrouve les salles correspondantes.
- **Administration** : Une confirmation est désormais demandée avant de réinitialiser le mot de passe ou la double authentification d'un utilisateur.
- **Concerts** : La ville de certaines salles de la petite couronne (ex. La Seine Musicale) n'est plus affichée à tort comme « Paris ».
- … et 5 autres changements, dans la page « Nouveautés » de l’application.

### 2.2.4 — 12 juin 2026

- **Interface** : Un badge « Prévente » signale les concerts dont la billetterie n'est pas encore ouverte, sur l'accueil et dans Mes spectacles.
- **Compte et sécurité** : Un administrateur peut réinitialiser la double authentification (2FA) d'un utilisateur qui a perdu l'accès à son application d'authentification.
- **Interface** : Les concerts dont la vente n'a pas encore commencé ne sont plus affichés « Complet » à tort.
- **Compte et sécurité** : La connexion avec 2FA pouvait renvoyer à tort vers l'écran de connexion : c'est corrigé.
- **Compte et sécurité** : Le message affiché après trop de tentatives de connexion est désormais plus clair.

### 2.2.3 — 11 juin 2026

- **Interface** : Le bandeau d'information système ne réapparaît plus après avoir disparu automatiquement.
- **Interface** : Les animations de transition entre les pages sont désormais identiques depuis le menu mobile.

### 2.2.2 — 11 juin 2026

- **Application installée (PWA)** : Un appui long sur l'icône de l'application propose des raccourcis directs vers Mes spectacles, Découverte et les nouveaux concerts.
- **Notifications push** : Un bouton « Envoyer une notification de test » dans les paramètres permet de vérifier que les notifications push fonctionnent sur votre appareil.
- **Accessibilité** : Un lien « Aller au contenu » apparaît au clavier pour passer directement la navigation.
- **Administration** : L'invitation d'un nouvel utilisateur fonctionne même sans service email configuré : le lien d'invitation est alors affiché à l'administrateur pour transmission manuelle.
- **Accessibilité** : L'interface respecte désormais la taille de police choisie dans votre navigateur.

### 2.2.1 — 11 juin 2026

- **Notifications push** : Clic sur une notification push : l'application défile directement jusqu'à la carte de l'artiste concerné et efface le badge de l'application sur l'écran d'accueil.
- **Interface** : Les alertes visuelles (toasts) s'affichent correctement dans tous les cas, y compris lors des actions d'administration.
- **Connexion** : En cas de trop nombreuses tentatives de connexion, un message explicite indique qu'il faut patienter avant de réessayer.
- **Administration** : Les liens d'invitation sont désormais valables 7 jours (au lieu de 24 heures).
- **Interface** : Une alerte s'affiche quand vous perdez votre connexion à Internet ; elle disparaît automatiquement quand la connexion est rétablie.

### 2.2.0 — 6 juin 2026

- **Navigation** : L'application est désormais entièrement côté client (Vue 3) — la navigation entre pages est instantanée, sans rechargement.
- **Paramètres & Administration** : Les onglets chargent leur contenu à la demande — le premier onglet s'affiche immédiatement, les autres au premier clic.
- **Interface** : Les versions précédentes dans cette page s'ouvrent et se referment avec une animation progressive.
- **Correctifs** : La création de compte par invitation se fait en une seule étape — le lien d'invitation ouvre directement un formulaire pour choisir son identifiant et son mot de passe, sans connexion intermédiaire requise.
- **Navigation** : Les transitions entre pages sont animées : le contenu glisse ou fondu en douceur lors de chaque changement de page.
- **Paramètres & Administration** : L'état de chaque onglet est conservé quand on navigue vers une autre page puis qu'on revient.
- … et 1 autre changement, dans la page « Nouveautés » de l’application.

### 2.1.3 — 3 juin 2026

- **Notifications** : Les préférences email et push sont maintenant indépendantes — une grille permet de choisir séparément pour les artistes et les salles : recevoir l'alerte par email, par push, les deux, ou aucun.
- **Correctifs** : La session reste active après un changement de réseau (WiFi ↔ mobile) ou un passage en arrière-plan sur PWA — plus de déconnexions inopinées.
- **Correctifs** : Le clic sur une notification push fait défiler correctement jusqu'à la carte de l'artiste, même quand son nom contient des espaces.
- **Correctifs** : Les notifications push pour un concert de salle renvoient désormais vers la liste des spectacles plutôt qu'une ancre inexistante sur l'accueil.
- **Correctifs** : Le bouton "Voir mes spectacles" dans l'email digest renvoie vers l'accueil.

### 2.1.2 — 2 juin 2026

- **Notifications push** : Le clic sur une notification ouvre directement l'accueil et fait défiler jusqu'à la carte de l'artiste concerné — sans rechargement si l'application est déjà ouverte.
- **Correctifs** : La déconnexion depuis le menu de navigation fonctionne correctement après une navigation rapide entre pages.
- **Notifications push** : Les notifications push sont désormais reçues sur iPhone et iPad (correction d'un problème de chiffrement des clés d'abonnement Apple).
- **Correctifs** : Le menu tiroir se ferme automatiquement après un clic sur un lien interne.
- **Correctifs** : L'onglet actif se met à jour correctement dans la barre latérale et le menu tiroir après chaque changement de page.

### 2.1.1 — 1er juin 2026

- **Performance** : La navigation entre les pages est plus rapide : seule la zone de contenu est rechargée côté serveur, sans renvoyer la barre latérale et la navigation mobile à chaque clic.
- **Interface** : Les titres des sections dans les pages Administration et Paramètres flottent désormais sur la bordure supérieure de chaque bloc, à la manière d'une légende de formulaire.
- **Performance** : Les pages HTML, CSS et JSON sont désormais compressés (Gzip) avant envoi, réduisant la taille des réponses de 60 à 70 %.
- **Interface** : La boîte de confirmation avant la suppression d'un compte utilisateur ou la régénération des clés VAPID s'affiche correctement et attend votre confirmation avant d'agir.
- **Performance** : La police et HTMX sont mis en cache par le service worker dès la première visite, évitant de les recharger à chaque session sur mobile et en mode PWA.

### 2.1.0 — 30 mai 2026

- **Interface** : Les actions (ajout, suppression d'artiste ou de salle, sauvegarde des paramètres, activation des notifications push) affichent désormais un message de confirmation en bas de l'écran, qui disparaît automatiquement. Les erreurs restent visibles jusqu'à fermeture manuelle.
- **Mes spectacles & Découverte** : Refonte du tableau de concerts : nom de l'artiste en gras, date en couleur, lieu et ville fusionnés en une seule colonne.
- **PWA** : Rechargement automatique de l'application lors du retour de connexion (après une coupure réseau).
- **Administration** : Les bounces email (adresses invalides ou inexistantes) sont désormais détectés via les webhooks Resend. L'administrateur reçoit une notification email avec l'adresse concernée. Nécessite la configuration de la clé <code>RESEND_WEBHOOK_SECRET</code> depuis l'administration.
- **Correctifs** : Le bouton « Acheter des billets » était invisible en vue desktop — corrigé.
- **Interface** : Les administrateurs peuvent désormais publier un message système visible par tous les utilisateurs connectés. Le message apparaît en haut de chaque page et se ferme automatiquement (10 s pour les informations, 20 s pour les avertissements) ou manuellement pour les alertes.
- … et 9 autres changements, dans la page « Nouveautés » de l’application.

### 2.0.5 — 29 mai 2026

- **Mes spectacles** : Suppression du filtre budget — non fonctionnel, sans données de prix disponibles.
- **Découverte** : Suppression du filtre budget. Ajout des badges de statut (Annulé, Reporté, Complet). Bouton Actualiser intégré.
- **Artistes & Salles** : Confirmation requise avant la suppression d'un artiste ou d'une salle — plus de suppression accidentelle en un clic.
- **Paramètres** : Le toggle « Concerts disponibles uniquement » passe au vert quand il est activé.
- **Aide** : Limite à 3 signalements par heure par adresse IP.
- **Mes spectacles** : L'état vide distingue maintenant « aucun artiste ni salle suivi » de « aucun concert avec ces filtres ».
- … et 3 autres changements, dans la page « Nouveautés » de l’application.

### 2.0.4 — 28 mai 2026

- **Paramètres** : Confirmation par email lors du changement d'adresse email — la nouvelle adresse est validée avant d'être appliquée.
- **Correctifs** : Notifications push : les notifications push PWA sont désormais réellement envoyées (un problème de configuration interne empêchait tout envoi depuis la mise en ligne).
- **Paramètres** : Messages de confirmation différenciés selon l'action (TOTP activé/désactivé, identifiant modifié, email confirmé).
- **Correctifs** : Badge "Nouveau" : le badge apparaît correctement sur l'accueil et dans Mes spectacles pendant 7 jours après la découverte d'un concert — il n'était pas affiché même pour les concerts récents.
- **Paramètres** : Compteur de longueur en temps réel sur le champ mot de passe.
- **Correctifs** : Navigation PWA : le menu "+" et la liste déroulante des onglets fonctionnent de nouveau après une navigation.
- … et 5 autres changements, dans la page « Nouveautés » de l’application.

### 2.0.3 — 27 mai 2026

- **Correctif** : Les notifications digest ne sont plus silencieusement bloquées depuis la v2.0.2.
- **Administration — Tableau de bord** : La prochaine date d'exécution planifiée est affichée pour chaque job.
- **Administration — Logs** : Les sources disponibles dans le filtre sont corrigées (web, push) et la limite est portée à 200 entrées.
- **Administration — Configuration** : La régénération des clés VAPID affiche une confirmation avant d'invalider tous les abonnements push existants.
- **Administration — Tableau de bord** : Le quota Ticketmaster affiche un avertissement visuel quand il descend sous 20 % (orange) ou 10 % (rouge).
- **Administration — Logs** : Boutons « Rafraîchir » et « Réinitialiser » ajoutés pour mettre à jour les logs sans recharger la page.
- … et 1 autre changement, dans la page « Nouveautés » de l’application.

### 2.0.2 — 26 mai 2026

- **Accueil** : Tous vos concerts à venir sont désormais affichés — la limite de 50 concerts sur la page d'accueil est supprimée.
- **Navigation** : L'onglet actif de la barre de navigation mobile se met à jour correctement lors des changements de page.
- **Notifications** : Les préférences de notification sont désormais respectées : les concerts des salles suivies sont inclus, la désactivation par artiste est honorée, et les fréquences « temps réel » et « quotidien » fonctionnent indépendamment.
- **Sources de concerts** : Plus de concerts récupérés depuis Ticketmaster : les concerts publiés uniquement en anglais sont désormais inclus, et jusqu'à 200 résultats supplémentaires sont chargés à chaque cycle.
- **Accueil** : Les dates de concerts dont l'année est différente de l'année courante affichent maintenant l'année (ex. « jeu. 8 avr. 2027 »).
- **Navigation** : L'onglet Accueil ne reste plus actif en double lors de la navigation vers une autre page.
- … et 2 autres changements, dans la page « Nouveautés » de l’application.

### 2.0.1 — 24 mai 2026

- **Spectacles** : Les concerts Ticketmaster avec une prévente affichent désormais un badge « Prévente le JJ/MM » dans la liste de vos spectacles.
- **Compte** : La session reste active pendant 30 jours d'inactivité — vous n'êtes plus déconnecté après 30 minutes.
- **Spectacles** : Navigation instantanée entre les pages grâce à Turbo Drive : la barre de navigation reste fixe, sans rechargement complet.

### 2.0.0 — 24 mai 2026

- **Infrastructure** : Migration complète vers Java / Spring Boot — l'application ne dépend plus de Node.js.
- **Administration** : La section « Actualisations » affiche désormais un badge animé « En cours » pour chaque job en cours d'exécution, et se recharge automatiquement à la fin des fetches.
- **Corrections** : Accueil : les concerts d'artistes en résidence (plusieurs dates dans la même salle) s'affichent désormais correctement — toutes les dates sont conservées au lieu d'une seule.
- **Infrastructure** : Spring Security remplace Better-Auth pour la gestion des sessions et de l'authentification.
- **Administration** : Le bouton « Relancer les fetches » donne un retour visuel immédiat et recharge la page sans intervention manuelle.
- **Corrections** : Accueil : certains concerts (artistes en tournée, concerts liés à une salle suivie) n'apparaissaient pas — corrigé.
- … et 24 autres changements, dans la page « Nouveautés » de l’application.

### 1.4.0 — 23 mai 2026

- **Accueil** : Nouveau bouton « Masquer » sur chaque groupe d'artiste pour masquer toute la tournée en un clic.
- **Mes spectacles** : Pagination par 100 concerts avec navigation entre les pages.
- **Paramètres** : La page est désormais organisée en quatre onglets : Préférences, Notifications, Compte, Données. L'onglet actif est mémorisé dans l'URL.
- **Artistes** : Un indicateur de chargement apparaît à côté de l'artiste après son ajout, pendant la recherche des concerts.
- **Aide** : La page d'aide est réorganisée avec des sections claires et des instructions pour installer l'application (iOS, Android, Desktop).
- **Accueil** : Nouveau filtre « Masqués » pour retrouver et réafficher les concerts masqués.
- … et 2 autres changements, dans la page « Nouveautés » de l’application.

### 1.3.1 — 14 mai 2026

- **Recherche d'artiste** : La recherche d'artiste trouve désormais les résultats quelle que soit l'orthographe des accents (« Adèle » trouve « Adele », « Etienne Daho » trouve « Étienne Daho »).
- **Recherche d'artiste** : Les suggestions s'appuient maintenant sur Deezer, plus fiable depuis ce serveur.

### 1.3.0 — 9 mai 2026

- **Découverte** : Nouvelle page Découverte — explorez tous les concerts en base par département, sans vous limiter à vos artistes suivis.
- **Notifications** : Les concerts dont les billets ne sont plus disponibles n'apparaissent plus comme « Nouveaux » et ne déclenchent plus de notification.
- **Double authentification** : La double authentification TOTP est disponible dans Paramètres → Double authentification. Fonctionne avec Google Authenticator, Aegis, 1Password et toute application compatible TOTP. Elle est optionnelle pour tous les utilisateurs.
- **Notifications** : Le clic sur une notification ouvre directement les spectacles de l'artiste concerné.

### 1.2.3 — 5 mai 2026

Corrections internes, sans changement visible.

### 1.2.2 — 2 mai 2026

Corrections internes, sans changement visible.

### 1.2.1 — 1er mai 2026

Corrections internes, sans changement visible.

### 1.2 — 26 avril 2026

- **Notifications push** : Recevez des notifications directement sur votre appareil. Activez-les dans Paramètres → Notifications push.
- **Application installable** : Strapontin peut désormais être installé comme application sur votre appareil (Android, iOS, desktop) via le menu de votre navigateur.
- **Masquer un concert** : Un bouton « Masquer » est disponible sur chaque concert de l'Accueil. Le concert disparaît de la page d'accueil mais reste visible dans Mes spectacles. Pour le réafficher, utilisez le chip « Masqués ».
- **Mot de passe oublié** : Réinitialisez votre mot de passe depuis la page de connexion sans passer par l'admin.

### 1.0 — 18 avril 2026

- Version initiale.
