# Spécifications fonctionnelles

## Vue d'ensemble

Strapontin est une application web personnelle d'agrégation et de suivi d'événements culturels en France. Elle permet à un utilisateur de suivre des artistes et des salles, de recevoir automatiquement les concerts correspondants sans démarche active, et de découvrir l'offre locale par département.

L'application est **invite-only** — conçue pour un usage personnel ou restreint, sans inscription publique.

---

## Cas d'utilisation

### UC-01 — Suivre un artiste

L'utilisateur recherche un artiste par nom. L'application suggère des correspondances depuis Deezer et la base locale. L'utilisateur sélectionne l'artiste → un fetch est déclenché immédiatement → les concerts de cet artiste apparaissent dans `/spectacles`.

### UC-02 — Suivre une salle

L'utilisateur recherche une salle par nom (DB + Ticketmaster Venues) ou la saisit librement. Si la salle a un `tmVenueId`, un fetch est déclenché immédiatement. Les concerts dans cette salle apparaissent dans `/spectacles`.

### UC-03 — Consulter ses concerts

L'utilisateur accède à `/spectacles`. Il voit tous les concerts qui matchent ses artistes ou salles suivis. Il peut filtrer par classification, genre, artiste, mois, budget, et trier par date ou nouveautés.

### UC-04 — Découvrir des concerts

L'utilisateur accède à `/decouverte`. Il voit tous les concerts en base pour son ou ses départements. Il peut filtrer et trier. Si un département demandé n'a pas été fetchée récemment, une bannière l'invite à lancer un fetch ou à ajouter le département à ses préférences.

### UC-05 — Configurer ses préférences

L'utilisateur accède à `/parametres`. Il configure ses départements de prédilection et la préférence "Masquer par défaut les concerts indisponibles". Il peut aussi changer son nom, email, identifiant et mot de passe, et basculer le thème clair/sombre.

### UC-06 — Exporter et importer ses données

L'utilisateur exporte ses artistes, salles et configuration au format JSON depuis `/parametres`. Il peut réimporter ce fichier sur une autre instance ou après une réinitialisation, en mode fusionner ou écraser.

### UC-07 — Gérer les comptes (admin)

L'administrateur accède à `/admin`. Il peut créer un nouveau compte utilisateur (mot de passe temporaire généré, email d'invitation envoyé si Resend configuré), lister les comptes existants, les modifier, les supprimer. Il voit également l'état du quota Ticketmaster, les stats des jobs, les logs système et peut configurer les clés API.

---

## Règles métier

### Calcul des matches

Un concert C est un **match** pour un utilisateur U si :

1. L'artiste de C est dans `user_artistes` de U, **OU** la salle de C est dans `user_salles` de U
2. **ET** si `user_config.departements` est non vide : le département du concert correspond à l'un des départements configurés

Le calcul est effectué par le job `RecalculerMatchesJob` après chaque fetch. La table `user_matches` est l'index résultant — elle ne doit pas être modifiée manuellement.

### Détection de tournée

Sur `/`, si un artiste suivi a **≥ 2 concerts à venir**, ses dates sont regroupées sous un badge "Tournée · N dates". Cette logique est purement dans `AccueilController` — aucune table dédiée.

### Mise à jour automatique

Les concerts sont rafraîchis toutes les **2 heures** par les crons Quartz. Un fetch est également déclenché **immédiatement** à l'ajout d'un artiste ou d'une salle avec `tmVenueId`.

### Purge des concerts passés

Les concerts dont la date est passée depuis **plus de 7 jours** sont supprimés quotidiennement (`PurgerConcertsJob`, minuit). Les concerts récemment passés restent donc visibles pendant 7 jours.

### Dédoublonnage

Quand plusieurs sources retournent le même concert, une seule entrée est conservée en base via la contrainte unique `(artiste_norm, date, salle_norm)`. Voir [[Sources-de-données#Dédoublonnage inter-sources]] pour les règles précises.

### Bannière département (`/decouverte`)

Si l'utilisateur consulte `/decouverte` pour un département qui n'est pas dans ses préférences, ou dont aucun concert n'a été mis à jour récemment (indicateur : `MAX(concerts.updated_at)` par département), une bannière s'affiche avec :

- Le tooltip de dernière synchro sur chaque chip département
- Un bouton **Actualiser** (déclenche `FetchRegionJob` immédiatement)
- Un bouton **Ajouter aux prefs** (ajoute le département à `user_config.departements`)

---

## Contraintes non-fonctionnelles

| Contrainte                     | Valeur                                  |
| ------------------------------ | --------------------------------------- |
| Fréquence de rafraîchissement  | Toutes les 2h (cron Quartz)             |
| Rétention des concerts passés  | 7 jours après la date                   |
| Taille des lots TM (batching)  | 20 attractionIds par requête            |
| Ressources LXC                 | 2 vCPU, 2 Go RAM, 20 Go                 |
| Accès                          | Invite-only, pas d'inscription publique |
| Cap artistes par user          | 500                                     |
| Cap salles par user            | 200                                     |
| Cap abonnements push par user  | 10                                      |
