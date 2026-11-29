# Décisions d'architecture

Les choix structurants du projet et leur raison. Chaque décision : le problème, le choix fait, ce qu'il implique.

## En vigueur

### Java et Spring Boot pour le serveur

**Problème.** La première version (SvelteKit, Node.js) dépendait de Redis, BullMQ et Better-Auth : trois briques critiques pour une application personnelle, dont deux aux API instables.
**Choix.** Serveur réécrit en Java avec Spring Boot : Spring Security pour l'authentification, Quartz pour les jobs, Flyway pour le schéma, JDBC sans ORM.
**Conséquences.** Plus de Redis. Deux services Java (web et worker) sur la même base PostgreSQL, dans un monorepo Maven (`core`, `sources`, `web`, `worker` ; en 3.2.0 s'y ajoutent `exploitation-commun`, `mise-a-jour` et `exploitation-controle`, voir plus bas).

### Application Vue côté client

**Problème.** Le rendu serveur (Thymeleaf, puis Turbo Drive) multipliait les contournements : scripts non réexécutés, onglets, dialogues iOS, notifications push.
**Choix.** Une application Vue 3 (Vite) qui ne parle au serveur que par l'API REST, servie par le module web.
**Conséquences.** Le serveur n'a plus de gabarits HTML. Les tests de bout en bout (Playwright) couvrent l'interface réelle.

### PostgreSQL

**Problème.** Le web et le worker écrivent en même temps, et le dédoublonnage repose sur des jointures et des index composites.
**Choix.** PostgreSQL plutôt que SQLite.
**Conséquences.** Sauvegardes par `pg_dump`. Un seul jeu de migrations Flyway, celui du module web, appliqué aussi par les tests du worker.

### Jobs en arrière-plan, jamais d'appel externe depuis le navigateur

**Problème.** Les billetteries limitent leurs quotas et répondent lentement.
**Choix.** Le worker interroge les sources selon un calendrier Quartz ; l'interface ne lit que la base. Quartz garde ses jobs en mémoire et attend la fin d'un job en cours avant de s'arrêter.
**Conséquences.** Un concert apparaît après un cycle de récupération, ou immédiatement après l'ajout d'un artiste ou d'une salle.

### Accès sur invitation

**Problème.** Application personnelle, sans besoin d'inscription publique.
**Choix.** Comptes créés par un administrateur (invitation par email), double authentification facultative, sessions persistées en base.
**Conséquences.** Pas de page d'inscription. Les sessions survivent aux redémarrages.

### Un événement, plusieurs observations

**Problème.** Une table unique de concerts obligeait à supprimer un doublon pour n'en garder qu'une ligne, perdant l'information de l'autre billetterie.
**Choix.** Un _événement_ par concert réel ; une _observation_ par publication d'une billetterie. La vue `concerts` présente chaque événement avec sa meilleure observation.
**Conséquences.** Fusionner deux événements conserve toutes leurs observations. Les lecteurs existants lisent la vue sans changement.

### Reconnaître une salle par sa position

**Problème.** Le nom seul confond des salles homonymes de villes différentes et manque des salles nommées très différemment selon la billetterie.
**Choix.** La position publiée par la billetterie (coordonnées, code postal) prime : une salle au même endroit est retenue, une salle trouvée par son nom mais éloignée est écartée. Le nom reste le repli quand la position manque.
**Conséquences.** Chaque lieu source conserve sa position ; un contrôle nocturne signale les salles dont les lieux sont dispersés ou qui coïncident.

### Signaler plutôt que corriger seul

**Problème.** Une correction automatique erronée (fusion de salles distinctes) est difficile à détecter et à défaire.
**Choix.** Les fusions automatiques exigent des preuves fortes (même lieu physique). Le reste est signalé à l'administrateur, qui décide ; ses décisions sont mémorisées pour ne plus être reposées.
**Conséquences.** L'onglet « À traiter » centralise les décisions en attente.

### Service worker construit par `@unplugin-pwa/vite`

**Problème.** `vite-plugin-pwa` et `workbox-build` tiraient des dépendances sans correctif ou dépréciées (`deepmerge`, `glob`) : exceptions d'analyse des vulnérabilités et avertissements à chaque build. L'outil passe en maintenance au profit d'un successeur.
**Choix.** `@unplugin-pwa/vite` (stratégie `buildSW`) avec `@vite-pwa/workbox-swkit` pour l'exécution : même précache (36 fichiers), même script classique, mêmes noms de cache, donc aucune migration pour les appareils déjà installés.
**Conséquences.** Plus aucun avertissement de build ni d'installation. Le paquet est en version `0.x` : son journal de changements se relit à chaque montée de version.

### Licence AGPL-3.0

**Problème.** Strapontin est un service web : la licence MIT autorise à héberger une version modifiée sans publier ses modifications, et une licence copyleft classique (GPL) ne couvrirait pas ce cas, son obligation de publier ne s'appliquant qu'à la distribution.
**Choix.** Le dépôt passe de MIT à la GNU Affero General Public License v3.0 (`LICENSE`, champs `license` des manifestes, README, page Aide, changelog) : une version modifiée proposée en ligne doit mettre son code source à disposition de ses utilisateurs. Les dépendances ont été contrôlées (117 artefacts Maven d'exécution, 109 paquets npm de production) : aucune incompatibilité. L'auteur étant unique, il peut relicencier sans accord de tiers. Une licence non commerciale a été écartée, car non libre.
**Conséquences.** Le code déjà publié sous MIT le reste pour ceux qui l'ont récupéré. La page Aide garde son lien vers le code source, que l'AGPL rend obligatoire pour une version modifiée.

### Mise à jour depuis l'administration par un module root séparé

**Problème.** Installer une version remplace des JARs et redémarre les services : des actions de root. Depuis la 3.1.5, l'application web n'a aucun droit sur son propre code ; si elle pouvait installer, une application compromise pourrait remplacer ce que root exécute.
**Choix.** Le web ne fait que déposer une demande (un petit fichier JSON, une version, dans un dossier qu'il peut écrire). Un module distinct, `mise-a-jour`, sans Spring, lancé en root par systemd à l'apparition de ce fichier (`strapontin-mise-a-jour.path` puis le service, une exécution par demande, mémoire bornée à 256 Mo), lit la demande, la retire, puis fait tout le reste : vérifications, téléchargement, provenance, sauvegarde, installation par `update.sh`, retour arrière. Une demande ne porte jamais un chemin ni une adresse.
**Conséquences.** Une application compromise ne peut qu'ouvrir une demande vers une release publiée, attestée et plus récente. Le module est livré par la release comme le reste, donc se met à jour de la même façon ; il rend compte à l'application par un endpoint interne. Le coût : un module de plus à construire, attester et déployer, et un protocole de demande et d'état par fichiers.

### Release GitHub attestée, seule source de livraison

**Problème.** Une mise à jour lancée depuis une interface web exécute du code en root : il faut la garantie que les fichiers viennent bien de la CI du dépôt, et non d'un fichier remplacé sur un hôte de téléchargement.
**Choix.** La seule source est la release GitHub construite par le workflow `ci.yml` sur un tag `vX.Y.Z` : `SHA256SUMS`, `web.jar`, `worker.jar`, `mise-a-jour.jar`, `exploitation-controle.jar` et `exploitation.tar.gz`. Les cinq derniers sont attestés (provenance Sigstore) ; le module compare les sommes puis vérifie chaque attestation en épinglant le certificat : workflow, tag de la version, émetteur GitHub Actions, dépôt, référence git, déclencheur. Les versions sont strictement croissantes ; les pré-versions ne sont proposées que sur le dev. Le déploiement manuel (`/deploiement-prod`) livre les mêmes fichiers attestés.
**Conséquences.** Un fichier signé sur `main` ne passe pas pour une release. Limite assumée : l'attestation prouve l'origine d'un fichier, pas la relecture de son code ; qui peut publier un tag sur le dépôt peut publier une release valide, d'où le clic de l'administrateur, les versions croissantes et le retour arrière automatique.

### Commandes d'exploitation en Java, sans repli shell

**Problème.** Sauvegarde, restauration, rotation des secrets et contrôle d'intégrité étaient des scripts shell sans test de comportement (seulement la présence de certains textes), alors qu'ils touchent la base et les secrets. L'essai réel y a trouvé des défauts : services laissés arrêtés sur un fichier illisible, restauration réussie malgré des erreurs SQL, dossiers temporaires prévisibles.
**Choix.** Les six commandes (`aide-check`, `declencher-job`, `backup-local`, `backup`, `rotation-secrets`, `restore`) vivent dans le module `exploitation-controle`, sans Spring, au-dessus de la bibliothèque `exploitation-commun`. Les scripts de `scripts/` n'en sont que des enveloppes qui lancent le JAR. Les commandes du système sont injectées : chaque commande est testée sans PostgreSQL ni systemd, puis essayée en réel sur le dev. Aucun repli shell : si le JAR manque, l'opération échoue avec un message clair.
**Conséquences.** Les opérations sensibles ont des tests de comportement (retours arrière, refus avant tout dommage, erreur SQL fatale). Le JAR est livré avec la release et mis en place par `update.sh` ; un LXC neuf a besoin d'un premier déploiement avant de pouvoir restaurer. La CI lance le vrai JAR avec de faux `su` et `systemctl` pour tester la restauration.

### Wikidata lu sur le service de requêtes de nouvelle génération

**Problème.** L'ancien service (`query.wikidata.org`, Blazegraph) accorde 60 s de calcul par minute à chaque client, répondait 429 ou dépassait le délai de lecture, et sera arrêté le 30 juin 2027 : la réconciliation nocturne durait de 20 à 35 minutes pour un résultat minime.
**Choix.** `query-next.wikidata.org` (QLever), qui ne gère ni `wikibase:mwapi` ni `SERVICE wikibase:label`. Les candidats d'un nom viennent de la recherche d'entités de l'API Action, les propriétés d'une requête sur ces seuls candidats, les libellés d'un `OPTIONAL` par langue.
**Conséquences.** Réconciliation du dev en environ 4 minutes, sans délai dépassé. Le même `wikidata_id` est retrouvé sur 15 artistes sur 16 et 13 salles sur 16 mesurés ; les écarts sont des refus voulus ou des absences côté API. Le service n'a aucun engagement de disponibilité (SLO) : une panne se reconnaît dans `logs_admin` (« en échec partiel ») sans bloquer le cycle.

### SpotBugs bloquant avec un filtre de départ

**Problème.** Aucun outil ne contrôlait les déréférencements de valeurs nulles, les copies de collections exposées ni les captures d'exceptions trop larges, racine commune de plusieurs défauts du jalon.
**Choix.** SpotBugs 4.10.5.0 bloquant en CI, avec un fichier de filtre qui écarte, motif écrit à l'appui, l'injection de dépendances, les gabarits d'e-mail, les contrôleurs authentifiés et les types de réponse du module web. Règles PMD en complément : paramètres déréférencés refusés nuls, captures génériques justifiées méthode par méthode.
**Conséquences.** Le filtre est la décision sur les alertes (322 mesurées, 0 restante). Une règle sur tous les paramètres (1 158 sites) a été essayée puis abandonnée : le code utilise `null` comme valeur absente et une soixantaine de tests ont échoué.

## Remplacées

| Décision                     | Remplacée par                             |
| ---------------------------- | ----------------------------------------- |
| SvelteKit (serveur et rendu) | Java et Spring Boot, puis application Vue |
| BullMQ et Redis              | Quartz                                    |
| Monorepo pnpm                | Monorepo Maven                            |
| Better-Auth                  | Spring Security                           |
| Thymeleaf, Turbo Drive, HTMX | Application Vue                           |
| Table unique `concerts`      | Événements et observations                |
| Deux jeux de migrations      | Jeu unique du module web                  |
| Scripts shell d'exploitation | Commandes Java du module `exploitation-controle` |
