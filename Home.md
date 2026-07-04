# Strapontin

Application web personnelle pour suivre les concerts, spectacles et événements culturels en France. Agrège Ticketmaster et Eventim dans une interface unifiée, filtrée selon les artistes et salles que tu suis.

- **Production** : https://strapontin.kwaite.fr
- **Accès** : invite-only (pas d'inscription publique)

---

## Fonctionnel

| Page                          | Contenu                                                              |
| ----------------------------- | -------------------------------------------------------------------- |
| [[Glossaire]]                 | Termes du projet : match, tournée, normalisation, salle libre…       |
| [[Spécifications]]            | Cas d'utilisation, règles métier, contraintes non-fonctionnelles     |
| [[Manuel-utilisateur]]        | Guide d'utilisation : artistes, salles, concerts, préférences, admin |
| [[Cas-usage]]                 | Liste exhaustive des cas d'usage (79), suivi documentation/tests     |
| [[Préférences-export-import]] | Format JSON, modes fusionner/écraser                                 |
| [[Roadmap]]                   | Fonctionnalités implémentées, historique des versions, v2            |

## Technique

| Page                          | Contenu                                                            |
| ----------------------------- | ------------------------------------------------------------------ |
| [[Architecture]]              | Monorepo Maven, flux de données, jobs Quartz, interface sources    |
| [[Routes]]                    | Toutes les routes applicatives, API REST, densité d'affichage      |
| [[Sources-de-données]]        | Ticketmaster, Eventim, Deezer, dédoublonnage inter-sources         |
| [[Schéma-de-base-de-données]] | Tables applicatives et auth, migrations Flyway                     |
| [[Authentification]]          | Modèle invite-only, rôles, flux premier compte et création admin   |
| [[Sécurité]]                  | Données stockées, sessions, secrets, logs, modèle de menace        |
| [[Design-et-navigation]]      | Design system CSS vanilla, thème clair/sombre, sidebar, bottom nav |

## Opérations

| Page                    | Contenu                                                              |
| ----------------------- | -------------------------------------------------------------------- |
| [[Déploiement]]         | Infrastructure LXC, pipeline Woodpecker, build Maven, config CI/CD   |
| [[Exploitation]]        | Backups, health check, logs, quota TM, jobs Quartz, services systemd |
| [[Développement-local]] | Prérequis, variables d'environnement, commandes Maven, migrations    |

## Notifications

| Page                    | Contenu                                                         |
| ----------------------- | --------------------------------------------------------------- |
| [[Notifications-email]] | Resend, types d'emails, digest concerts, formulaire signalement |
| [[Notifications-push]]  | Web Push VAPID, abonnements, service worker                     |

## Décisions et historique

| Page            | Contenu                                                                     |
| --------------- | --------------------------------------------------------------------------- |
| [[ADR]]         | Décisions d'architecture : SvelteKit v1, Java v2, PostgreSQL, Quartz…       |
| [[Limitations]] | Comportements connus par conception : quota TM, dédoublonnage, worker, auth |
