# Spécifications fonctionnelles

## Vue d'ensemble

Strapontin est une application web personnelle d'agrégation et de suivi d'événements culturels en France. Elle permet à un utilisateur de suivre des artistes et des salles, de recevoir automatiquement les concerts correspondants sans démarche active, et de découvrir l'offre locale par département.

L'application est **invite-only** — conçue pour un usage personnel ou restreint, sans inscription publique.

---

## Cas d'utilisation

### UC-01 — Suivre un artiste

L'utilisateur recherche un artiste par nom. L'application suggère des correspondances depuis MusicBrainz et la base locale. L'utilisateur sélectionne l'artiste → un fetch est déclenché immédiatement → les concerts de cet artiste apparaissent dans `/spectacles`.

### UC-02 — Suivre une salle

L'utilisateur recherche une salle par nom (DB + Ticketmaster Venues) ou la saisit librement. Si la salle a un `tmVenueId`, un fetch est déclenché immédiatement. Les concerts dans cette salle apparaissent dans `/spectacles`.

### UC-03 — Consulter ses concerts

L'utilisateur accède à `/spectacles`. Il voit tous les concerts qui matchent ses artistes ou salles suivis. Il peut filtrer par classification, genre, artiste, mois, budget, et trier par date ou nouveautés.

### UC-04 — Découvrir des concerts

L'utilisateur accède à `/decouverte`. Il voit tous les concerts en base pour son ou ses départements. Il peut filtrer et trier. Si un département demandé n'a pas été fetchée récemment, une bannière l'invite à lancer un fetch ou à ajouter le département à ses préférences.

### UC-05 — Configurer ses préférences

L'utilisateur accède à `/parametres`. Il configure ses départements de prédilection, le rayon géographique, et la préférence "Masquer par défaut les concerts indisponibles". Il peut aussi changer son nom et mot de passe, et basculer le thème clair/sombre.

### UC-06 — Exporter et importer ses données

L'utilisateur exporte ses artistes, salles et configuration au format JSON depuis `/parametres`. Il peut réimporter ce fichier sur une autre instance ou après une réinitialisation, en mode fusionner ou écraser.

### UC-07 — Gérer les comptes (admin)

L'administrateur accède à `/admin`. Il peut créer un nouveau compte utilisateur (un mot de passe temporaire est généré), lister les comptes existants, et supprimer un compte. Il voit également l'état du quota Ticketmaster.

---

## Règles métier

### Calcul des matches

Un concert C est un **match** pour un utilisateur U si :

1. L'artiste de C est dans `user_artistes` de U, **OU** la salle de C est dans `user_salles` de U
2. **ET** si `user_config.departements` est non vide : le département du concert correspond à l'un des départements configurés (ou est dans le rayon)

Le calcul est effectué par le job `recalculer:matches` après chaque fetch. La table `user_matches` est l'index résultant — elle ne doit pas être modifiée manuellement.

### Détection de tournée

Sur `/`, si un artiste suivi a **≥ 2 concerts à venir**, ses dates sont regroupées sous un badge "Tournée · N dates". Cette logique est purement UI (`+page.server.ts`) — aucune table dédiée.

### Mise à jour automatique

Les concerts sont rafraîchis toutes les **2 heures** par les crons BullMQ. Un fetch est également déclenché **immédiatement** à l'ajout d'un artiste ou d'une salle avec `tmVenueId`.

### Purge des concerts passés

Les concerts dont la date est passée depuis **plus de 7 jours** sont supprimés quotidiennement (job `purger:concerts`, minuit). Les concerts récemment passés restent donc visibles pendant 7 jours.

### Dédoublonnage

Quand plusieurs sources retournent le même concert, une seule entrée est conservée en base. Voir [[Sources-de-données#Dédoublonnage inter-sources]] pour les règles précises.

### Bannière département (`/decouverte`)

Si l'utilisateur consulte `/decouverte` pour un département qui n'est pas dans ses préférences, ou dont le dernier fetch date de plus de 8 jours, une bannière s'affiche avec :

- Le timestamp du dernier fetch (depuis Redis)
- Un bouton **Actualiser** (déclenche `fetch:region` immédiatement)
- Un bouton **Ajouter aux prefs** (ajoute le département à `user_config.departements`)

---

## Contraintes non-fonctionnelles

| Contrainte                     | Valeur                                  |
| ------------------------------ | --------------------------------------- |
| Fréquence de rafraîchissement  | Toutes les 2h (cron)                    |
| Rétention des concerts passés  | 7 jours après la date                   |
| TTL cache Redis attractions TM | 7 jours                                 |
| TTL Redis last-fetch région    | 8 jours                                 |
| Taille des lots TM (batching)  | 20 attractionIds par requête            |
| Ressources LXC                 | 2 vCPU, 2 Go RAM, 20 Go                 |
| Accès                          | Invite-only, pas d'inscription publique |
