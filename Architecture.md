# Architecture

Comment Strapontin est construit : modules, flux de données, jobs, et conventions du code. Le rapprochement des concerts et des salles est détaillé dans [[Sources-de-données]], le schéma dans [[Schéma-de-base-de-données]], les raisons des grands choix dans la page [[ADR]].

## Modules

Monorepo Maven (`java/`, Java 27, Spring Boot 4.2) et application Vue (`front/`).

| Module    | Rôle                                                                                                                                                        |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `core`    | Types et algorithmes partagés : concert brut, normalisation, rapprochement flou des salles et artistes, chiffrement de la configuration, catalogue des jobs ; plomberie commune au web et au worker (journal d'administration, lecture de la configuration chiffrée, compteur de quota Resend) |
| `sources` | Clients des sources : Ticketmaster, Eventim, Deezer, Wikidata, Nominatim (OpenStreetMap)                                                                    |
| `web`     | API REST et service de l'application Vue (port 8080) ; authentification ; administration                                                                    |
| `worker`  | Jobs Quartz : récupération, persistance, correspondances, notifications, contrôles (port local 8081)                                                        |
| `front`   | Application Vue 3 (Vite), compilée dans les ressources statiques du module web                                                                              |
| `exploitation-commun` | Bibliothèque des modules d'exploitation exécutés sur le LXC, sans Spring : versions (SemVer), chemins et ports, lecture du fichier d'environnement, verrou d'exploitation, écriture atomique de fichiers, le contrat entre l'application web et le module de mise à jour (demande, état, noms des fichiers d'une release), et les moyens d'exécuter une commande du système testables sans système (commande, flux de sortie ou d'entrée, appel HTTP interne avec reprise) (3.2.0) |
| `exploitation-controle` | Commandes d'exploitation exécutées en root sur le LXC (restauration, rotation des secrets, sauvegardes, contrôle d'intégrité, déclenchement de jobs) : les scripts de `scripts/` n'en sont que des enveloppes (3.2.0) |
| `mise-a-jour` | Module de mise à jour depuis l'administration, exécuté en root par systemd : lecture des releases GitHub, téléchargement contrôlé, vérification de provenance Sigstore (3.2.0) : l'application web ne fait que déposer une demande, qu'il lit puis exécute |

Les deux modules d'exploitation ne font pas partie de l'application : ils s'exécutent à côté, avec d'autres privilèges, ce qui justifie des modules séparés (un module ne se justifie pas par la taille du code : les JAR pèsent leurs bibliothèques communes, pas le code du projet). Web et worker sont deux processus Java distincts sur la même base PostgreSQL. Le web ne contacte le worker que par son API interne (déclencher un job), protégée par jeton.

## Flux de données

1. Le worker interroge les billetteries selon le calendrier, ou à la demande du web (ajout d'un artiste ou d'une salle).
2. Chaque concert brut est rattaché à un artiste et à une salle du référentiel, puis à un événement : existant si c'est le même concert, nouveau sinon. La publication de chaque billetterie est conservée comme observation de cet événement.
3. Les correspondances par utilisateur (`user_matches`) sont recalculées.
4. Les notifications partent à la fin de chaque récupération pour les utilisateurs en mode « à chaque nouvelle date », ou dans le récapitulatif de 12h (quotidien, et le dimanche pour l’hebdomadaire) ; les push retenus la nuit partent à 7h.
5. L'application ne lit que la base : jamais d'appel à une source depuis le navigateur.

## Jobs

| Job                                | Quand (Europe/Paris)                 | Rôle                                                                                                                    |
| ---------------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `purger:concerts` (et variantes)   | 0h                                   | Concerts passés, concerts à confirmer, hors de portée, hors périmètre                                                   |
| `purger:salles`, `purger:artistes` | 0h05, 0h06                           | Salles et artistes orphelins (une salle qui a encore une sous-salle n'est jamais candidate)                              |
| `purger:logs-admin`                | 0h15                                 | Journaux de plus de 30 jours, historique des jobs de plus de 14 jours                                                    |
| `gerer:comptes-inactifs`           | 0h20                                 | Relance et purge des comptes inactifs                                                                                   |
| `gerer:invites-expires`            | 0h25                                 | Relance et purge des invitations                                                                                        |
| `fetch:artistes:batch`             | 1h, puis toutes les 2 h de 5h à 23h  | Concerts des artistes suivis (Ticketmaster par lots de 20, Eventim)                                                     |
| `fetch:salles:all`                 | 30 min après                         | Concerts des salles suivies, et des salles des départements suivis dont une fiche n’a plus été revue depuis trois jours (Eventim) ou sept jours (Ticketmaster) |
| `recalculer:matches`               | Avec `fetch:artistes:batch`          | Recalcul complet des correspondances de tous les utilisateurs                                                           |
| `fetch:region`                     | 3h                                   | Concerts des départements suivis (page Découverte)                                                                      |
| `reconciliation:nocturne`          | 4h15                                 | Identifiants Ticketmaster, enrichissement, fusions sûres, contrôles                                                     |
| `notifier:digest`                  | 7h (push retenus), 12h, dimanche 12h | Récapitulatif quotidien, hebdomadaire, envois différés                                                                  |
| `notifier:version`                 | 11h                                  | Annonce d’une nouvelle version par push, par email pour qui n’a aucun appareil abonné                                                                                 |
| `fetch:sites-salles`               | 14h                                  | Sites de salles hors Ticketmaster et Eventim (en journée)                                                               |
| `revoquer:admins`                  | Toutes les heures                    | Rétrogradations arrivées à échéance                                                                                     |
| `suivi:cycles-jobs`                | Toutes les heures à la demie         | Signale un job qui ne s'est plus exécuté depuis trop longtemps                                                          |

Tous les horaires sont réunis dans `core.HorairesJobs` (worker et tâches web, fuseau explicite) et reproduits dans la documentation du worker, qu’un test compare au code. Les purges de minuit passent avant la récupération et la réconciliation. Le nom, le rôle et le thème de chaque job viennent de `core.CatalogueJobs`, affiché dans le tableau de bord. Un job hors catalogue est signalé.

**Fonctionnement commun**

- Jobs en mémoire (Quartz `RAMJobStore`), dix fils d'exécution virtuels, les jobs de récupération non concurrents d'eux-mêmes.
- Chaque exécution met à jour `fetch_jobs` et `fetch_jobs_historique`.
- Un lot en échec sur panne réseau est rejoué 15 minutes plus tard, deux fois au plus. Un sous-lot dont l'écriture échoue est repris fiche par fiche : seules les fiches fautives sont écartées, le bilan compte les fiches réellement écrites et le lot n'est pas rejoué à l'identique. Une chute du volume récupéré de plus de 30 % par rapport à la médiane des exécutions réussies des 14 derniers jours (cinq au moins) est signalée ; un cycle exceptionnel haut ne relève pas cette référence et une baisse reste signalée tant que le niveau d'avant fait plus de la moitié de la période ; les exécutions à volume nul sont exclues. Un échec répété plus de trois cycles de suite est qualifié de chronique.
- Ticketmaster est cadencé par une réservation en base partagée entre web et worker, sous le quota du jour.

**Nuit (`reconciliation:nocturne`)**

1. Vérification des identifiants Ticketmaster suspects et de la cohérence des noms d'artistes.
2. Enrichissement depuis Wikidata, OpenStreetMap et Deezer : les artistes d'abord, puis les salles (services publics plus lents, qui ne retardent pas les artistes). Positions des lieux Ticketmaster complétées.
3. Fusions automatiques sûres : fiches d’un même produit Eventim (republié à une autre date ou dans une autre salle comprise), fiches d’origine d’un report Ticketmaster marquées indisponibles, fiches périmées dans leur événement vivant, séances sans heure et concerts déplacés, puis salles au même endroit qui partagent un concert, puis événements en double (même affiche comprise).
4. Contrôles d'intégrité et des invariants de données, publiés comme signalements.

## Sources

Chaque billetterie implémente `SourceConcerts` (récupération par artiste, par salle, par département) et rend un bilan d'exécution commun. En ajouter une revient à écrire une classe et à la déclarer comme bean. Les identifiants de lieu et d'artiste sont préfixés par la source (`ticketmaster:…`, `eventim:…`).

Les clients HTTP ont des délais bornés, construisent des URI dont chaque paramètre est encodé, et sont cadencés selon chaque service : Nominatim une requête par seconde, Ticketmaster selon son quota.

Le module `sources` est rangé en sous-packages par domaine : `eventim`, `ticketmaster`, `sites` (sites de salles), `enrichissement` (Wikidata, Deezer, Nominatim, nom canonique) et `http` (client HTTP, cadencement, encodage des URI, cause d'échec). La racine garde les contrats communs (`SourceConcerts`, bilan, types de résultat). Dans un sous-package, seules la classe de source et les types que lisent `worker` et `web` sont publics ; un sous-package ne dépend jamais d'un autre sous-package de source.

Le module `worker` est rangé par domaine : `notification` (digest, annonce de version, push, email), `fetch` (récupération et retry des lots), `maintenance` (purge, révocation, statistiques, suivi des cycles), `planification` (déclencheurs Quartz, noms des jobs, journal des jobs), `interne` (déclenchement par le web, filtre de jeton), `jobs` (les classes Quartz), `persister`, `sante`, `enrichissement` et `quota`. La racine ne garde que le démarrage, la configuration, la lecture de la configuration chiffrée et l'écriture du journal d'administration.

## Module web

- Architecture en couches : contrôleur (HTTP), service (`@Transactional`), dépôt (SQL avec `NamedParameterJdbcTemplate`, visible du seul paquet). C'est la règle pour tout nouveau service non trivial.
- Corps de requête : records annotés (Bean Validation) et `@Valid`, jamais de `Map` brute.
- Erreurs : `ErreurMetier` pour une erreur fonctionnelle avec son statut ; `GlobalExceptionHandler` traduit le reste (404, 405, 401, 403, 409 pour un doublon, 500 pour une erreur d'accès aux données), sans détail technique pour l'utilisateur.
- JSON : Jackson 3, `JsonMapper` configuré par Spring Boot.
- Le front n'appelle l'API que par `utils/api.js` (en-tête applicatif, lecture tolérante des réponses) ; ESLint refuse tout `fetch` direct.

## Tests

| Niveau                         | Outils                                           | Portée                                                           |
| ------------------------------ | ------------------------------------------------ | ---------------------------------------------------------------- |
| Unitaires et intégration Java  | JUnit 6, Mockito, Testcontainers (PostgreSQL 19) | Services, dépôts, migrations réelles                             |
| Fonctions du front             | Vitest                                           | `front/src/utils/`, contrôle des gabarits (tableaux, dialogues)  |
| Bout en bout                   | Playwright, cinq navigateurs                     | Parcours réels sur le LXC dev                                    |
| Analyse statique               | Checkstyle, PMD, SpotBugs, Spotless, ESLint, stylelint | Bloquante en CI                                                  |
| Vulnérabilités des dépendances | osv-scanner (Maven, npm)                         | Bloquante en CI, `scripts/analyse-dependances.sh local` en local ; exceptions datées dans `osv-scanner.toml` |

## Stack

Java 27, Spring Boot 4.2, Spring Security 7, Spring Session JDBC, Quartz, Flyway 13, PostgreSQL 19, Jackson 3, Resend, Web Push (VAPID, `com.interaso:webpush`) ; Vue 3, Vite, Vue Router, @unplugin-pwa/vite ; Maven, GitHub Actions.
