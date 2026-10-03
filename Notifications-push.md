# Notifications push

Comment fonctionnent les notifications push (Web Push, VAPID) : abonnement, envoi, nettoyage des abonnements morts. Pour les emails, voir [[Notifications-email]].

## Principe

Le navigateur de l'utilisateur s'abonne auprès du service de push de son navigateur et transmet l'adresse obtenue au serveur, qui la conserve (`push_abonnements`). Le worker envoie ensuite les notifications à cette adresse, signées par les clés VAPID de l'application. HTTPS est requis.

Seuls les services de push des navigateurs sont acceptés, en HTTPS sur le port standard : `fcm.googleapis.com`, `android.googleapis.com`, `push.services.mozilla.com`, `push.apple.com`, `notify.windows.com` et leurs sous-domaines. Une autre adresse est refusée à l'abonnement et supprimée si elle se trouve déjà en base : le serveur ne peut ainsi jamais être amené à appeler une adresse interne.

## Ce qui est envoyé

- **Nouveaux concerts** : avec le récapitulatif de l'utilisateur, à la même fréquence que ses emails (à chaque nouvelle date ou quotidien), séparément pour artistes et salles. Fréquence « jamais » : aucun push. Prévente, report et annulation y sont signalés.
- **Nouvelle version** de l'application, pour les utilisateurs qui l'ont demandé.
- **Communication d'incident**, si l'administrateur coche ce canal.
- **Notification de test**, depuis les paramètres.

Côté appareil, les notifications de concerts se remplacent au lieu de s'empiler ; un clic ouvre l'application sur la page concernée. Le badge de l'icône indique le nombre de nouveautés.

## Abonnement (Paramètres → Notifications)

- Proposé seulement si le navigateur gère le push et que les clés VAPID sont configurées.
- Dix abonnements au plus par utilisateur ; chacun est révocable depuis Paramètres → Compte.
- Un cookie `push_opt_in` mémorise le consentement : sans lui, l'application ne se réabonne jamais d'elle-même.

## Abonnements morts

| Réponse du service de push | Effet                                                                      |
| -------------------------- | -------------------------------------------------------------------------- |
| 2xx                        | Envoi réussi ; compteur d'échecs remis à zéro                              |
| 404 ou 410                 | Abonnement supprimé                                                        |
| 403, trois fois de suite   | Abonnement supprimé (clés ou abonnement invalides chez le service de push) |
| Autre erreur               | Échec journalisé, abonnement conservé                                      |

## Clés VAPID

Générées depuis Administration → Configuration (courbe `secp256r1`), stockées chiffrées dans `app_config`. Les régénérer invalide tous les abonnements : ils sont supprimés et les utilisateurs doivent se réabonner. Le worker enregistre le fournisseur cryptographique BouncyCastle au démarrage, indispensable à la signature des envois.
