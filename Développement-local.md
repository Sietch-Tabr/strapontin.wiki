# Développement local

## Environnement

Le développement se fait sur un LXC dédié (VMID 114, `192.168.20.78`, VLAN 20).
Stack : PostgreSQL 18, JDK 25 (Temurin/Eclipse), Maven 3.9.

Le LXC ne démarre pas automatiquement. Le démarrer et l'arrêter depuis le host Proxmox :

```bash
# Depuis le host Proxmox (192.168.1.99)
pct start 114
pct stop 114
```

## Accès

```bash
ssh root@192.168.20.78
```

Application : `http://192.168.20.78:8080` (web) / `http://192.168.20.78:8081` (worker)

## Démarrage automatique

Les services `strapontin-java-web` et `strapontin-java-worker` démarrent automatiquement au lancement du LXC.

```bash
# Logs en direct
journalctl -fu strapontin-java-web
journalctl -fu strapontin-java-worker

# Redémarrer après déploiement
systemctl restart strapontin-java-web strapontin-java-worker

# État des services
systemctl status strapontin-java-web strapontin-java-worker
```

## Variables d'environnement

Le fichier `java/web/.env` sur le LXC contient :

| Variable             | Description                                                         |
| -------------------- | ------------------------------------------------------------------- |
| `DATABASE_URL`       | `jdbc:postgresql://localhost/strapontin_v2`                         |
| `APP_CONFIG_SECRET`  | Secret dérivé de `BETTER_AUTH_SECRET` v1 (chiffrement `app_config`) |

Les clés applicatives (Ticketmaster, Resend, VAPID) se configurent depuis `/admin` → Configuration après le premier `/setup`.

## Build

```bash
# Sur le Mac (depuis la racine du repo)
# Build web complet
mvn -f java/pom.xml -pl web -am package -DskipTests
# → java/web/target/web-2.0.0-SNAPSHOT.jar

# Build worker complet
mvn -f java/pom.xml -pl worker -am package -DskipTests
# → java/worker/target/worker-2.0.0-SNAPSHOT.jar

# Build tous les modules
mvn -f java/pom.xml package -DskipTests
```

## Déploiement sur le LXC dev

Le script de déploiement rapide :

```bash
# Web
scp java/web/target/web-2.0.0-SNAPSHOT.jar root@192.168.20.78:/opt/strapontin-java/web.jar
ssh root@192.168.20.78 "systemctl restart strapontin-java-web"
curl -sf http://192.168.20.78:8080/actuator/health | grep UP

# Worker
scp java/worker/target/worker-2.0.0-SNAPSHOT.jar root@192.168.20.78:/opt/strapontin-java/worker.jar
ssh root@192.168.20.78 "systemctl restart strapontin-java-worker"
```

## Migrations DB

Les migrations Flyway sont dans `java/web/src/main/resources/db/migration/`. Elles sont appliquées **automatiquement au démarrage** de `strapontin-java-web`. Pour créer une nouvelle migration :

1. Créer `V{N}__description.sql` dans le dossier `db/migration/`
2. Ne jamais modifier les migrations existantes
3. Rebuilder et redémarrer le service — Flyway applique la migration au démarrage

## Tunnel SSH pour les tests d'intégration

```bash
# Ouvrir le tunnel (dans un terminal séparé)
ssh -L 15432:127.0.0.1:5432 root@192.168.20.78
```

## Tests

### Tests unitaires (JUnit 6 — aucune dépendance externe)

```bash
# Tous les modules sans Docker
mvn -f java/pom.xml -pl core,sources test

# Module spécifique
mvn -f java/pom.xml -pl core test
mvn -f java/pom.xml -pl sources test
```

### Tests d'intégration worker (Testcontainers — PostgreSQL réel)

```bash
# Requiert Docker
mvn -f java/pom.xml -pl worker -am test
```

### Tests E2E Playwright

Tests de bout en bout sur l'app déployée sur le LXC dev.

```bash
cd apps/web
E2E_BASE_URL=http://192.168.20.78:8080 npx playwright test
```

## Premier compte

En environnement vierge, accéder à `/setup` pour créer le premier compte admin (accessible uniquement si aucun utilisateur en base).

## Provisioning (première fois)

```bash
# Depuis le Mac — pousser le script vers Proxmox puis l'exécuter
scp scripts/provision-java.sh root@192.168.1.99:/opt/strapontin/scripts/
ssh root@192.168.1.99 "bash /opt/strapontin/scripts/provision-java.sh --env dev"
```

## Détruire et reprovisioner

```bash
ssh root@192.168.1.99 "pct set 114 --protection 0 && pct stop 114 && pct destroy 114"
# Puis relancer le provisioning
scp scripts/provision-java.sh root@192.168.1.99:/opt/strapontin/scripts/
ssh root@192.168.1.99 "bash /opt/strapontin/scripts/provision-java.sh --env dev"
```
