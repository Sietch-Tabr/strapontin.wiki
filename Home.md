# Strapontin

Strapontin est une application web personnelle pour suivre les concerts, spectacles et événements culturels en France.

Elle agrège les données de plusieurs sources (Ticketmaster, Bandsintown, Eventim) et les présente dans une interface unifiée, filtrée selon les artistes et salles que tu suis.

## Accès

- **Production** : https://strapontin.kwaite.fr
- **Invite-only** : l'accès se fait via invitation (pas d'inscription publique)

## Pages du wiki

- [[Architecture]] — monorepo, flux de données, jobs BullMQ, clés Redis
- [[Développement-local]] — prérequis, variables d'environnement, commandes dev
- [[Sources-de-données]] — Ticketmaster, Bandsintown, Eventim, dédoublonnage
- [[Schéma-de-base-de-données]] — tables, rôles, migrations Drizzle
- [[Authentification]] — modèle invite-only, rôles, flux de création de compte
- [[Déploiement]] — infrastructure LXC, pipeline Woodpecker, update.sh
- [[Exploitation]] — backups, health check, logs, quota API
- [[Roadmap]] — fonctionnalités implémentées, phases 2 et 3, points ouverts
- [[Routes]] — toutes les routes applicatives, affichage tournées, densité
- [[Préférences-export-import]] — format JSON, modes fusionner/écraser, seed-artistes.ts
- [[Design-et-navigation]] — design system, thème clair/sombre, navigation desktop/mobile
