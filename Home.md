# Strapontin

Application web personnelle pour suivre les concerts, spectacles et événements culturels en France. Agrège Ticketmaster, Bandsintown et Eventim dans une interface unifiée, filtrée selon les artistes et salles que tu suis.

- **Production** : https://strapontin.kwaite.fr
- **Accès** : invite-only (pas d'inscription publique)

---

## Fonctionnel

| Page                          | Contenu                                                              |
| ----------------------------- | -------------------------------------------------------------------- |
| [[Glossaire]]                 | Termes du projet : match, tournée, normalisation, salle libre…       |
| [[Spécifications]]            | Cas d'utilisation, règles métier, contraintes non-fonctionnelles     |
| [[Manuel-utilisateur]]        | Guide d'utilisation : artistes, salles, concerts, préférences, admin |
| [[Préférences-export-import]] | Format JSON, modes fusionner/écraser, seed-artistes.ts               |
| [[Roadmap]]                   | Fonctionnalités implémentées, phases 2 et 3, points ouverts          |

## Technique

| Page                          | Contenu                                                               |
| ----------------------------- | --------------------------------------------------------------------- |
| [[Architecture]]              | Monorepo, flux de données, jobs BullMQ, clés Redis, interface sources |
| [[Routes]]                    | Toutes les routes applicatives, affichage tournées, densité           |
| [[Sources-de-données]]        | Ticketmaster, Bandsintown, Eventim, dédoublonnage inter-sources       |
| [[Schéma-de-base-de-données]] | Tables Better Auth et applicatives, migrations Drizzle                |
| [[Authentification]]          | Modèle invite-only, rôles, flux premier compte et création admin      |
| [[Sécurité]]                  | Données stockées, sessions, CSRF, secrets, logs, modèle de menace     |
| [[Design-et-navigation]]      | Design system, thème clair/sombre, sidebar desktop, bottom nav mobile |

## Opérations

| Page                    | Contenu                                                          |
| ----------------------- | ---------------------------------------------------------------- |
| [[Déploiement]]         | Infrastructure LXC, pipeline Woodpecker, update.sh, config CI/CD |
| [[Exploitation]]        | Backups, health check, logs pino, quota TM, services systemd     |
| [[Développement-local]] | Prérequis, variables d'environnement, commandes dev, migrations  |

## Décisions et historique

| Page            | Contenu                                                                     |
| --------------- | --------------------------------------------------------------------------- |
| [[ADR]]         | Décisions d'architecture : SvelteKit, BullMQ, PostgreSQL, monorepo…         |
| [[Limitations]] | Comportements connus par conception : quota TM, dédoublonnage, worker, auth |
