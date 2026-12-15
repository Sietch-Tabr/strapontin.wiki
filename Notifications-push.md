# Notifications push

Comment fonctionnent les notifications push (Web Push, VAPID) : abonnement, envoi, nettoyage des abonnements morts. Pour les emails, voir [[Notifications-email]].

## Principe

Le navigateur de l'utilisateur s'abonne auprès du service de push de son navigateur et transmet l'adresse obtenue au serveur, qui la conserve (`push_abonnements`). Le worker envoie ensuite les notifications à cette adresse, signées par les clés VAPID de l'application. HTTPS est requis.

Seuls les services de push des navigateurs sont acceptés, en HTTPS sur le port standard : `fcm.googleapis.com`, `android.googleapis.com`, `push.services.mozilla.com`, `push.apple.com`, `notify.windows.com` et leurs sous-domaines. Une autre adresse est refusée à l'abonnement et supprimée si elle se trouve déjà en base : le serveur ne peut ainsi jamais être amené à appeler une adresse interne.

## Ce qui est envoyé

- **Nouveaux concerts** : avec le récapitulatif de l'utilisateur, à la même fréquence que ses emails (à chaque nouvelle date ou quotidien), séparément pour artistes et salles. Fréquence « jamais » : aucun push, et les cases push sont forcées à décochées (réglage enregistré, import de préférences, formulaire) ; un compte ne peut plus cumuler « jamais » et un canal push coché. Prévente, report et annulation y sont signalés. Aucun push entre 22 h et 7 h (heure de Paris) : ceux de la nuit sont envoyés à 7 h (les emails et le push de test ne sont pas concernés). Le récapitulatif quotidien part à 12 h, l'hebdomadaire le dimanche à 12 h.

  Une notification de nouvelle version est envoyée chaque jour à 11 h tant qu'une version n'a pas été notifiée (fréquence « jamais » exclue). Chaque appareil est nommé d'après son navigateur, avec son dernier refus. Le titre reprend la composition de l'email : « Artiste — Salle » pour un concert, « Artiste et N autres concerts viennent d'être annoncés » pour plusieurs, « Annulation : Artiste — Salle » (ou « Annulation probable : … » si elle est incertaine) pour une annulation, « N annulations et M nouveaux concerts » quand les deux se mêlent ; les annulations passent avant les annonces (`CompositionMessage`).
- **Nouvelle version** de l'application, pour les utilisateurs qui l'ont demandé et qui ont au moins un appareil abonné ; sans appareil, l'annonce part par email (une seule fois par version, quel que soit le canal).
- **Communication d'incident**, si l'administrateur coche ce canal.
- **Notification de test**, depuis les paramètres. En cas d'échec, la raison est donnée en français courant (service non configuré, appareil plus enregistré, service du navigateur non pris en charge ou retiré, envoi en échec), sans l'attribuer à l'utilisateur quand elle ne vient pas de lui.

Côté appareil, les notifications de concerts se remplacent au lieu de s'empiler ; un clic ouvre l'application sur la page concernée. Le badge de l'icône indique le nombre de nouveautés.

## Abonnement (Paramètres → Notifications)

- Proposé seulement si le navigateur gère le push et que les clés VAPID sont configurées.
- Dix abonnements au plus par utilisateur ; chacun est révocable depuis Paramètres → Compte.
- Un cookie `push_opt_in` mémorise le consentement : sans lui, l'application ne se réabonne jamais d'elle-même.
- L'état affiché compare l'abonnement du navigateur à ceux du serveur : un appareil retiré côté serveur est présenté comme « plus enregistré », avec un bouton pour le réactiver.

## Abonnements morts

| Réponse du service de push           | Effet                                                    |
| ------------------------------------ | -------------------------------------------------------- |
| 2xx                                  | Envoi réussi ; compteur d'échecs remis à zéro            |
| 404 ou 410                           | Abonnement supprimé aussitôt (définitif selon Web Push)  |
| Tout autre échec, exceptions comprises | Abonnement supprimé après cinq échecs consécutifs répartis sur au moins cinq jours, sauf si tous les envois vers ce service échouent pour plusieurs comptes (panne signalée à l'administrateur, aucun appareil retiré) |

La même règle vaut pour tous les envois (récapitulatif, nouvelle version, notification de test, communication d'incident). La raison donnée par le service de push est lue dans sa réponse et journalisée, l'adresse de l'abonnement réduite à son hôte.

Quand le dernier appareil d'un compte disparaît (suppression automatique, retrait manuel, régénération des clés), ses choix « artistes » et « salles » en push sont décochés ; le choix « nouvelle version » reste, l'annonce passant alors par email. Chaque suppression automatique est tracée dans les journaux d'administration et datée sur le compte avec sa cause : si elle laisse l'utilisateur sans canal, il en est averti, cause et marche à suivre comprises (voir [[Notifications-email]]). Un compte qui a choisi le push sans qu'aucun appareil n'ait jamais été enregistré voit un bandeau, puis reçoit un email dès qu'un concert lui a échappé.

## Clés VAPID

Générées depuis Administration → Configuration (courbe `secp256r1`), stockées chiffrées dans `app_config`. Les régénérer invalide tous les abonnements : ils sont supprimés et les utilisateurs doivent se réabonner. Le fournisseur cryptographique BouncyCastle, indispensable à la signature des envois, est enregistré par le web comme par le worker ; jusqu'en 3.0.2 il manquait au web, et la notification de test comme le push des communications d'incident échouaient.
