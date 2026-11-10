# Décisions d'architecture

Les choix structurants du projet et leur raison. Chaque décision : le problème, le choix fait, ce qu'il implique.

## En vigueur

### Java et Spring Boot pour le serveur

**Problème.** La première version (SvelteKit, Node.js) dépendait de Redis, BullMQ et Better-Auth : trois briques critiques pour une application personnelle, dont deux aux API instables.
**Choix.** Serveur réécrit en Java avec Spring Boot : Spring Security pour l'authentification, Quartz pour les jobs, Flyway pour le schéma, JDBC sans ORM.
**Conséquences.** Plus de Redis. Deux services Java (web et worker) sur la même base PostgreSQL, dans un monorepo Maven (`core`, `sources`, `web`, `worker`).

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
