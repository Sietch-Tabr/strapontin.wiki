# Glossaire

Les termes du projet et leur sens précis, pour lire le reste du wiki.

**Artiste suivi, salle suivie**
Artiste ou salle qu'un utilisateur a ajouté à ses favoris. Ses concerts lui sont proposés et notifiés.

**Concert, événement, observation**
Un _événement_ est un concert réel, unique en base, quel que soit le nombre de billetteries qui le publient. Chaque publication d'une billetterie est une _observation_ de cet événement. La vue `concerts` présente chaque événement avec la meilleure observation disponible (Ticketmaster d'abord, puis Eventim).

**Classification, genre**
La classification est la catégorie large d'un concert (musique, théâtre, comédie musicale…), le genre sa sous-catégorie (rock, jazz…). Les deux servent de filtres.

**Découverte**
Page qui montre tous les concerts des départements choisis par l'utilisateur, même ceux d'artistes qu'il ne suit pas.

**Département préféré**
Département choisi dans les préférences. Il limite les concerts des artistes suivis à ces départements et définit le périmètre de la page Découverte. Les concerts d'une salle suivie sont toujours proposés.

**Dédoublonnage**
Rapprochement de deux publications du même concert, par la même billetterie ou par deux billetteries différentes, pour n'en garder qu'un événement. Voir [[Sources-de-données]].

**Disponible**
Un concert est disponible s'il est en vente, en prévente, reporté, ou si son statut est inconnu. Une préférence permet de masquer les autres (complets, annulés).

**Installateur**
Module `mise-a-jour`, exécuté en root, qui installe depuis l'administration la version demandée : vérifie, télécharge, contrôle la provenance, sauvegarde la base, installe, et revient en arrière si l'installation échoue.

**Job**
Tâche automatique exécutée par le worker : récupération des concerts, calcul des correspondances, envoi des notifications, contrôles nocturnes, purges. Voir [[Architecture]].

**Lieu source**
Un lieu tel que le publie une billetterie (son identifiant, son nom, sa position). Plusieurs lieux sources peuvent désigner la même salle du référentiel.

**Match (correspondance)**
Concert proposé à un utilisateur : soit son artiste est suivi (et, si des départements sont choisis, il a lieu dans l'un d'eux), soit sa salle est suivie.

**Normalisation**
Forme comparable d'un nom (minuscules, sans accents ni ponctuation superflue), base de tous les rapprochements. Ex. « Björk » devient `bjork`.

**Pré-version**
Version publiée avec un suffixe (par exemple `3.2.0-dev.1`), qui précède sa version finale. Elle n'est proposée à l'installation que sur le dev.

**Provenance**
Preuve, vérifiée avec Sigstore, qu'un fichier de release a été construit par le workflow du dépôt sur le tag de sa version.

**Référentiel**
L'ensemble des salles et artistes connus de l'application, avec leur nom affiché et leurs identifiants chez chaque source et chez Wikidata.

**Release**
Version publiée sur GitHub : un tag `vX.Y.Z`, les JARs, l'archive d'exploitation et `SHA256SUMS`, construits et attestés par la CI.

**Signalement**
Anomalie de données détectée automatiquement et présentée à l'administrateur dans l'onglet « À traiter ».

**Tournée**
Sur l'accueil, les dates d'un artiste suivi qui a au moins deux concerts à venir sont regroupées sous un badge « Tournée ».

**Web, worker**
Les deux applications du projet. Le web sert l'interface et l'API ; le worker exécute les jobs. Elles partagent la même base PostgreSQL. Voir [[Architecture]].
