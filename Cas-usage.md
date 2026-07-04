# Cas d'usage

Référence exhaustive des cas d'usage utilisateur et admin de l'application, à des fins de documentation et de couverture de tests. Construite par dérivation systématique des contrôleurs REST (`java/web`) et des pages Vue (`front/src/pages`), puis complétée par une revue croisée du wiki et des comportements front sans endpoint dédié (session 4 juillet 2026).

**79 cas d'usage** au total, répartis en 8 catégories. Cases à cocher pour le suivi documentation/tests — un même cas d'usage peut nécessiter les deux.

## A. Configuration initiale

- [ ] 1. Configuration initiale de l'application au premier lancement (vérification « déjà configurée » + création du premier administrateur)

```mermaid
flowchart TD
    A["GET /api/setup"] -->|deja_configure=false| B[Formulaire premier admin]
    A -->|deja_configure=true| C[Redirection /login]
    B --> D["POST /api/setup"]
    D -->|201| E[Premier admin créé + config initiale]
    D -->|409 déjà configuré| C
    E --> C
```

## B. Authentification & compte

- [ ] 2. Connexion (identifiant + mot de passe)
- [ ] 3. Connexion avec challenge 2FA TOTP
- [ ] 4. Blocage de compte après échecs 2FA répétés + déblocage par un admin
- [ ] 5. Mot de passe oublié → email de réinitialisation
- [ ] 6. Réinitialisation du mot de passe via lien (variante : sans Resend configuré, lien affiché en clair dans l'admin pour transmission manuelle)
- [ ] 7. Première connexion via invitation (token invite → création mot de passe)
- [ ] 8. Déconnexion
- [ ] 9. Activation du 2FA TOTP (enrollment, QR code, confirmation)
- [ ] 10. Désactivation du 2FA TOTP
- [ ] 11. Consultation de son profil
- [ ] 12. Modification du profil (nom affiché)
- [ ] 13. Changement d'identifiant
- [ ] 14. Changement de mot de passe (invalide les sessions sur les autres appareils)
- [ ] 15. Changement d'adresse email (demande + confirmation par lien, email en attente affiché tant que non confirmé)
- [ ] 16. Suppression de son propre compte (bloquée si seul admin restant)

```mermaid
flowchart TD
    A["POST /api/auth/login"] -->|identifiants valides, 2FA désactivé| B[Session créée → accueil]
    A -->|identifiants valides, 2FA activé| C[Challenge TOTP requis]
    A -->|identifiants invalides| D[401 + rate-limit IP]
    C -->|code correct| B
    C -->|code incorrect| E{Échecs consécutifs}
    E -->|moins de 5| C
    E -->|5| F[Compte bloqué]
    F --> G["Admin : reset-totp"]
    G --> C
```

## C. Suivi des artistes / salles & découverte

- [ ] 17. Recherche d'un artiste (autocomplete base + Wikidata + Deezer)
- [ ] 18. Ajout d'un artiste au suivi (saisie libre ou suggestion Wikidata ; rejeté si nom « tribute »/« hommage à »)
- [ ] 19. Suppression d'un artiste suivi
- [ ] 20. Recherche d'une salle (autocomplete base + Nominatim + TM)
- [ ] 21. Ajout d'une salle au suivi
- [ ] 22. Suppression d'une salle suivie
- [ ] 23. Signalement d'une salle manquante (formulaire dédié, 2 emails, rate-limité)
- [ ] 24. Page Découverte — parcourir les concerts par département
- [ ] 25. Déclenchement manuel d'un fetch depuis la Découverte

## D. Consultation des concerts

- [ ] 26. Page d'accueil — concerts groupés par artiste
- [ ] 27. Filtres accueil (Nouveau / Indisponibles / Masqués)
- [ ] 28. Masquer un concert individuel
- [ ] 29. Démasquer un concert individuel
- [ ] 30. Masquer tous les concerts d'un artiste
- [ ] 31. Démasquer tous les concerts d'un artiste
- [ ] 32. Page « Mes spectacles » — artistes + salles à plat
- [ ] 33. Filtres spectacles (mes artistes/mes salles/15 prochains jours/indisponibles/tri)
- [ ] 34. Clic « Billets » → billetterie externe
- [ ] 35. Navigation depuis une notification push (ancre artiste/salle/multi-concerts)
- [ ] 36. Badge « Nouveau » dans la navigation

## E. Paramètres personnels

- [ ] 37. Préférences de notification (fréquence + artistes/salles, email/push)
- [ ] 38. Départements suivis (filtre géographique)
- [ ] 39. Préférence « masquer par défaut les indisponibles »
- [ ] 40. Choix du thème clair/sombre
- [ ] 41. Abonnement aux notifications push (opt-in)
- [ ] 42. Désabonnement des notifications push
- [ ] 43. Test d'envoi d'une notification push
- [ ] 44. Export de ses préférences (artistes/salles suivis)
- [ ] 45. Import de préférences (upload fichier ; variante : vers une autre instance, salles absentes ignorées silencieusement)
- [ ] 46. Consultation de ses statistiques personnelles
- [ ] 47. Suppression de compte (accès depuis Paramètres, recoupe #16)

## F. Aide / support / changelog

- [ ] 48. Consultation du changelog
- [ ] 49. Marquage du changelog comme lu
- [ ] 50. Signalement d'un problème (bug/suggestion/question)

## G. PWA & comportements système côté utilisateur

- [ ] 51. Installation de la PWA (manifest)
- [ ] 52. Mise à jour automatique de l'application (détection nouveau service worker → rechargement)
- [ ] 53. Réception et clic sur une notification push
- [ ] 54. Consultation hors-ligne (page de secours intégrée au service worker, tentative de reconnexion automatique ; variante : tout premier lancement hors-ligne avant toute synchro du SW)
- [ ] 55. Toast persistant hors-ligne / reconnexion
- [ ] 56. Consultation et masquage de la bannière système (minuteries différenciées par type, dismiss permanent vs temporaire)
- [ ] 57. Raccourcis d'application PWA (appui long sur l'icône installée → 3 sections directes)
- [ ] 58. Redirection automatique / garde de navigation selon l'état de session (expirée ou non authentifiée)

```mermaid
flowchart TD
    A[Nouveau déploiement] --> B[sw.js modifié détecté par le navigateur]
    B --> C[Nouveau service worker installé en arrière-plan]
    C --> D[Événement controllerchange]
    D --> E["window.location.reload"]
    E --> F[Application rechargée en dernière version]
```

## H. Administration — menu « Administration »

- [ ] 59. Gestion des utilisateurs (création/invitation, modification rôle, suppression)
- [ ] 60. Réinitialisation du mot de passe d'un utilisateur
- [ ] 61. Révocation d'un accès admin (différée 7 jours) et annulation pendant le délai
- [ ] 62. Réinitialisation du 2FA d'un utilisateur bloqué
- [ ] 63. Consultation des logs admin
- [ ] 64. Tableau de bord des jobs (historique d'exécution)
- [ ] 65. Relance manuelle globale de tous les fetches (bouton unique)
- [ ] 66. Relance manuelle d'un job spécifique par type
- [ ] 67. Statuts par source (onglet Sources : TM/Eventim/Deezer/Digitick/Wikidata)
- [ ] 68. Gestion des salles Digitick (CRUD, test d'accessibilité, extraction slug depuis URL)
- [ ] 69. Déclenchement du fetch d'une salle spécifique
- [ ] 70. Référentiel des salles (liste, édition nom affiché, fusion de doublons, réinitialisation enrichissement)
- [ ] 71. Référentiel des artistes (idem, côté artistes)
- [ ] 72. Configuration applicative (clés API, VAPID, URLs, secrets)
- [ ] 73. Test de la configuration Ticketmaster
- [ ] 74. Test de la configuration email
- [ ] 75. Génération des clés VAPID
- [ ] 76. Gestion de la bannière système (publier/effacer, côté admin)
- [ ] 77. Consultation des infos système
- [ ] 78. Visibilité d'une invitation jamais activée (« activation en attente »)
- [ ] 79. Réception d'une alerte de bounce email (détection automatique via webhook Resend)

```mermaid
flowchart TD
    A[Admin clique « Révoquer »] --> B["POST .../revoquer-admin"]
    B --> C["revocation_admin_le = now + 7j"]
    C --> D[Badge « révocation dans Xj »]
    D -->|admin annule avant l'échéance| E["DELETE .../revoquer-admin"]
    E --> F["revocation_admin_le = NULL"]
    D -->|échéance atteinte| G[RevoquerAdminsJob — cron horaire]
    G --> H["role = user"]
```

## Méthode et limites connues

- Dérivation initiale : un cas d'usage par méthode de contrôleur REST jugée user-facing, croisée avec les pages Vue (`front/src/pages`).
- Contrôleurs exclus car non user-facing (vérifiés, aucun cas d'usage caché) : `ClientController` (erreurs JS), `BackupAlerteController` (interne, script serveur), `ResendWebhookController` (webhook externe), `ManifestController` (ressource statique), `SpaFallbackController` (fallback technique), `GlobalExceptionHandler` (transverse).
- Complétée par une revue des comportements front sans endpoint dédié (service worker, composables, guards de navigation) et une revue croisée des pages du wiki existant.
- `DELETE /api/salles/rate-limits/signalement` volontairement exclu : outil de test E2E dev-only, pas un cas d'usage réel.
- Cette liste peut se périmer à mesure que le code évolue — revérifier contre le code avant de s'y fier pour une nouvelle session de tests, plutôt que de la considérer figée.
