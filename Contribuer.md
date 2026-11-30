# Contribuer

Le déroulé d'un changement, du ticket à la release. Les commandes de démarrage sont dans [[Développement-local]], le déploiement dans [[Déploiement]].

## Tickets

- Tout constat réel donne un ticket, même mineur, avec sa gravité. Un point n'est pas ticketé seulement si un faux positif est prouvé. Un doute (cause ou impact non mesurés) se recontrôle au prochain passage de suivi, sans ticket.
- Avant le brouillon : tout vérifier (site officiel, API, données), chiffrer l'impact (salles, concerts, utilisateurs, notifications) et juger la **durabilité** : la cause racine de la classe de défaut, pas une donnée qu'un job ou une source réécrira.
- Un ticket « retirer X » commence par une recherche exhaustive de X (code, scripts, tests, docs, motifs associés).
- Trois parties : **Constat** (observé, preuve), **Analyse** (cause racine, mécanisme), **Attendu** (état souhaité, sans le comment). Pas de piste de correction, sauf un compte rendu de correction de données déjà exécutée ou une solution déjà validée (elle devient l'état cible).
- Un bug détecté tardivement documente sa durée d'invisibilité, et l'Attendu vise la détection elle-même.
- Une faille de sécurité est un ticket public complet, chemin d'exploitation compris.
- Titre sans numéro de jalon. Création : `gh issue create --title ... --body-file f.md --label bug --milestone <jalon>`, puis contrôle par `gh issue view N --json labels,milestone`. Étiquettes : `bug`, `enhancement`, `question`, `duplicate`, `invalid`.
- Lire les commentaires avec le corps (`gh issue view N --comments`). Un contenu manquant s'ajoute au corps, pas en commentaire. Une récidive sur un ticket fermé est un nouveau ticket.
- La date limite d'un jalon est à 23:59 : ne pas déplacer ses tickets le jour même.

## Branches et pull requests

- Toute tâche commence par `git checkout -b feature/nom-court` (`fix/`, `chore/`), avant toute édition. Exception : le wiki, qui est un dépôt à part (commits directs sur `main`, jamais de branche).
- Pull request vers `main` une fois validé sur le dev. `Closes #N` dans le **corps** (`--body-file`), mot-clé répété devant chaque ticket (`Closes #A, closes #B`).
- Jamais `git stash -u`, `git stash drop` ni `clear` : un fichier non suivi serait perdu.
- Après un merge : `git checkout main && git pull`, puis contrôle de la branche (`git branch --show-current`) et de `git rev-parse HEAD` contre `origin/main` avant tout tag.
- Clôture de jalon : `git fetch --prune`, supprimer en local et à distance toutes les branches mergées (`git branch -r --merged origin/main`).

## Avant le commit et la pull request

1. Code, puis tests E2E créés ou mis à jour.
2. Build Maven **avec tests** (jamais `-DskipTests`, Docker actif), déploiement sur le dev (`/deploy-dev`), tests.
3. Commit sur un message de la forme `type: description courte en français` (`feat`, `fix`, `refactor`, `docs`, `test`, `style`, `perf`, `chore`).
4. Documentation dans le même tour (voir plus bas).

La CI ne tourne que sur `main`, jamais avant le merge : rejouer en local toutes les commandes des jobs de `.github/workflows/ci.yml` qui le permettent (`front`, `analyse-statique`, `dependances`, `tests-java`, `secrets`).

- **Analyse statique complète avant le dernier push**, et après tout ajout de Javadoc ou de méthode : `bash scripts/analyse-statique.sh`, puis `cd front && npm run lint && npm run lint:css`. Limites à respecter en écrivant : commentaire de 80 caractères, Javadoc de 8 lignes, pas de littéral répété, classe sous 500 lignes. Un script qui écrit un fichier contourne le hook de formatage : relancer `spotless:apply`.
- **Régressions de déploiement** : une nouvelle variable d'environnement ou un `@Value` figure dans `provision.sh` et dans le `.env` de la prod avant le merge (le merge déploie). Relire `git diff` sur `scripts/`, `*.properties`, `migration/`, `.github/`. Après déploiement : logs, version, et un endpoint protégé qui répond 401 ou 403.
- **`provision.sh` ne s'exécute qu'au provisionnement initial** et `update.sh` ne déploie que les JARs : toute modification d'une valeur déjà déployée (JVM, PostgreSQL, HikariCP, Quartz) impose de comparer les unités et configurations réelles de la prod et du dev et de les aligner.

## Merge, release, déploiement

- Ne merger que quand tout est résolu : un test instable ou inexpliqué, même passé au retry, bloque le merge et la clôture.
- Tag et release seulement après une CI verte sur le dernier merge ; un tag ou une release publiés ne bougent jamais (un correctif postérieur entre dans `main` sans nouveau tag). Pas de release pour un correctif sans fonctionnalité notable.
- La prod se déploie uniquement par `/deploiement-prod` (run vert, JARs attestés, sauvegardes, `update.sh`, contrôles). Un script absent du LXC prod s'ajoute à `scripts/liste-exploitation.txt`.
- Le dev partage la clé Ticketmaster et l'IP publique de la prod : l'arrêter (`pct stop 114`) à la fin des tests. Il est en HTTP : ni service worker ni push navigateur hors localhost.

## Dépendances

La procédure est le skill `check-deps`. Règles d'exécution :

- Lire le changelog de chaque dépendance avant l'analyse (notes du dépôt au tag si la page est illisible), chercher chaque nouveauté dans le code, puis décider : implémenter, ignorer ou ticket.
- Un bump égale une analyse : pas de commit groupé sans analyse individuelle.
- CVE et vétusté de chaque dépendance épinglée, puis `bash scripts/analyse-dependances.sh local` avant la PR. Un avis sans correctif installable reçoit une exception datée (`osv-scanner.toml`) avant la PR, jamais après le merge.
- Santé d'une bibliothèque : mainteneurs, dernière release, soutien d'un framework ; lire les issues et annonces du dépôt, pas seulement `npm audit`.

## Version et changelog

- `<revision>` est unique dans `java/pom.xml` (les 7 modules enfants utilisent `${revision}`). On le change seulement à la demande, en fin de jalon.
- Changelog utilisateur (`front/src/pages/changelogVersions.js`) : jamais de section pour une version supérieure à `<revision>` ; seulement les changements visibles (fonctionnalité, comportement, interface), pas un refactor, l'infrastructure ou les tests.

## Documentation

- Le wiki sert de spécification. En cas de divergence entre le code et le wiki sur une règle visible (accès, durée, filtre), c'est une décision à poser, pas à trancher : le wiki peut porter l'intention et le code un bug.
- Mise à jour dans le même tour que le code, avant la PR, à chaque phase d'un plan : schéma SQL vers `Schéma-de-base-de-données`, job ou horaire vers le tableau des jobs d'`Architecture` et le CLAUDE.md du worker, route vers `Routes`, source vers `Sources-de-données`, règle métier vers `Spécifications`, comportement connu vers `Limitations`, décision d'architecture vers `ADR`, variable d'environnement vers `Développement-local`.
- À la clôture d'un jalon, relire toutes les pages listées par `/pre-pr` contre le code, vérifier chaque fait avant de l'écrire, puis `bash scripts/verifier-doc.sh`.
- Le wiki GitHub se sert depuis `master` : `git push github main:master`, puis `git ls-remote github refs/heads/master` doit être égal à `git rev-parse HEAD`.
- Le CLAUDE.md racine reste sous 20 Ko (mesuré en octets). Il garde les pièges non évidents, les décisions d'architecture, les conventions, la CI et les commandes de démarrage ; le détail d'un package va dans un CLAUDE.md imbriqué, le reste dans le wiki.
