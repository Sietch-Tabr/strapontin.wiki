# Glossaire

Termes utilisés dans le projet avec leur sens précis.

---

**Artiste normalisé**
Forme canonique du nom d'un artiste, obtenue par mise en minuscules + suppression des accents + normalisation des espaces. Utilisée comme clé de dédoublonnage. Ex. : `"Björk"` → `"bjork"`.

**Classification**
Catégorie de haut niveau d'un événement, issue de Ticketmaster : `music`, `theatre`, `opera`, `musical`. Utilisée pour filtrer les fetches région et les affichages.

**Découverte**
Page `/decouverte` — affiche tous les concerts en base, pas seulement ceux des artistes/salles suivis. Permet d'explorer l'offre locale par département sans avoir préalablement suivi un artiste.

**Dédoublonnage**
Processus de fusion des concerts issus de sources différentes (TM, Eventim) qui représentent le même événement. Deux passes : exacte puis fuzzy. Voir [[Sources-de-données]].

**Département préféré**
Département(s) configurés dans `user_config.departements`. Utilisés pour filtrer les concerts dans `/spectacles` (si correspondance département) et comme périmètre par défaut dans `/decouverte`.

**Fetch**
Job Quartz qui interroge une ou plusieurs sources externes et écrit les concerts en base via `PersisterConcerts`. Ne retourne rien directement au frontend — le frontend lit ensuite la DB.

**filtreDisponibles**
Préférence `user_config` — si activée, masque les concerts dont les billets sont épuisés (quand l'information est disponible dans la source). Correspond à la colonne calculée `concerts.disponible`.

**Genre**
Sous-catégorie musicale ou artistique issue de Ticketmaster (ex. : Rock, Pop, Jazz, Comédie musicale). Stocké dans `concerts.genre`, utilisé comme filtre dans `/spectacles` et `/decouverte`.

**Match**
Entrée dans `user_matches` — association entre un concert et un utilisateur. Un concert est un match pour un user si : l'artiste du concert est dans ses `user_artistes`, OU la salle du concert est dans ses `user_salles`, ET si `user_config.departements` est non vide : le département du concert correspond à l'un des départements configurés.

**Normalisation**
Transformation d'une chaîne (nom d'artiste, ville, salle) pour la rendre comparable indépendamment de la casse, des accents et des variations orthographiques. Base du dédoublonnage. Implémentée dans le module `java/core`.

**Salle libre**
Salle ajoutée manuellement sans `tmVenueId` (ID Ticketmaster). Elle est suivie mais aucun `FetchSalleJob` ne peut être déclenché pour elle — les concerts de cette salle n'arrivent en base que via `FetchRegionJob` ou `FetchArtisteJob`.

**Source**
Client API dans le module `java/sources` qui implémente l'interface `SourceConcerts` : Ticketmaster, Eventim. Chaque source retourne des concerts bruts qui sont ensuite normalisés et dédoublonnés.

**Tournée**
Regroupement UI sur la page d'accueil : si un artiste suivi a ≥ 2 concerts à venir, ses dates sont affichées sous un badge "Tournée · N dates". Logique dans `AccueilController` — pas de table dédiée en base.

**Worker**
Module Spring Boot séparé (`java/worker`, port 8081) qui exécute les jobs Quartz de fetch. Tourne en parallèle du serveur web (`java/web`, port 8080). Partage la même base PostgreSQL.
