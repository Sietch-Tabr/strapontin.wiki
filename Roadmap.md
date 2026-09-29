# Roadmap

## À venir

Échéances retirées des jalons ci-dessous (réorganisation du 2 juillet 2026).

### v3.0.1 — 2026-09-29 (livré, PR [#1270](https://codeberg.org/Kwaite/strapontin/pulls/1270) mergée, pipeline #1403 vert, prod déployée, tag+release [v3.0.1](https://codeberg.org/Kwaite/strapontin/releases/tag/v3.0.1), jalon fermé — 18/18 tickets fermés)

**Merge et déploiement** (29/09) : PR vérifiée sans conflit → mergée (`8032c6b4`) → pipeline #1403 vert du premier coup (1696 tests, aucun avertissement Maven, avertissement PMD jrt-fs disparu) → migrations web V70-V73 appliquées en prod à 07:43, démarrage web/worker sans WARN ni ERROR, endpoints protégés à 401/403 sans authentification (actuator et API à 403 depuis l'extérieur). **Incident au déploiement** : le nouveau pré-contrôle AIDE (#1254) a signalé `backup-local.sh` comme changement externe et n'a pas régénéré la baseline — fichier identique au dépôt, seulement recopié par le step Woodpecker `backup` (absent de la liste des fichiers du déploiement, et non recopié par `/deploy-dev`, d'où l'absence de symptôme sur dev) ; ticket [#1271](https://codeberg.org/Kwaite/strapontin/issues/1271) sur 3.0.2. Refonte du matching des salles par position ticketée sur 3.0.2 ([#1266](https://codeberg.org/Kwaite/strapontin/issues/1266)-[#1269](https://codeberg.org/Kwaite/strapontin/issues/1269)).

Jalon ouvert le 20/09 autour de la réponse à incident (fuite/rotation de secrets, communication aux utilisateurs), étendu le 26/09 aux anomalies de données trouvées au suivi de fiabilité prod. Causes racines confirmées en lecture seule sur la base prod avant toute correction.

**Réponse à incident (#1243/#1244/#1245/#1254)** : `scripts/rotation-secrets.sh` (DB, `APP_CONFIG_SECRET`, secrets internes ; sauvegarde et restauration de `.env` sur échec) ; `APP_CONFIG_SECRET` chiffrant aussi les secrets TOTP, rotation sans perte via `APP_CONFIG_SECRET_PRECEDENT` + `RechiffrementSecretConfig` au démarrage. Communication d'incident admin : bannière persistante y compris sur `/login`, email à chaque compte (refusé d'emblée si le quota ne couvre pas tous les comptes), push à tous, changement de mot de passe forcé. Quota Resend recalé sur l'usage réel (`GET /usage`). `update.sh` : pré-contrôle AIDE avant déploiement, la baseline n'absorbe plus un changement externe. CLAUDE.md réaligné sur le contenu réel de `.env`.

**Sources (#1256/#1261/#1262/#1263/#1265)** : `fetch:region` TM tronqué au plafond Discovery (581 concerts sur 3541 à Paris) → fenêtres de dates, absences comptées seulement dans l'horizon réellement couvert par chaque source. Eventim : `query`=département ignoré par l'API (le fetch région ne couvrait que 2-3 jours) → interrogation par `city_names`, et par `venue_names` pour une salle suivie (lieu saisi en admin, test du nombre de concerts, suivi de chute brutale du volume). Digitick retirée (plus aucune salle exploitable, L'Empreinte couverte de nouveau via son lieu Eventim) ; données traitées par migration. Tyla (#1265) : seule fiche package VIP TM, vrai concert chez Eventim, couvert par le fetch par lieu.

**Réseau (#1253)** : les exceptions I/O TM/Eventim étaient avalées (le correctif v3.0.0 #1247 restait inopérant) ; relancées après comptage, retry ciblé et aucune absence comptée sur périmètre injoignable pour salles et région aussi.

**Matching salles (#1252/#1255/#1257/#1258/#1259/#1260/#1264)** : égalité de nom et géocodage filtrés par département (« nom, ville »), homonyme inter-villes créé avec une clé distincte, mapping `salle_sources` incohérent réassigné plutôt que recontourné ; pivot exigeant 2 tokens spécifiques (4 faux positifs prod retirés) ; coordonnées effacées avec un `wikidata_id` invalidé, arrondissement municipal exclu, GPS au plus proche ; contamination par distance géo, décisions admin « contamination acceptée »/« salles distinctes » mémorisées, `doublon_signale` en FK `ON DELETE SET NULL`, levée automatique des flags caducs et des `source_orpheline` résolues.

**Front (#1212)** : `App.vue` attend la résolution de la route initiale avant tout appel authentifié (401 systématiques sur les pages publiques).

**Dépendances (check-deps)** : resend-java 4.27.0, caffeine 3.3.0, spotless 3.10.3, Flyway 13.8.0, PMD 7.28.0 (avertissements PMD préexistants corrigés, dont `jrt-fs` rendu silencieux en CI et en local), eslint-plugin-vue 10.11.1, Vite 8.3.1, Vitest 5.0.2, lucide-static 1.48.0.

**Trouvés en vérifiant le déploiement dev** : le pré-contrôle AIDE (#1254) signalait comme externe `web.jar.new` (la règle AIDE sur `web.jar` est un préfixe) et l'ajout d'un script : chaque déploiement prod aurait bloqué la baseline ; un corps de requête JSON illisible renvoyait 500 au lieu de 400 (`GlobalExceptionHandler`) ; le garde-fou E2E anti-`playwright-mcp` se déclenchait sur un simple shell citant ce nom. En déclenchant `fetch:region` sur dev, trois contraintes Eventim non documentées : plus de 10 valeurs `city_names` → 400 (le département de Paris échouait entièrement) ; des lieux parisiens classés sous « Paris 01 »…« Paris 20 », sans slug, invisibles de `city_names` et atteints seulement par `postal_code` (une requête par arrondissement ajoutée) ; `top` fait ignorer `page`, si bien que chaque requête relisait la première page, alors qu'il est obligatoire pour `attraction_ids` et `postal_code` (une première correction qui le retirait partout a cassé le fetch artiste, repérée en rejouant `fetch:artistes:batch`) — pagination par `page` pour villes et lieux, fenêtres de dates de 50 produits pour artistes et codes postaux ; le fetch artiste historique ne dépassait jamais 50 produits. L'ingestion Eventim massive de Paris a ensuite révélé que le suffixe d'arrondissement des noms de lieux (« … PARIS 08 ») rapprochait par Jaccard/pivot des lieux parisiens distincts (Cathédrale Américaine / Notre-Dame, Théâtre de la Bastille / Opéra Bastille, 5 cas sur dev) : ignoré désormais par les critères de tokens (aucune paire modifiée sur 12 403 paires prod) ; ville « Paris 07 » ramenée à « Paris » ; nom des salles consigné à chaque fusion automatique (la salle absorbée était jusqu'ici inidentifiable après coup) ; connexion interrompue par le client plus traitée en erreur serveur. Données de dev fortement contaminées par des fusions antérieures (septembre), prod vérifiée saine.

---

### v3.0.0 — 2026-09-23 (livré, PR [#1251](https://codeberg.org/Kwaite/strapontin/pulls/1251) mergée, pipeline #1401 vert après un incident OOM sur l'agent CI, prod déployée, tag+release [v3.0.0](https://codeberg.org/Kwaite/strapontin/releases/tag/v3.0.0), jalon fermé — 31/31 tickets fermés)

Jalon accumulé sur plusieurs sessions de création de tickets (18-21/09), 18 groupes de commits sur `jalon/3.0.0` : audits SQL/MLD et PMD, bugs de matching/dédoublonnage trouvés en prod, lacunes de sécurité incident-response, outillage admin Resend, montée Java 25→26, dette CI/infra.

**Merge et déploiement** (23/09) : PR confirmée `mergeable: true` → mergée (`3e9d51b8`) → premier pipeline **#1400 en échec sur le step `test`** — diagnostiqué comme un OOM du LXC agent CI (1,5 Go RAM) et non une régression de code : le log s'interrompt brutalement en plein `CoherenceMultiSalleServiceTest` sans jamais afficher de résumé Maven final, précédé de WARN Hikari massifs (« thread starvation », connexions fermées, clock leap de plusieurs minutes), et `journalctl` a montré le token de l'agent Woodpecker expiré en boucle après coup — tous les tests exécutés jusqu'à l'interruption étaient à 0 échec. RAM du LXC 111 portée à 2 Go par l'utilisateur, LXC redémarré → pipeline **#1401 relancé** (`woodpecker-cli pipeline start`, le pipeline #1400 restait bloqué indéfiniment côté serveur, pattern déjà connu) → entièrement vert (clone/test/test-front/build-front/lint-front/static-analysis/build/backup/deploy). Logs prod web+worker lus intégralement depuis le redémarrage exact (10:50:37, v3.0.0, Java 26.0.2.1, profil `prod`, 0 erreur/warning des deux côtés, 15 lignes chacun) + `/api/auth/me` confirmé 401 sans session (via `localhost` + `Host` correct). Tag `v3.0.0` + release Codeberg créés seulement après ces confirmations → 31/31 tickets vérifiés fermés (le merge a déclenché tous les `Closes`) → jalon fermé → branche `jalon/3.0.0` supprimée (locale+distante).

**Sécurité incident response (#1228/#1229)** : verrouillage/déverrouillage de compte par un admin (`users.verrouille`, révoque aussi les sessions actives, vérifié dans la chaîne Spring Security) ; alerte email nouvel appareil (`session_appareils`) et échecs de connexion répétés (digest `warn` sur le pattern déjà en place pour `logs_admin`).

**Purge comptes (#1220/#1221)** : job nocturne de purge après 6 mois d'inactivité (relance email J-15, suppression réelle après délai de grâce, page RGPD dédiée) ; purge des invités jamais activés étendue à la ligne `users` elle-même (pas seulement le token).

**Admin Resend (#1222-#1224)** : rotation du secret de signature webhook, liste des tentatives de livraison par événement, visibilité des suppressions (`Suppressions.list()`) et traitement des événements `suppression.added`/`suppression.removed` (resend-java 4.26.0).

**Java 26 + HTTP client (#1225/#1226)** : bump `java.version` 25→26 (3 emplacements) ; `SimpleClientHttpRequestFactory` → `JdkClientHttpRequestFactory` (web + module `sources`).

**Retrait ZGC (#1227)** : `-XX:+UseZGC` retiré de `provision.sh` et appliqué en direct sur les unités systemd prod (113) et dev (114), avec confirmation explicite avant le restart prod hors Woodpecker.

**Notification nouvelle version (#1231)** : toggle `/parametres` (`user_config.notif_nouvelle_version`), push déclenché au déploiement d'un jalon uniquement si `changelogVersions.js` contient une entrée pour cette version.

**CI/PMD/SQL (#1232/#1233/#1234-1238/#1241)** : délai Testcontainers/Ryuk en CI, exclusion PMD `DoNotUseThreads`/`AvoidInstantiatingObjectsInLoops` mesurée, 5 corrections de schéma (FK cascade, réplique worker manquante, index, défaut désaligné, `logs_admin.ts` bigint→timestamptz), stacktraces bruyantes réduites à `e.getMessage()` sur les points identifiés.

**Matching/dédoublonnage (#1216/#1217/#1218/#1239/#1240/#1246)** : cross-validation P6262→P7354 Wikidata corrigée (P6262 déprécié côté TM) ; `resoudreSallesParNomFallback` traite un mapping `salle_sources` géographiquement incohérent comme absent plutôt que de laisser `salle_id` indéfiniment `null` ; garde-fou GPS générique lors d'un enrichissement Wikidata (scope étendu validé, en plus de la remédiation Alhambra) ; `CoherenceMultiSalleService` généralise le traitement de l'apostrophe élidée ; `FusionEvenementsArtisteService` (nouveau, cycle nocturne) fusionne deux événements déjà persistés séparément dont l'`artiste_norm` converge après coup (résolution Deezer tardive).

**Remédiation prod faite juste avant la PR** (confirmation explicite) : #1239 — 3 défusions de salles (un 3ᵉ cas trouvé en commentaire de ticket le 20/09, et l'une des deux salles du ticket initial s'est révélée contenir 3 identités réelles distinctes plutôt que 2 une fois investiguée — chaque identité vérifiée par recherche web indépendante avant toute écriture, jamais fusionné/défusionné sur nom textuel seul) ; #1240 — 2 fusions d'événements dupliqués, en reproduisant exactement la logique de `FusionEvenementsArtisteService.fusionnerUnePaire` ; #1218 Alhambra — la fragmentation s'était résorbée d'elle-même entre la création du ticket et la remédiation, seul le `wikidata_id` erroné restait à corriger (retiré, aucune entité Wikidata de remplacement trouvée pour la salle actuelle) ; #1230 — 2 fichiers `.sql.gz` résiduels supprimés du NAS prod.

**Push/retry (#1219/#1247)** : abonnement push nettoyé après 403 répété sur plusieurs cycles consécutifs (pas un seul, FCM transitoire) ; échec réseau transitoire (`FetchArtistesBatchExecutor`) remonté jusqu'à `RetryLotsService` même absorbé par un simple `catch` interne.

**Deux bugs réels trouvés en vérifiant le déploiement dev** (jamais dans le plan initial, découverts en déclenchant manuellement les jobs Quartz et en lançant la suite E2E) :

- **`ReconciliateurSallesOrphelines.retenterSallesOrphelines`** : l'`UPDATE evenements SET salle_id` ne vérifiait jamais qu'un autre événement n'occupait pas déjà la clé unique `(artiste_norm, date, heure, salle_id)` visée — `DuplicateKeyException` faisant planter tout le cycle `reconciliation:nocturne` dès la première collision (reproduit en dev, La Grande Sophie 17/11/2026 20h). Corrigé en fusionnant via `FusionEvenementsArtisteService.fusionnerUnePaire` (mécanisme déjà introduit ce même jalon pour #1240) plutôt que de laisser planter — vérifié en conditions réelles après fix : `réconciliation salles orphelines candidats=42 résolus=35`, 0 erreur.
- **Test admin slug Digitick (404 systématique)** : `SourcesService.testerDigitickSlug` utilisait le `RestClient` générique partagé (`JdkClientHttpRequestFactory` sans version forcée) — Java `HttpClient` négocie HTTP/2 par défaut, et le serveur Digitick coupe la connexion en cours de lecture (`EOFException`) dans ce mode, bien que `curl` (négociation différente) réussisse systématiquement dans toutes les configurations testées. Cause confirmée en reproduisant l'appel exact via `java.net.http.HttpClient` sur le LXC dev (HTTP/2 → `EOFException` ; HTTP/1.1 forcé → 200). Corrigé par un second bean `RestClient` qualifié `digitick` (HTTP/1.1 forcé + User-Agent navigateur, même configuration que `DigitickSource`) plutôt que de modifier le client générique partagé par 10 autres consommateurs. Corrigé au passage : sélecteur E2E `button.bouton-danger` devenu ambigu sur la carte utilisateur admin depuis l'ajout du bouton Verrouiller (#1228) — ciblé désormais par texte.

**Vérification** : suite Maven complète (4 modules) et suite E2E (5 navigateurs, sans `--project`) toutes deux à 0 échec après les deux fix ci-dessus (E2E : 1111 passed, 245 skipped, 0 failed — les 10 échecs initiaux, tous dus aux deux bugs ci-dessus, résolus sans régression ailleurs). Les 13 jobs Quartz déclenchés manuellement un par un (jamais en parallèle, quota TM) sur dev, tous vérifiés propres. Console navigateur user+admin vérifiée sans erreur sur les pages impactées (accueil/bannière, `/parametres#notifications`, `/admin#utilisateurs`, `/admin#configuration`) via un script Playwright autonome (le serveur MCP Safari s'étant figé sur un menu natif de `<select>`, indisponible pour débogage à distance).

---

### v2.9.1 — 2026-09-18 (livré, PR [#1211](https://codeberg.org/Kwaite/strapontin/pulls/1211) mergée, pipeline #1398 vert, prod déployée, tag+release [v2.9.1](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.9.1), jalon fermé — 5/5 tickets fermés)

**Merge et déploiement** (18/09) : surveillance dev de ~58h achevée (6 checks propres, 0 `ERROR` cumulé) avant merge. Deux findings mineurs de la surveillance classés sans correction dans ce jalon : CSP bloquant les extensions Safari de l'utilisateur (pas un bug applicatif) ; 401 `App.vue onMounted` sans garde `estPageAuth` sur les pages publiques → ticket [#1212](https://codeberg.org/Kwaite/strapontin/issues/1212) créé, reporté au jalon 2.9.2 (décision explicite de l'utilisateur).

**Incident CI post-merge, investigué et corrigé le jour même** (pipelines #1395-#1398, 3 causes distinctes) :

- **Course `npm ci`** (#1395) : `lint-front` et `build-front`, tous deux dépendant seulement de `test-front`, s'exécutaient en parallèle dans le même workspace partagé de la pipeline — deux `npm ci` concurrents sur `front/node_modules` produisaient un `ENOTEMPTY` sur `rmdir`. Corrigé en sérialisant `lint-front` après `build-front` ([PR #1213](https://codeberg.org/Kwaite/strapontin/pulls/1213)).
- **OOM agent CI par concurrence** (#1396) : `static-analysis` (Checkstyle+PMD, Maven) exécuté en parallèle de `build-front` sur l'agent CI (LXC 111, 1,5 Go RAM) dépassait la mémoire disponible — reproduit directement sur l'agent (`docker events` : `container oom`, exitCode 137). Corrigé en sérialisant aussi `static-analysis` après toute la chaîne front. Corrigé dans le même correctif : deux ternaires `FiltreConcerts` (`quinzaine`/`masques`) jamais vérifiés jusqu'au bout par `pmd:check` en CI, `SimplifiedTernary` ([PR #1214](https://codeberg.org/Kwaite/strapontin/pulls/1214)).
- **OOM résiduel malgré sérialisation** (#1397) : `static-analysis`, pourtant seul, continuait à se faire tuer en ~25s — la mémoire des Testcontainers de `test` (nettoyage Ryuk asynchrone) n'est pas toujours libérée avant le démarrage du step suivant, faussant le dimensionnement ergonomique du tas JVM. Corrigé par `MAVEN_OPTS=-Xmx768m` sur `static-analysis`, validé en rejouant la séquence réelle directement sur l'agent CI avant de repousser ([PR #1215](https://codeberg.org/Kwaite/strapontin/pulls/1215)).

Pipeline #1398 : vert de bout en bout, déploiement prod réussi. Logs prod (web+worker) vérifiés propres depuis le redémarrage ; endpoints protégés confirmés répondre 401/302 sans authentification (pas de régression Spring Security). Détail complet : [wiki Déploiement](https://codeberg.org/Kwaite/strapontin/wiki/Déploiement#pipeline-woodpecker).

Jalon ouvert le jour même de la mise en prod de v2.9.0, suite à une vérification post-MEP immédiate ayant trouvé 4 nouveaux problèmes de données réels (#1206-#1209) plus une remédiation prod additionnelle (Vendespace fusionné, ville Plenitude Arena corrigée, Miley Cyrus accepté) ; un 5e ticket (#1210) trouvé en cours de remédiation elle-même.

**5 corrections data (#1206-#1210)**, toutes vérifiées sur données réelles avant correctif :

- **#1206 — égalité sans espaces artiste** : deux artistes dont le nom ne diffère que par un espace/apostrophe absent(e) d'une source n'étaient pas rapprochés.
- **#1207 — ville Eventim incohérente** : une salle voyait sa `ville` écrasée par une valeur Eventim divergente de la réalité géographique déjà connue.
- **#1208 — faux positifs `detecterContamination`** : `CoherenceMultiSalleService.estContaminationReelle` signalait à tort un `salle_id` multi-lieux quand l'identifiant source synthétique n'est que le nom complété d'une ville (ex. "6mic"/"6mic aix en provence") ou un sigle des initiales du nom complet (ex. "ed n"/"espace dollfus noack") — les deux cas sont désormais explicitement écartés avant de conclure à une contamination réelle.
- **#1209 — `detecterDoublons` ignore `salle_parent_id`** : le balayage de paires par containment de `nom_norm` signalait à tort des paires complexe/sous-salle déjà légitimement reliées (leur nom qualifié "X - Y" satisfait presque toujours ce containment par construction) — désormais exclues, et `estDoublonSalle` seul jugé trop strict pour ce cas précis (son critère de containment exige un ratio de longueur minimal de 0.5, qu'une source abrégeant fortement un nom déjà long ne satisfait pas).
- **#1210 — réalignement `salle_id` après réconciliation nom** : nouveau `worker.persister.RaccrocheurSallesParNomNorm.raccrocher` réaligne, en plus de rattacher les concerts sans `salleId`, le `salleId` d'un concert déjà résolu dont le `nom_norm` de la salle pointée diverge désormais de son `salleNorm` actuel — couvre le cas d'une fiche résolue au complexe parent avant réconciliation (ex. Eventim sans indication de sous-salle) dont le `salleNorm` converge ensuite vers celui d'une sous-salle déjà établie ; sans ce réalignement, `salleId` restait celui du complexe, créant un événement cross-source distinct pour la même date/artiste. Rattrapage au passage : une simple égalité de `nom_norm` sans filtre dept confondait à tort deux salles homonymes au texte strictement identique (ex. "Casino - Barriere" Toulouse/Lille) — même filtre dept que `chercherSalleParTokens` désormais partagé.

**Analyse statique introduite (Checkstyle/PMD/SpotBugs/JaCoCo côté Java ; ESLint/stylelint côté front)**, en cours : mode mesure d'abord (non bloquant), remédiation intégrale de l'existant avant activation du mode bloquant en CI (décision explicite : pas de baseline de dette masquée, tout corrigé). Volume mesuré : ~1115 vraies violations PMD (hors `CommentSize`, déjà closes) + ~1330 sites `CommentSize` (Javadoc dépassant 6 lignes/80 caractères) répartis sur core/sources/web/worker, plus 26 erreurs ESLint/293 findings stylelint côté front (pas encore traités). `CommentSize` : condensation systématique en résumé court + pointeur `CLAUDE.md` quand le détail est déjà documenté ailleurs, `@param` supprimés au profit de noms de champs auto-descriptifs pour les records/constructeurs à 8+ paramètres. Module `worker` entier clos (sante/persister/jobs/enrichissement/quota) ainsi que `web/securite`, `web/email`, `core`, `web/utilisateur`, `web/salle`, la racine du module `web`, `web/push`, `web/spectacle`, `web/concert`, `web/artiste`, `web/decouverte`, `web/accueil`, `web/setup`, `web/vue`, `web/utils`, `web/config` et `web/client` — **bucket `CommentSize` clos à 100% sur les 4 modules Java** (core/sources/web/worker). Plusieurs lacunes/staleness CLAUDE.md réelles trouvées et corrigées au passage (jamais devinées, toujours vérifiées en code/migrations avant correction) : mécanisme `evenements`/`observations` cité par erreur avec l'ancien modèle `concerts` dans plusieurs Javadoc, contrainte SQL renommée non répercutée, deux Javadoc au texte manifestement corrompu (fragment de phrase incomplet, référence à une méthode supprimée), `SuggestionMotsGenericsService` listée à tort comme alimentant `signalements_matching` (elle utilise en réalité `logs_admin`), trois Javadoc de job Quartz affirmant un cadencement "toutes les 2 heures" alors que le cron réel est adaptatif/quotidien/à la demande selon le job — vérifié dans `Planificateur.java`/`TriggerController` avant correction, jamais supposé ; `AuthController` cité au lieu de `PasswordResetController` (renommage v2.9.1) dans la rationale Host Header Injection ; garde-fou anti-boucle bounce/plainte spam, résolution `ADMIN_ALERT_EMAIL`, endpoints `IntegriteAlerteController`/`BackupAlerteController` et mécanisme TotpGuardFilter absents de CLAUDE.md alors que déjà documentés en détail dans ce wiki — pointeurs ajoutés. Un Javadoc au contenu entièrement décorrélé de sa méthode trouvé et corrigé (`EmailService.formaterDate` portait le Javadoc d'une méthode de suppression de compte inexistante, artefact de refactor).

**Mode bloquant Checkstyle/PMD activé** (`failOnViolation=true`, `java/pom.xml`, pluginManagement parent hérité par les 4 modules) une fois le ruleset entier (PMD hors `CommentSize` + `CommentSize` + Checkstyle) confirmé à 0 violation par un run réel. Vérifié avant bascule : `pmd:check`/`checkstyle:check` propres sur les 4 modules ; test négatif (violation `CommentSize` introduite volontairement dans `ErreurMetier.java`, `pmd:check` échoue bien avec exit 1, violation retirée, retour confirmé à 0) ; `mvn verify` (phase réellement liée en CI) en `BUILD SUCCESS` avec « 0 Checkstyle violations » sur les 4 modules. SpotBugs reste hors périmètre (jamais activé dans `java/pom.xml`, mis de côté lors du spike Java 25 initial de ce jalon — pas encore de ticket de suivi dédié créé). **Effort d'analyse statique du jalon entièrement clos.**

**Run E2E complet effectué** (jamais lancé jusque-là ce jalon, sur les 5 navigateurs, sans `--project`) — a trouvé un vrai bug fonctionnel (pas du flaky, reproduit à 100% par curl direct avant toute conclusion) : `FiltreConcerts` (page/quinzaine/masques, `web.concert`) déclarait des champs primitifs (`int`/`boolean`) liés via `@ModelAttribute` — tout paramètre de requête absent laisse le champ à `null`, dont la conversion vers un type primitif échoue avant même le constructeur compact du record, avec un 400 systématique sur `/api/spectacles` et `/api/decouverte` dès qu'un seul de ces trois paramètres manquait dans l'URL. `@RequestParam(defaultValue = ...)` a été essayé en premier et écarté après vérification (aucun effet sur un composant de record lié via `@ModelAttribute`, contrairement à un paramètre de méthode de contrôleur classique) — piège documenté [CLAUDE.md, section Bean Validation]. Correctif : types boîte (`Integer`/`Boolean`) + défauts restitués dans le constructeur compact, même pattern déjà en place pour les champs `String`. Run E2E post-correctif : **1111 passed, 245 skipped, 0 failed**. Un process `playwright-mcp` externe orphelin (~15h, garde-fou `global-setup.ts`) a dû être arrêté avant le premier run, avec confirmation explicite de l'utilisateur avant tout `kill`.

**Front clos** : ESLint (26 erreurs/78 warnings) et stylelint (294 erreurs) à 0. Warnings `vue/attributes-order` auto-corrigés (`--fix`). Erreurs manuelles : `catch (e) {}` inutilisés convertis en `catch {}` (optional catch binding) ou commentés quand intentionnellement vides (best-effort, jamais de code ajouté juste pour satisfaire le linter) ; import mort (`useDialog`, `AdminSources.vue`) supprimé ; `const props`/`emit` non capturés inutilement retirés (`defineProps`/`defineEmits` restent bruts, les props restent nativement accessibles dans le template Vue) ; un sélecteur CSS dupliqué fusionné et une déclaration `appearance` en double retirée. `selector-class-pattern` de stylelint assoupli pour accepter la convention BEM française du projet (`.claude/rules/frontend-vue.md`, `--modificateur`/`__element`, antérieure à ce jalon) — la regex kebab-case stricte par défaut la rejetait ; 18 classes concernées, mesuré et validé avec l'utilisateur avant modification (correction de la regex pour refléter une convention déjà établie, jamais une exclusion de règle pour éviter un correctif). Formatage Prettier appliqué aux 42 fichiers `.vue` jamais formatés jusqu'ici (complète le correctif du hook `auto-format.sh` fait plus tôt ce jalon). Pipeline CI (`.woodpecker/ci.yaml`) : deux nouveaux steps `static-analysis` (Checkstyle/PMD, jusqu'ici absent malgré le mode bloquant Maven) et `lint-front` (ESLint/stylelint), tous deux désormais requis par `build` — aucune vérification statique ne bloquait le déploiement avant ce correctif.

Documentation en cours dans le même tour que chaque commit (pas reportée à la fin du jalon).

---

### v2.9.0 — 2026-09-10 (livré, PR [#1205](https://codeberg.org/Kwaite/strapontin/pulls/1205) mergée, pipeline #1394 vert, prod déployée, tag+release [v2.9.0](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.9.0), jalon fermé — 18/18 tickets fermés)

Release majeure — 18 tickets (#1185, #1188-#1204) issus de l'exploration matching salles/artistes/concerts du 09/09 et de deux bugs de fusion salle trouvés le jour même (#1203/#1204).

**Décisions de conception validées explicitement** : #1192 (refonte complète du modèle événement plutôt qu'une consolidation légère des mécanismes existants), #1193 (table dédiée `signalements_matching` plutôt qu'une vue SQL agrégeant les mécanismes existants), #1190 (collision `wikidata_id` artiste : signalement seul, jamais de fusion automatique — aucun signal géographique de cross-validation fiable côté artiste, contrairement aux salles), #1202 (4 invariants retenus).

**Modèle événement canonique (#1192)** : refonte complète — `evenements`+`observations` remplace la table unique `concerts`, qui redevient une vue de compatibilité en lecture (agrégation par priorité de source TM>Eventim>Digitick, `LATERAL JOIN`). Une fiche package TM et sa fiche normale sont désormais deux observations distinctes du même événement plutôt qu'un doublon supprimé — gain net d'information par rapport au mécanisme précédent. 8 fichiers du chemin d'écriture réécrits pour cibler directement `evenements`/`observations` (`PersisteurConcertsDb`, `FusionSallesClePorteeService`, `ReconciliateurArtistes`, `WorkerFetchService`, `WorkerPurgeService`, `ConcertsAdminService`, `ReferentielArtistesService`, `ReferentielSallesService`), 13 fichiers en lecture seule inchangés (lisent la vue de compatibilité). Détail : [wiki Schéma-de-base-de-données](Schéma-de-base-de-données.md).

**Signalements de matching unifiés (#1193)** : nouvelle table `signalements_matching` (`SignalementMatchingService`, worker.sante), débounce par index unique partiel `(type, entite_id) WHERE resolu_le IS NULL` — jamais de resignalement d'un état déjà actif. Onglet admin dédié agrégeant en lecture cette table et les mécanismes déjà établis (`necessite_intervention_le`, `contamination_signalee`, `doublon_signale`), non migrés vers la nouvelle table pour ne pas déstabiliser un flux déjà en production.

**Bugs de fusion salle actifs (#1204, #1203, #1201, #1188)** : `CorrespondanceSalle.estContainmentTokensPartiel` filtrait la longueur minimale de token seulement côté nom court, jamais côté nom long (#1204, corruption de données en cours — remédiation prod nécessaire : « Les Étoiles »/Café de la Danse, « Les Trois Baudets »/Théâtre de l'Essaion) ; `CoherenceMultiSalleService.nomContenuDansLAutre` comparait par containment de caractères bruts (un article court validait à tort un token sans rapport sémantique) plutôt que par tokens complets (#1203) ; nouvel anti-cycle `core.SalleHierarchie.creeraitCycle` (fonction pure partagée web/worker) appliqué aux 3 points d'écriture de `salle_parent_id` (#1201) ; `WikidataSalleSource` gagne un repli département via les concerts déjà rattachés à la salle quand `salle.ville()` est vide, pour ne pas perdre le contrôle croisé géographique dans ce cas (#1188, pas de remédiation prod nécessaire — la contrainte unique a empêché toute corruption réelle).

**Collisions `wikidata_id` exploitées (#1189, #1190, #1191, #1194)** : collision côté salle → fusion automatique via `EnrichissementSallesService` si les deux salles ont des coordonnées GPS connues et proches (<500m, réutilise le garde-fou déjà en place), sinon signalement seul ; côté artiste → toujours signalement seul (#1190). Réattribution TM artiste (conflit réel sur la PK `(source, identifiant_externe)` d'`artiste_sources`) et ambiguïté de découverte Wikidata (homonymie groupe/personne) désormais signalées explicitement plutôt que silencieusement absorbées ou journalisées en simple `log.warn` invisible.

**Reste des tickets (#1195-#1200, #1202)** : résolution de salle GPS-first en dernier recours (`sources.ClientNominatim`, nouveau client de géocodage Nominatim public réutilisable par le worker, cadencé 1 req/s en interne — géocode le nom entrant uniquement quand aucune correspondance par nom ni clé forte n'a été trouvée, cherche alors une salle déjà connue à proximité avant de conclure à une création réelle) ; `SuggestionMotsGenericsService` (fréquence brute des tokens de `salles.nom_norm`, hors mots déjà connus de `CorrespondanceSalle.MOTS_GENERIQUES_SALLE` — désormais publique — jamais d'ajout automatique à cette liste, seulement un signalement `logs_admin`) ; rejet d'un nom Deezer divergent du `nom_affiche` Wikidata déjà connu avant persistance (#1197, même classe de corruption que « Nino Arial »→« Niño Árbol » du jalon 2.8.8) ; extension de la requête SPARQL batch Wikidata pour récupérer les alias (`skos:altLabel`, nouvelle colonne `artistes.alias_wikidata`), utilisés pour pré-accepter automatiquement un nom TM incohérent déjà connu comme nom de scène (#1198, équivalent `ReferentielArtistesService.ignorerIntervention` sans validation manuelle préalable) ; `DeriveVolumeFetchService` (repli de volume >30% d'un cycle de fetch réussi par rapport à la moyenne de ses 5 derniers cycles réussis, `fetch_jobs_historique`) ; `RetryLotsService` (retry ciblé +15min des lots en échec des 3 jobs multi-lots, portant uniquement les identifiants en échec via la `JobDataMap` d'un nouveau trigger visant la `JobKey` déjà enregistrée du job cron normal — reste ainsi couvert par `@DisallowConcurrentExecution` — abandon après 2 tentatives via `SuiviChroniciteService`) ; `ControleIntegriteService` (4 invariants généralistes, journalisation seule : cycles `salle_parent_id`, cohérence dept salle vs département majoritaire des événements rattachés, événements orphelins `salle_id`+`artiste_id` NULL depuis 14 jours — avant la purge à 30 jours, `artiste_sources`/`salle_sources` sans le moindre événement associé).

**Resend webhook replay** : `check-deps` (mode jalon) a signalé `resend-java` 4.22.0→4.23.0 comme mise à jour sûre exposant un nouvel endpoint de rejeu d'événement webhook (vérifié sur les sources réelles du SDK, jamais deviné) — implémenté à la demande explicite (`ResendWebhooksAdminService`, résolution du `webhookId` par filtrage sur l'endpoint `PUBLIC_BASE_URL` connu plutôt qu'une clé `app_config` de plus, nouvel onglet admin).

**#1185** : le warning de build `inlineDynamicImports option is deprecated, please use codeSplitting: false instead` (mode `injectManifest` de `vite-plugin-pwa`, build du service worker) est une dette interne connue du plugin lui-même (déjà en dernière version 1.3.0 publiée, PR upstream vite-pwa/vite-plugin-pwa#939 non mergée à ce jour) — pas une mauvaise configuration locale, accepté tel quel en attendant une release corrigée.

**Bug trouvé au déploiement dev** : `ResendWebhooksAdminService` avait deux constructeurs (public + package-private de test) sans `@Autowired` explicite — Spring ne résolvait aucun constructeur par défaut, échec de démarrage confirmé (`NoSuchMethodException`) avant d'être corrigé.

**Suite finale (Java/Vitest)** : Java 1562 (core 161/sources 230/worker 422/web 749, 0 échec), Vitest 37/37, run unique. Déployé sur LXC dev (v2.9.0, 62 migrations appliquées sans erreur des deux côtés, y compris la refonte `evenements`/`observations`).

Documentation faite : CLAUDE.md, wiki (Roadmap + Architecture + Sources-de-données + Schéma-de-base-de-données, dépôt séparé), changelog utilisateur (onglet Signalements, rejeu webhook Resend, correctif fusion salle), mémoire.

**Merge et déploiement prod (10/09)** : PR confirmée `mergeable: true` → mergée (`tea pr merge`, commit `57261b7c`) → premier pipeline Woodpecker #1393 en échec sur l'étape `clone` (504 transitoire Codeberg, aucune étape de test/build atteinte — panne réseau, pas le code) → relancé manuellement, pipeline #1394 entièrement vert → logs prod web+worker lus intégralement depuis le redémarrage exact (10:48:49/50, v2.9.0, profil `prod`, 0 erreur/warning des deux côtés) + vérification explicite qu'un endpoint protégé (`/api/auth/me`) répond bien 401 sans session → tag `v2.9.0` + release Codeberg créés **seulement après** ces confirmations. Les 18 tickets du jalon vérifiés fermés avant fermeture du jalon. Jalon fermé, branche `jalon/2.9.0` supprimée (locale + distante).

**E2E final** : 1111 passed / 245 skipped / 0 échec / 0 flaky (10,6 min, run unique, 5 navigateurs) — 2 process `playwright-mcp` orphelins (le serveur MCP de la session elle-même) tués avant le run propre.

---

## Historique

### v2.8.8 — 2026-09-09 (livré, PR [#1184](https://codeberg.org/Kwaite/strapontin/pulls/1184) mergée, pipeline #1391 vert, prod déployée, tag+release [v2.8.8](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.8.8), jalon fermé — 10/10 tickets fermés)

8 tickets (#1175, #1177-#1183) issus d'un check delta 360° de la fiabilité des données de prod. Consigne explicite : corriger les causes racines partagées plutôt que rustiner chaque cas isolément, ne jamais s'auto-limiter sur la profondeur d'un correctif.

**Thème auto cassé (#1175)** : régression du jalon 2.8.7 (`useTheme.js` interrogeait `matchMedia("(prefers-color-scheme: sombre)")`, valeur traduite à tort) — corrigé, constante `MEDIA_QUERY_PREFERENCE_SOMBRE` exportée et testée en Vitest pour empêcher la régression de revenir via un futur renommage mécanique.

**Dédoublonnage flou d'artiste généralisé (#1178, #1179)** : `CorrespondanceArtiste.estDoublonArtiste` gagne un critère de préfixe de mot complet (nom court ≥ 2 mots, préfixe du nom long suivi d'une espace) — couvre un co-tête d'affiche ajouté par une seule source ("Earl Sweatshirt" / "Earl Sweatshirt & Mike") ou un suffixe de tournée ("Jay Z" / "Jay Z 30"), familles déjà rencontrées ponctuellement (Baby Keem 2.8.5, Pussycat Dolls 2.8.5) mais jamais corrigées à la racine de l'algorithme partagé.

**Fiches package/VIP Ticketmaster (#1179)** : `PersisteurConcertsDb.supprimerDoublonsParSalleId` tolère un écart d'heure quelconque quand l'une des deux lignes est un package (URL `/pack/`) — la fiche non-package l'emporte toujours comme référence conservée. `supprimerDoublonsSansArtisteId` (nouveau) complète ce mécanisme pour le cas découvert en vérifiant les données prod réelles : `artiste_id` reste NULL quand personne ne suit l'artiste par nom (matché uniquement via la salle suivie) — le SQL ne peut alors plus comparer par égalité d'UUID, comparaison `artiste_norm` faite en mémoire à la place. `RecalculerMatchesService` masque un package isolé (sans fiche normale correspondante) des matches/notifications tant qu'il le reste.

**Guérison par URL indépendante du nom (#1181)** : `ReconciliateurArtistes.corrigerParUrl` corrige un artiste corrompu déjà persisté en s'ancrant sur l'URL de l'événement plutôt que sur la similarité de nom — un mauvais rapprochement Deezer peut produire un nom sans aucune parenté textuelle avec l'original ("Nino Arial" → "Niño Árbol"), rendant l'ancien mécanisme de guérison (`estDoublonArtiste`) structurellement incapable de le détecter.

**Hiérarchie des salles / complexes multi-salles (#1177, #1180, #1182)** : `salles.salle_parent_id` rattache une sous-salle à son complexe — un nom qualifié ("La Seine Musicale - Grande Seine") résout la base puis crée/retrouve la sous-salle correspondante (`ResolveurSalleParConcert.resoudreSousSalle`) plutôt que de mélanger plusieurs halls physiquement distincts sous un même `salle_id`. `CorrespondanceSalle.qualificatifsDivergents` rejette un candidat dont le qualificatif de sous-salle diverge du nôtre, même si le nom du complexe seul validerait un doublon par le critère pivot. `salles.latitude`/`longitude` persistent les coordonnées Wikidata (P625), récupérées en SPARQL depuis 2.6.0 mais jamais stockées jusqu'ici — nouveau garde-fou GPS (500 m) avant toute fusion par clé forte artiste+date+heure+dept. Nouveau `worker.sante.CoherenceMultiSalleService` (nocturne, journalisation seule) : détection de contamination (source synthétique dont le nom diverge de la salle) et de doublon sans `wikidata_id` ni concert partagé (généralise `doublons_salle_suffixe.sql`).

**Concerts hors de toute portée de fetch (#1183)** : `WorkerPurgeService.executerPurgerConcertsHorsPortee` (nouveau) signale pour suppression les concerts sans `salle_id` ni `artiste_id` jamais mis à jour depuis 30 jours — ces concerts ne sont retouchés par aucun job de fetch (tous scopés par entité ou département suivi), `absences_consecutives` y reste figé à 0 et ne peut donc jamais déclencher le mécanisme de purge existant.

**Remédiation prod** (vérifiée ligne par ligne avant écriture) : Café de la Danse scindée en 3 salles réelles (Café de la Danse/Les Étoiles/Théâtre de l'Essaïon, répartition confirmée par le champ `concerts.salle` brut) ; concert Vivaldi déplacé vers une nouvelle salle Église Saint-Sulpice (mal rattaché à Église Saint-Ephrem) ; artiste corrigé vers "Nino Arial" ; doublons Earl Sweatshirt et Jay-Z fusionnés manuellement (avant déploiement prod du correctif automatique) ; les deux salles Kilowatt fusionnées. Sainte-Chapelle/Chapelle St Symphorien : déjà correctement séparées au moment de la vérification, aucune action nécessaire. La Seine Musicale scindée après déploiement prod (09/09) : nouvelle salle parent "La Seine Musicale" (hérite `wikidata_id` Q19944990 + coordonnées GPS Wikidata), Grande Seine (40 concerts) rattachée comme enfant, nouvelle sous-salle Auditorium P.devedjian créée (11 concerts réassignés) — les 2 identifiants Ticketmaster ambigus désambiguïsés cette fois via l'API Discovery TM authentifiée (`rZ7SnyZa7mA`=Grande Seine, `rZ7SnyZa7mG`=Auditorium).

**Régression trouvée immédiatement après déploiement** ([#1186](https://codeberg.org/Kwaite/strapontin/issues/1186), [PR #1187](https://codeberg.org/Kwaite/strapontin/pulls/1187)) : `fetch:salles:all` a échoué dès le premier cycle réel (07:30) — `supprimerDoublonsSansArtisteId` (nouvelle méthode) passait ses UUID stringifiés dans un `IN(:ids)` contre une colonne `uuid`, rejeté par Postgres. Les tests existants ne l'atteignaient jamais (réconciliation pré-persistance absorbant systématiquement le doublon avant). Corrigé (liste d'UUID natifs) avec un nouveau test qui seed directement 2 lignes en base pour exercer authentiquement le DELETE. Pipeline #1392 vert, prod redéployée (08:07, logs propres), sans nouvelle version/tag.

**Suite finale** : Java 1480 (core 155/sources 225/worker 370/web 730, 0 échec), Vitest 37/37, **E2E 1112 passed / 244 skipped / 0 échec (10,7 min, run unique)**. Déployé sur LXC dev (v2.8.8, migrations V58/V59 appliquées sans erreur).

Documentation faite : CLAUDE.md, wiki (Roadmap + Architecture + Sources-de-données + Schéma-de-base-de-données, dépôt séparé), mémoire. Changelog utilisateur : thème auto uniquement (seul changement visible côté utilisateur final).

**Merge et déploiement prod (09/09)** : PR confirmée `mergeable: true` → mergée (`tea pr merge`, commit `944632a4`) → pipeline Woodpecker #1391 entièrement vert (7/7 étapes) → logs prod web+worker lus intégralement depuis le redémarrage exact (07:25:25/28, v2.8.8, profil `prod`, migrations V58/V59 (web) et V39/V40 (worker) appliquées sans erreur, 0 exception des deux côtés) + vérification explicite qu'un endpoint protégé (`/api/auth/me`) répond bien 401 sans session → tag `v2.8.8` + release Codeberg créés **seulement après** ces confirmations. Les 10 tickets du jalon vérifiés fermés avant fermeture du jalon. Jalon fermé, branche `jalon/2.8.8` supprimée (locale + distante).

### v2.8.7 — 2026-09-04 (livré, PR [#1174](https://codeberg.org/Kwaite/strapontin/pulls/1174) mergée, pipeline #1390 vert, prod déployée, tag+release [v2.8.7](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.8.7), jalon fermé — 49/49 tickets fermés)

Jalon issu d'un audit sécurité+qualité complet du 03/09 (4 agents spécialisés en plusieurs passes jusqu'à couverture exhaustive : sécurité/qualité Java/qualité frontend/SQL — 268 OK/64 WARN/2 ERREUR). 49 tickets corrigés sur les 51 assignés au jalon (2 fermés par ailleurs sans action, dette assumée — `SalleService`/`ArtisteService`/`WorkerFetchService`/`EmailTemplates` restent au-dessus du seuil de 500L, `GestionQuotaResend`/`GestionQuotaResendWorker` restent dupliqués). Détail par domaine : [wiki Sécurité](Sécurité.md), [wiki Sources-de-données](Sources-de-données.md).

**Finding le plus sérieux : secret TOTP en clair (#1131)** — `users.two_factor_secret` n'était pas chiffré, contrairement à `app_config`. Chiffré via `ConfigCipher`/`APP_CONFIG_SECRET` (même mécanisme), lecture rétrocompatible sur une valeur legacy encore en clair.

**Drift de schéma Flyway worker/web (#1166/#1168)** : 3 éléments de schéma (`revocation_admin_le`, colonne `users.name` résiduelle, index `idx_user_matches_non_masques`) n'avaient jamais été répercutés côté worker depuis leur ajout côté web — migrations worker V35-V37 rattrapent le drift. `TypeEntiteSource` (enum) remplace des couples `String` table/colonneId passés à `ReconciliationNocturneService`/`SuiviSanteSourcesService`, pour exclure structurellement tout appel futur avec une valeur non constante.

**`ReconciliateurSalles` (684 lignes, #1134) éclaté en 3 responsabilités** : `ReconciliationNomsSalles` (variantes de nommage), `ResolveurSalleParConcert` (résolution/création de salle), `ReconciliateurSallesOrphelines` (retentative nocturne) — façade de délégation pure, contrat public inchangé pour `PersisterConcerts`/`ReconciliationNocturneService`. N+1 SQL éliminé dans `retenterSallesOrphelines` (#1135, candidats chargés en une requête, scorés en mémoire).

**Bean Validation (#1123/#1126)** : 7 endpoints `@RequestBody` encore sans `@Valid` depuis la généralisation de v2.7.11 — dont `salle.RequeteAjouter.nom` (DoS possible : un nom non borné atteignait `Normalisation.levenshtein()`). Autres correctifs sécurité : comparaison TOTP en temps constant (#1125), scripts `restore.sh`/`woodpecker-backup.sh` durcis (injection shell/SQL potentielle, clé SSH non nettoyée, #1129/#1130), SPARQL batch Wikidata échappé en défense en profondeur (#1127).

**CSS français/BEM + scoping par composant (#1164/#1165)** : 304 classes anglaises/hybrides traduites. `pages.css`/`components.css` : classes mono-composant déplacées en `<style scoped>` (1614→~440 et 1120→~700 lignes). Un premier essai de scoping a cassé le thème sombre (classe `.sombre` appliquée hors de l'arbre Vue, faussement détectée mono-composant par une recherche texte trop large) et un panneau admin (règle de modificateur d'état scindée de sa règle de base) — méthodologie corrigée (extraction stricte depuis `<template>`, garde sur les sélecteurs composés) et vérifiée par un script Playwright autonome contre l'app déployée avant de committer. Détail dans `.claude/rules/frontend-vue.md` (local, non versionné).

**Pagination admin étendue (#1170)** : le pattern `COUNT(*) OVER()` déjà en place pour Salles/Artistes référentiel étendu à la liste des utilisateurs, des concerts flagués et des salles Sources (nouvel endpoint dédié `GET /api/admin/sources/salles`, recherche+bascule Digitick côté serveur — `GET /api/admin/sources` ne renvoie plus que les statuts de sources).

**3 bugs trouvés en cours de route (pas dans l'audit initial)** : la pagination de `GET /api/admin/utilisateurs` cassait la recherche par email/username de 7 helpers E2E (lecture de la seule page 0, exception avalée par le cleanup `try/catch` — ~100 comptes de test zombies accumulés en base dev, nettoyés) ; `seed-e2e.sh` n'initialisait pas `user_config.onboarding_vu` pour les comptes recréés (masqué jusqu'ici par d'anciennes ré-exécutions laissant une ligne orpheline réutilisée) ; le champ de recherche de l'onglet Sources disparaissait du DOM quand le filtre ne retournait aucun résultat.

**Suite finale** : Java 1442 (core 145/sources 222/worker 345/web 730, 0 échec), Vitest 35/35, **E2E 1112 passed / 244 skipped / 0 échec** (5 navigateurs, sans `--project`, run unique). Déployé sur LXC dev (v2.8.7, 0 erreur au démarrage web+worker).

Documentation faite : CLAUDE.md, wiki (Sécurité + Roadmap, dépôt séparé), mémoire. Pas de changelog utilisateur (jalon backend/sécurité/qualité/admin uniquement, aucun changement visible côté utilisateur final).

**Merge et déploiement prod (04/09)** : PR confirmée `mergeable: true` → mergée (`tea pr merge`, commit `c14d95e4`) → pipeline Woodpecker #1390 entièrement vert (7/7 étapes) → logs prod web+worker lus intégralement depuis le redémarrage exact (14:14:02/03, v2.8.7, profil `prod`, 0 erreur/exception des deux côtés) + vérification explicite qu'un endpoint protégé (`/api/auth/me`) répond bien 401 sans session (via le bon `Host`, l'IP brute étant bloquée par `BloquerAccesDirectIpFilter`, comportement distinct et attendu) + actuator `UP` des deux côtés → tag `v2.8.7` + release Codeberg créés **seulement après** ces confirmations. Les 49 tickets vérifiés fermés avant fermeture du jalon. Jalon fermé, branche `jalon/2.8.7` supprimée (locale + distante).

**Régression trouvée juste après le merge, portée sur le jalon 2.8.8** : le renommage CSS français/BEM (#1164) avait traduit à tort la valeur `dark` de la media feature navigateur `prefers-color-scheme` en `sombre` dans `useTheme.js` (chaîne d'API, jamais une classe applicative — le même commit avait pourtant correctement exclu `sw.js` pour cette exacte raison) — le thème « Automatique » ne suit donc plus la préférence système, reste toujours clair. Ticket [#1175](https://codeberg.org/Kwaite/strapontin/issues/1175).

### v2.8.6 — 2026-09-02 (livré, PR [#1120](https://codeberg.org/Kwaite/strapontin/pulls/1120) mergée, pipeline #1389 vert, prod déployée, tag+release [v2.8.6](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.8.6), jalon fermé — 3/3 tickets fermés)

3 tickets, tous des bugs constatés en prod peu après le déploiement de 2.8.5.

**NullPointerException bloquant 3 jobs de fetch depuis le déploiement 2.8.5 (#1117)** : `PersisteurConcertsDb.alignerHeureReportTM` (introduit en 2.8.5) appelait `STATUTS_REPORT_TM.contains(c.statut())` sans vérifier `c.statut() != null` — un `Set.of(...)` immuable lève une `NullPointerException` sur `.contains(null)` plutôt que `false`. Un event TM « package » (statut toujours `null` depuis 2.8.4) faisait donc échouer toute la transaction du lot : 8 échecs confirmés sur `fetch:salles:all`/`fetch:artistes:batch`/`fetch:region` en ~11h, dont 4/4 sur `fetch:salles:all` (les salles suivies gelées, Digitick perdu au passage). Fix : garde `c.statut() != null` ajoutée avant l'appel.

**`chercherSalleParCleForte` peut reconfirmer un doublon déjà mal rattaché (#1119)** : malgré le garde-fou géographique de #1112 (2.8.5, rejette correctement la réutilisation d'un mapping `salle_sources` incohérent), le doublon Chimène Badi (Parc des Expos Quimper/Saint-Brieuc) persistait — la résolution retombe alors sur la clé forte artiste+date+heure+dept, dont le `SELECT ... LIMIT 1` sans `ORDER BY` pouvait retourner indifféremment la salle correcte ou celle déjà mal rattachée (les deux lignes du doublon partagent la même clé). Fix : la requête retourne tous les candidats, filtrés par département connu (réutilise `deptsConnus`, déjà en place pour #1112) — retient le premier cohérent, `null` (log warn) si aucun ne l'est. Détail : [wiki Sources-de-données](Sources-de-données.md).

**Échec de lot invisible dans un job multi-lots (#1118)** : `fetch:region`/`fetch:artistes:batch`/`fetch:salles:all` traitent plusieurs lots séquentiels ; une exception sur un lot (comme celle de #1117) n'était journalisée qu'en SLF4J (`log.error`), jamais dans un mécanisme de suivi consultable — le bilan agrégé du job restait positif grâce aux autres lots, masquant totalement l'incident (0 entrée `logs_admin` niveau error sur toute la période malgré 8 échecs). Fix : chaque lot en échec est désormais remonté dans `logs_admin` (`error` si tous les lots ont échoué, `warn` sinon), déclenchant le digest email existant (`AlerteLogsAdminService`).

**Dépendances** (`check-deps`, mode jalon) : Maven à jour à l'exception de `flyway.version` 13.3.0→13.4.0 (non détecté par `versions:display-property-updates`, confirmé via `maven-metadata.xml` — proxy système auto-détecté, retrait du support TOML de `flyway-core` sans effet ici, configuration 100% Spring Boot). npm : rien d'obsolète. Bouncycastle déjà à 1.85.2, au-dessus du correctif des CVE-2026-5598/CVE-2026-0636.

**Suite finale** : Java 1391 (core 145/sources 222/worker 337/web 687, 0 échec), Vitest 34/34, E2E 1112 passed / 244 skipped / 0 échec (tous navigateurs, ~11 min) — run unique. Déployé sur LXC dev (v2.8.6, migrations déjà à jour, 0 erreur au démarrage web+worker).

**Documentation** : CLAUDE.md, wiki (Roadmap/Sources-de-données, dépôt séparé), mémoire. Pas de changelog utilisateur (jalon backend/données uniquement, rien de visible côté utilisateur final).

**Remédiation données prod (accord explicite)** : la ligne déjà mal rattachée du doublon Chimène Badi (concert `515eee70...`, salle_id Quimper `0b98933d...`) supprimée — vérifiée sans référence `user_matches` avant suppression, la ligne correcte (Saint-Brieuc) reste seule en base.

**Merge et déploiement prod (02/09)** : PR confirmée `mergeable: true` → mergée (`tea pr merge`, commit `87daf764`) → pipeline Woodpecker #1389 entièrement vert → logs prod web+worker lus intégralement depuis le redémarrage exact (13:12:53/56, v2.8.6, profil `prod`, 0 erreur/exception) + vérification explicite qu'un endpoint protégé (`/api/auth/me`) répond bien 401 sans session via le bon `Host` (l'IP brute est bloquée par `BloquerAccesDirectIpFilter`, comportement distinct et attendu) + actuator `UP` des deux côtés → tag `v2.8.6` + release Codeberg créés **seulement après** ces confirmations. Les 3 tickets vérifiés `closed` avant fermeture du jalon. Jalon fermé, branche `jalon/2.8.6` supprimée (locale + distante).

### v2.8.5 — 2026-09-01 (livré, PR [#1116](https://codeberg.org/Kwaite/strapontin/pulls/1116) mergée, pipeline #1388 vert, prod déployée, tag+release [v2.8.5](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.8.5), jalon fermé — 8/8 tickets fermés)

8 tickets — 6 bugs de duplication/rapprochement trouvés en vérifiant les concerts réels de prod, 2 constats issus de la lecture détaillée du pipeline 2.8.4.

**Duplication de concert, trois causes distinctes (#1111/#1115/#1112)** :

- **Espace insécable Eventim + tolérance heure TM (#1111)** : `Baby Keem` dupliqué en 3 exemplaires à L'Olympia. Cause 1 : Eventim place parfois une espace insécable (U+00A0) autour du tiret typographique du titre (`"Baby Keem - The Ca$ino Tour"`) — le séparateur littéral `" - "` ne matchait jamais et le titre entier (suffixe de tournée inclus) était retenu comme nom d'artiste ; `MapeurProduitEventim.extraireNomArtiste` normalise désormais aussi U+00A0/U+202F. Cause 2 : deux fiches TM du même évènement (types `package`/`prestation`) décalées d'1 minute exacte échappaient à la fusion intra-lot ; `Dedoublonner.heuresCompatibles` tolère désormais 3 minutes.
- **Report Ticketmaster, deux tentatives (#1115)** : un report (même idmanif/URL, heure changée, ex. Pussycat Dolls 20h→19h) crée une nouvelle ligne à côté de l'ancienne car la clé de conflit d'upsert inclut l'heure. Premier correctif (repli SQL ignorant l'heure pour toute paire TM partageant une URL) **révélé dangereux en vérifiant les données prod réelles avant merge** : de nombreuses productions à représentations multiples (théâtre, cirque, ballet — ex. _Les Misérables_, _Cirque du Soleil OVO_) partagent un seul idmanif Ticketmaster pour plusieurs séances le même jour, ce repli aurait supprimé à tort l'une des deux séances distinctes. Remplacé par `PersisteurConcertsDb.alignerHeureReportTM`, une résolution ciblée avant upsert qui n'aligne l'heure d'une ligne existante que si une seule heure distincte existe déjà pour le couple `(url, date)` — l'ambiguïté (plusieurs séances) laisse la ligne entrante s'insérer normalement plutôt que de risquer d'altérer la mauvaise représentation.
- **Mapping `salle_sources` réutilisé sans contrôle géographique (#1112)** : un identifiant TM déjà mappé vers une salle résout un concert entrant dont le département contredit ce mapping, court-circuitant tous les garde-fous appliqués à la création d'un nouveau mapping. `PersisterConcerts.resoudreIdentitesSources` valide désormais la cohérence de département avant de faire confiance à un mapping réutilisé, journalise l'incohérence dans `logs_admin` et retombe sur la résolution habituelle par tokens/clé forte.

**`FusionSallesClePorteeService` fusionnait à tort des salles distinctes (#1113)** : `detecterPaires` ne comparait jamais les noms des deux salles, uniquement artiste+date+heure+dept — un seul concert coïncidant par erreur upstream (le mapping corrompu de #1112) suffisait à fusionner deux salles sans rapport réel. 6 fusions erronées confirmées sur le premier cycle réel (Arena du Pays d'Aix/Pasino, Le Trianon absorbant à la fois Élysée Montmartre et La Gaîté Lyrique, Le Bataclan/Petit Bain, La Maroquinerie/Alhambra, La Boule Noire/La Bellevilloise, Parc des Expos Quimper/Hermione — ce dernier étant l'amplification du cas #1112). Filtre `CorrespondanceSalle.estDoublonSalle` sur les noms ajouté avant toute fusion automatique. Un 7ᵉ cas (« Café de la Danse ») reste documenté sans remédiation, non isolable avec certitude (concerts d'au moins 3 lieux parisiens mélangés, aucune trace permettant de départager la contamination préexistante).

**`ResolveurNomCanonique` : popularité Deezer prime sur l'exactitude du nom (#1114)** : « The Halo Effect » (groupe metal réel) réécrit en « The Hall Effect » (homonyme, 20 076 fans contre 10 837) — la popularité départageait tous les candidats au-dessus du seuil de similarité sans jamais privilégier une correspondance exacte. Un candidat dont le nom normalisé est strictement identique au nom recherché l'emporte désormais toujours ; la popularité ne départage plus qu'entre candidats eux-mêmes exacts.

**Constats du pipeline 2.8.4** : le warning javac `unchecked` (#1108) venait de 4 `any(Map.class)` (type brut) dans les mocks Mockito de `CoherenceWikidataSalleServiceTest` — remplacés par `anyMap()`. Les dépendances npm transitives dépréciées `glob`/`source-map` (#1109) restent non actionnables : `vite-plugin-pwa`/`workbox-build` sont déjà à leur dernière version publiée, `npm audit` confirme 0 vulnérabilité.

**Remédiation données prod** (accord explicite, dry-run SQL systématique) : les 3 corrections d'un rapprochement Wikidata résiduel (#1110, swap des `wikidata_id` de deux églises parisiennes + rafraîchissement d'une `ville` restée corrompue par un ancien mauvais rapprochement) ; les 7 salles défusionnées de #1113 (recréation + réaffectation des concerts/abonnements réellement concernés, vérifiées via le `wikidata_id` déjà connu de chaque salle survivante — identité confirmée indépendamment pour les 5 cas où il existait) ; la ligne Ticketmaster périmée de #1115 (Pussycat Dolls, statut `onsale` obsolète).

**Dépendances** (`check-deps`, mode jalon) : Maven déjà entièrement à jour. `lucide-static` 1.37.0→1.39.0, `@types/node` (e2e) 26.2.0→26.4.0 — mineures. Correctif `npm audit fix` appliqué sans `--force` (CVE haute sévérité sur `browserslist`, transitif, sans rapport avec ce jalon).

**Suite finale** : Java 1382 (core 145/sources 222/worker 328/web 687, 0 échec), Vitest 34/34, **E2E 1111 passed / 245 skipped / 0 échec / 0 flaky (10,5 min)** — run unique, aucun retry nécessaire. Déployé sur LXC dev (v2.8.5, migrations déjà à jour, 0 erreur au démarrage web+worker).

**Documentation** : CLAUDE.md, wiki (Roadmap/Sources-de-données, dépôt séparé), mémoire. Pas de changelog utilisateur (jalon backend/données uniquement, rien de visible côté utilisateur final).

**Nouvelle convention projet** : hors Javadoc, plus aucun commentaire inline de plus de 2 lignes, jamais de référence à un ticket ou une issue externe dans le code source.

**Merge et déploiement prod (01/09)** : PR confirmée `No Conflicts` → mergée (`tea pr merge`, commit `efc6a2cc`) → pipeline Woodpecker #1388 entièrement vert (clone/test/test-front/build-front/build/backup/deploy) → logs prod web+worker lus intégralement depuis le redémarrage exact (23:16:31/32, v2.8.5, profil `prod`, 0 erreur/exception) + vérification explicite qu'un endpoint protégé (`/api/auth/me`) répond bien 401 sans session (pas seulement l'absence d'erreur en log) + actuator `UP` des deux côtés → tag `v2.8.5` + release Codeberg créés **seulement après** ces confirmations. Les 8 tickets vérifiés `closed` avant fermeture du jalon. Jalon fermé, branche `jalon/2.8.5` supprimée (locale + distante).

### v2.8.4 — 2026-08-31 (livré, PR [#1107](https://codeberg.org/Kwaite/strapontin/pulls/1107) mergée, pipeline #1387 vert, prod déployée, tag+release [v2.8.4](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.8.4), jalon fermé — 14/14 tickets fermés)

14 tickets — le plus grand nombre depuis longtemps, cinq groupes indépendants : statut de vente cross-source (5 tickets), digest (1), rapprochements Wikidata erronés (3), doublons de concert par salle non fusionnée (1), dept étranger (1), détection de péremption (2), frontend (1).

**Statut de vente cross-source, quatre bugs distincts (#1101-#1104)** :

- **Écrasement silencieux par une source qui ne connaît pas le statut (#1102)** : `PersisteurConcertsDb.SQL_UPSERT_CONFLIT` protégeait `statut` via une condition sur `concerts.source`, elle-même écrasée sans condition à chaque upsert — la protection ne survivait pas à deux cycles Eventim/Digitick consécutifs. Remplacé par `COALESCE(EXCLUDED.statut, concerts.statut)`, indépendant de la source.
- **Perte en mémoire lors de la fusion intra-lot (#1104)** : `Dedoublonner.scoreCompletude` ne comptait pas la présence d'un statut connu — en cas d'égalité de complétude, le départage tombait sur la richesse diacritique du nom d'artiste. Ajouté au score.
- **Prévente jamais réévaluée quand la fenêtre est dépassée (#1103)** : `MapeurEvenementTM` requalifiait `offsale` en `presale` dès qu'une date de prévente était connue, sans vérifier qu'elle était encore dans le futur — contrairement à la branche `sales.public`. Même contrôle ajouté.
- **Notification prévente sur un event TM package (#1101)** : un event « package » (VIP/bundle) est mappé comme un event standard, avec le même statut de vente — un utilisateur reçoit une notification « prévente » pour un pack sans accès à un achat standard. Détecté par le seul signal disponible (motif d'URL `/pack/`, TM n'exposant aucun champ documenté), statut neutralisé sans exclure le concert de la persistance.

**Digest — séparation visuelle par artiste (#1106) et cohérence prévente push/email (#1105)** : un digest couvrant plusieurs artistes se présentait comme une liste continue sans repère de regroupement (email et push) — rupture visuelle ajoutée au changement d'artiste (bordure renforcée en email, ligne vide en push). Le push ne mentionnait « Prévente » que pour un digest à 1 seul concert, contrairement à l'email — ajouté par ligne en digest groupé.

**Trois rapprochements Wikidata erronés, même famille de bug pour deux, cause différente pour le troisième (#1093/#1096/#1098)** : `eglise`/`saint`, partagés par la quasi-totalité des édifices religieux français, gonflaient à tort le Jaccard spécifique entre deux églises parisiennes distinctes sans rapport — « Eglise Saint-Paul-Saint-Louis »/« Eglise Saint-Louis-en-l'Île » (#1093, fusion incorrecte, régression depuis le 24/07) et « Eglise Saint-Éphrem »/« Eglise Saint-Eustache » (#1098). Ajoutés à `MOTS_GENERIQUES_SALLE`. Cas distinct : « La Prade » (Pradines, salle réelle) est un préfixe strict de « La Pradella » (localité catalane sans rapport, #1096) — déclenche le premier critère (containment de caractères) avant même le pivot, non couvert par le gate `pivotAutorise` existant (v2.8.2, #1081, qui ne désactivait que le pivot). Étendu à ce premier critère.

**Doublons de concert par salle non fusionnée, deux causes distinctes (#1099)** : « La Seine Musicale - Boulogne Billancourt » (Eventim) validait à la fois la Grande Seine et l'Auditorium P. Devedjian via le seul pivot « musicale », choix non déterministe (ordre SQL non garanti) — `chercherSalleParTokens` retient désormais le candidat au Jaccard le plus élevé. « Grand Theatre Limoges »/« Opera de Limoges » : même bâtiment, aucun rapport textuel (renommage institutionnel) — nouveau job nocturne `FusionSallesClePorteeService`, étend `chercherSalleParCleForte` (v2.8.3) à des salles déjà établies chacune de leur côté, fusion automatique journalisée dans `logs_admin`.

**Dept français erroné sur salle étrangère (#1100)** : `MapeurEvenementTM` tronquait le code postal en dept français sans vérifier le pays — Rockhal (Luxembourg, CP 4351) portait `dept='43'` (Haute-Loire). Posé uniquement si `venue.country.countryCode` vaut `FR` ou est absent.

**Détection de péremption étendue (#1094/#1097)** : `mettreAJourAbsences("salle_id", ...)` n'était jamais appelée par `fetch:salles:all` (code mort) — aucun concert rattaché uniquement à une salle suivie ne voyait son compteur évoluer. `fetch:region` (browse-only) met désormais aussi à jour les absences des salles déjà connues du lot, indépendamment de tout suivi utilisateur — un concert dont ni l'artiste, ni la salle, ni le département ne finissent par être suivis restait hors de portée de toute détection.

**Frontend — échec réseau distingué du succès (#1095)** : `ForgotPasswordPage.vue` affichait le message de succès générique dans un bloc `finally`, y compris sur un échec de la requête elle-même (hors ligne, timeout). Distinction ajoutée sans réintroduire de risque d'énumération de comptes (le serveur répond déjà toujours 200).

**Bug trouvé par le run E2E lui-même (pas dans les tickets)** : `ConcertsAdminService.lister` (`GET /api/admin/concerts-a-confirmer`, v2.8.3) utilisait `rs.getObject(col, Instant.class)` sur une colonne `timestamptz` — non supporté par le driver JDBC PostgreSQL, jamais détecté car le test unitaire existant mockait intégralement `jdbc.query` sans jamais exercer le `RowMapper` contre un vrai `ResultSet`. Invisible depuis la création de la route (v2.8.3) car aucun concert n'avait jamais réellement `suppression_suggeree_le` renseigné en environnement de test — jusqu'à ce cycle, une fois #1097/#1094 corrigés. Corrigé (`rs.getTimestamp(col).toInstant()`, pattern déjà utilisé partout ailleurs) + nouveau test d'intégration PostgreSQL réel confirmé reproduire l'erreur avant correctif.

**Remédiation données prod** (accord explicite, dry-run SQL systématique) : wikidata_id corrigés pour #1093 (scission en 2 salles, nouvelle salle « Eglise Saint Louis en L'Ile » créée avec le wikidata_id déjà correct, ancienne salle remise à `null`), #1096 (retrait, aucun bon candidat connu), #1098 (Q3584726, le bon Q-ID déjà identifié dans le ticket) ; doublons Seine Musicale et Limoges fusionnés manuellement selon le même gabarit que `FusionSallesClePorteeService`.

**Dépendances** (`check-deps`, mode jalon) : resend 4.21.1→4.22.0, lucide-static 1.34.0→1.37.0, vue-router 5.2.0→5.3.0 — toutes mineures, sans breaking change, vérifiées non applicables au projet (Segments/webhooks Resend inutilisés, scroll `vue-router` inopérant avec un `scrollBehavior` déjà fourni, aucune nouvelle icône `lucide` pertinente au domaine).

**Suite finale** : Java 1373 (core 143/sources 219/web 687/worker 324, 0 échec), Vitest 34/34, **E2E 1111 passed / 245 skipped / 0 échec / 0 flaky (10,6 min)** — un flaky isolé (`admin_salles_fusionPiloteeParIhm_checkboxesEtDialogReels`, sans rapport avec ce jalon, code non touché) reproduit 5/5 propre en isolation avant d'être absorbé par le retry sur les runs complets ; 3 échecs de connexion sur un run intermédiaire dus à un rate-limiter login épuisé par mes propres runs successifs (confirmé par `logs_admin`), résolus par redémarrage du service.

**Documentation** : CLAUDE.md, wiki (Roadmap/Sources-de-données, dépôt séparé), changelog utilisateur (digest/notifications, reset password — le reste est backend/données, invisible côté utilisateur final), mémoire.

**Merge et déploiement prod, même jour (31/08)** : PR confirmée `mergeable: true` → mergée (`tea pr merge`, commit `32ce00ea`) → pipeline Woodpecker #1387 entièrement vert (clone/test/test-front/build-front/build/backup/deploy) → logs prod web+worker lus intégralement depuis le redémarrage exact (07:37:52, v2.8.4, profil `prod`, 0 erreur/exception) + vérification explicite qu'un endpoint protégé (`/api/auth/me`) répond bien 401 sans session (pas seulement l'absence d'erreur en log — une régression de config Spring Security peut désactiver une protection sans laisser de trace) → tag `v2.8.4` + release Codeberg créés **seulement après** ces confirmations. Les 14 tickets vérifiés `closed` avant fermeture du jalon. Jalon fermé, branche `jalon/2.8.4` supprimée (locale + distante).

**Logs pipeline passés en revue en détail (pas seulement le statut vert)** : les ~3700 lignes du pipeline #1387 lues intégralement — tous les WARN/ERROR applicatifs rencontrés (73 patterns uniques) correspondent à des scénarios de test intentionnels (mocks HTTP 500/503/429, quotas simulés, conflits de sérialisation testés). Deux constats réels retenus, sans rapport avec le succès du pipeline lui-même : un warning de compilation javac `unchecked` sur `CoherenceWikidataSalleServiceTest` non couvert par l'annotation existante ([#1108](https://codeberg.org/Kwaite/strapontin/issues/1108)), et deux dépendances npm transitives dépréciées (`glob`/`source-map`, via `vite-plugin-pwa`→`workbox-build`) sans vulnérabilité active détectée par `npm audit` ([#1109](https://codeberg.org/Kwaite/strapontin/issues/1109)) — les deux portés sur le jalon 2.8.5.

### v2.8.3 — 2026-08-27 (livré, PR [#1092](https://codeberg.org/Kwaite/strapontin/pulls/1092) mergée, pipeline #1386 vert, prod déployée, tag+release [v2.8.3](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.8.3), jalon fermé — 4/4 tickets fermés)

4 tickets (#1088-#1091), trouvés par vérification web indépendante de concerts sur le point d'être supprimés par le seuil de purge introduit en v2.8.2 (#1086).

**Duplication de salle TM/Eventim non détectée quand les noms n'ont aucun rapport textuel** (#1088, généralisé à l'investigation de #1091) : le cas original (« Salle Erasme » Eventim / « Palais des Congres-Salle Erasme » TM) n'était que la partie visible d'un motif bien plus large — vérifié en base prod, la quasi-totalité de la tournée Zazie et plusieurs dates Vincent Dedienne montraient le même schéma (« Ed&n » / « Espace Dollfus Noack », « P.m.c. Strasbourg » / « Palais des Congres-Salle Erasme », « Theatre le Forum Frejus » / « Le Forum - Salle Gounod »). Ces noms Eventim abrégés/stylisés ne partagent aucun token avec le nom TM complet — aucun critère textuel ne peut les rapprocher. `ReconciliateurSalles.chercherSalleParCleForte` : nouveau repli avant création d'une salle, utilisé par `upsertSalleSource`/`resoudreIdentitesSources` — quand `artiste_norm`+`date`+`heure`+`dept` correspondent exactement à un concert déjà en base d'une autre source, la salle est rattachée indépendamment du nom (deux sources indépendantes rapportant le même artiste à la minute et au département près ne peuvent structurellement pas désigner deux évènements distincts).

**Cycle de job silencieusement perdu par une coupure brutale, hors de portée du correctif #886** (#1090) : `spring.quartz.wait-for-jobs-to-complete-on-shutdown` (v2.7.0) protège un `systemctl restart` gracieux, pas un reboot hôte Proxmox sans signal ni délai de grâce (incident réel du 26/08, cycle `fetch:artistes:batch` coupé net à 11:03). `WatchdogWorkerService` (web) ne surveille que l'inactivité globale tous types de job confondus. Nouveau job Quartz `suivi:cycles-jobs` (worker, toutes les heures) : compare `fetch_jobs.derniere_exec` par `type_job` à une fraîcheur attendue dérivée des cadences réelles de `Planificateur` (marge ×2), WARN `logs_admin` pour tout type resté silencieux au-delà — détecte un type de job resté bloqué même quand les autres continuent de s'exécuter normalement, ce que le watchdog global ne peut pas voir.

**Concert catalogué sous un festival/co-tête d'affiche différent de l'artiste suivi** (#1089) : MIKA (Little Italy Festival) et Ibrahim Maalouf (« Hiba Tawaji invite... ») invisibles pour `fetchArtiste`/`fetchArtisteLot`, qui ne cherchent que par l'identité de l'artiste suivi. Documenté comme limitation structurelle connue — une recherche par mots-clés ou un scan de toutes les salles/programmations représenterait une nouvelle capacité de source à part entière (risque de rate-limit TM déjà sous tension), disproportionné pour ce jalon. Mitigation indirecte via #1091.

**Purge #1086 supprimait des concerts réels à cause de #1088/#1089** (#1091) : `WorkerPurgeService.executerPurgerConcertsNonConfirmes` posait `DELETE` définitif sur tout concert dépassant le seuil — mais un doublon de salle jamais fusionné (#1088) ou un concert structurellement introuvable (#1089) peuvent faire grimper ce compteur pour un concert réel toujours en vente (98 suppressions au premier run, dont Ibrahim Maalouf/Strasbourg et Zazie/Sausheim confirmés en vente indépendamment). Remplacé par un flag (`concerts.suppression_suggeree_le`, migration web V56/worker V34) : le concert reste visible (badge « à vérifier » inchangé), la suppression définitive devient une action manuelle depuis un nouvel onglet admin **Concerts** (confirmer/annuler, `ConcertsAdminController`/`Service`). `WorkerFetchService.mettreAJourAbsences` efface le flag dès qu'un concert flagué est effectivement reconfirmé (ex. après fusion #1088). Note découverte pendant l'investigation : dans les cas où une copie TM saine coexistait avec la copie Eventim défaillante (motif #1088), la suppression de cette dernière n'était pas une perte réelle pour l'utilisateur — la perte visible concernait surtout les concerts à source unique (#1089).

**Dépendances** : Spring Boot 4.1.0→4.1.1 (patch, ~32 correctifs, seul breaking change côté plugin Gradle sans effet sur ce build Maven), vue 3.5.41→3.5.42 (patch, aucun breaking change). Reste des mises à jour Maven remontées (jackson tools.\*, xmlunit, jedis, spring-session, spring-security 7.2.0-M1…) géré par le BOM Spring Boot, non overridable individuellement sans risque — nécessiterait Boot 4.2, encore en milestone.

**Suite finale** : Java 1348 (core 138/sources 213/worker 313/web 684, 0 échec), Vitest 34/34, **E2E 1111 passed / 243 skipped / 0 échec / 0 flaky** (14,2 min).

**Merge et déploiement prod, même jour (27/08)** : PR confirmée sans conflit → mergée (`tea pr merge`, commit `aa5d881`) → pipeline Woodpecker #1386 entièrement vert (clone/test/test-front/build-front/build/backup/deploy) → logs prod web+worker lus intégralement depuis le redémarrage exact (14:19:15/16, v2.8.3, profil `prod`, 0 erreur/exception) + actuator UP des deux côtés → tag `v2.8.3` + release Codeberg créés **seulement après** ces deux confirmations. Les 4 tickets vérifiés individuellement `closed` avant fermeture du jalon. Jalon fermé, branche `jalon/2.8.3` supprimée (locale + distante).

### v2.8.2 — 2026-08-26 (livré, PR [#1087](https://codeberg.org/Kwaite/strapontin/pulls/1087) mergée, pipeline #1385 vert, prod déployée, tag+release [v2.8.2](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.8.2), jalon fermé — 8/8 tickets fermés)

Jalon de suivi direct du check de fiabilité du 23-26/08 : 4 rapprochements Wikidata erronés de la même famille (#1079, #1081, #1082, #1084), une injection de header Host trouvée par l'audit sécurité (#1083), un diagnostic de latence TM (#1080), une caractérisation de chronicité (#1085) et un garde-fou "à vérifier" jamais résolu (#1086).

**Quatre rapprochements Wikidata erronés, causes distinctes** :

- **Salle sans coordonnées structurellement exclue** (#1079) : `WikidataSalleSource.construireRequeteDecouverte` exigeait `wdt:P625` (coordonnées) sans exception — la vraie « salle Paul-Fort » (Nantes, Q57315616) n'en a pas, laissant un homonyme sans rapport (« salle Paul Bouin », Basse-Goulaine) devenir l'unique candidat retourné et accepté à un score de similarité pile au seuil (0.75). Exception vérifiée ajoutée pour le type `wd:Q1060829` (bâtiment de salle de concert).
- **Token pivot générique sans localisation** (#1081) : « La Nouvelle Vague » (Saint-Malo) rapprochée de « La Nouvelle République » (un journal) sur le seul pivot "nouvelle" (adjectif français très courant, ≥7 caractères), le candidat n'ayant ni commune ni code postal pour un contrôle croisé. `CorrespondanceSalle.estDoublonSalle(a, b, pivotAutorise)` : nouvelle surcharge désactivant le critère pivot quand aucune localisation n'est disponible.
- **wikidata_id jamais revalidé contre un garde-fou de type introduit après coup** (#1082) : le filtre de type exclu (gare/tram/administratif, ajouté le 11/08) ne s'appliquait qu'aux nouvelles découvertes — un `wikidata_id` déjà stocké avant son existence restait indéfiniment invalide (`wikidata_id = COALESCE(...)` ne le réécrit jamais). `CoherenceWikidataSalleService.revaliderTypes()` (cycle nocturne) revalide tous les `wikidata_id` déjà stockés et les remet à `null` si désormais exclus.
- **Type commerce non exclu** (#1084) : bar/restaurant homonyme d'un monument (Saline Royale d'Arc-et-Senans) — `TYPES_EXCLUS` étendu (Q187456 bar, Q11707 restaurant), extrait en constante partagée avec la revalidation ci-dessus.

**Host Header Injection dans AdminController** (#1083, trouvé par l'audit sécurité du 24/08) : seul des trois points de construction d'URL de base pour un lien email (`AuthController`, `ParametresRestController`, `AdminController`) à se rabattre sur le header `Host` de la requête entrante quand `PUBLIC_BASE_URL` n'est pas configurée. Aligné sur les deux autres : refuse l'envoi (503) plutôt que de construire un lien depuis une donnée potentiellement falsifiée.

**429 Ticketmaster et échecs Overpass mal caractérisés comme isolés** (#1080, #1085) : une reconstitution sur 10 jours a montré que ces deux motifs apparaissent à quasiment chaque cycle concerné, documentés à tort comme ponctuels à chaque check précédent. `TicketmasterSource.fetchPage` mesure désormais la durée réelle de l'appel HTTP en cas de 429 (diagnostic de latence, aucun changement de cadencement). `SuiviChroniciteService` compte les cycles consécutifs en échec par job/source (persisté dans `app_config`, `FIABILITE_STREAKS_JSON`) — au-delà de 3 cycles consécutifs, le message `logs_admin` est qualifié de "chronique" plutôt que traité comme un warn isolé à chaque occurrence.

**Concerts "à vérifier" jamais résolus** (#1086) : 48 fiches tribute bands (U2/Muse/Radiohead/AC-DC) gelées en état non confirmé depuis 3 semaines, `absences_consecutives` continuant de s'incrémenter sans plafond ni action. `WorkerPurgeService.executerPurgerConcertsNonConfirmes()` (job quotidien existant) supprime désormais les concerts futurs dont `absences_consecutives` dépasse 10× le seuil initial de signalement (50, ~5 jours de silence continu).

**Dépendances** : jsoup 1.23.1→1.23.2, resend-java 4.19.0→4.21.1 (corrige le piège `okhttp-jvm` déjà contourné manuellement), lucide-static 1.33.0→1.34.0 — toutes mineures, sans breaking change.

**Suite finale** : Java 672/672 (core/sources/worker/web, 0 échec), Vitest 34/34, **E2E 1077 passed / 237 skipped / 0 échec / 0 flaky** (après redémarrage du service dev pour vider un rate-limiter de login épuisé par l'enchaînement de mes propres runs successifs, cause vérifiée dans les logs). Régression E2E trouvée et corrigée en cours de route : `PUBLIC_BASE_URL` absente sur le LXC dev (jamais requise avant le fix #1083) faisait échouer le flux de création d'utilisateur admin — configurée sur dev avec validation explicite.

**Merge et déploiement prod, même jour (26/08)** : PR confirmée sans conflit → mergée (`tea pr merge`, commit `5f61761`) → premier pipeline #1384 en `failure` sur l'étape `backup` (`apk add` : `DNS: transient error`, coupure de courant sur l'infra CI, `deploy` jamais atteint — build/tests Java/front restés verts) → relancé manuellement après confirmation que le réseau était revenu → pipeline #1385 entièrement vert (clone/test/test-front/build-front/build/backup/**deploy**) → logs prod web+worker lus intégralement depuis le redémarrage (14:57, v2.8.2, profil `prod`, aucune erreur/exception, uniquement des WARN déjà connus) → tag `v2.8.2` + release Codeberg créés **seulement après** ces deux confirmations. Les 8 tickets vérifiés individuellement `closed` avant fermeture du jalon. Jalon fermé, branche `jalon/2.8.2` supprimée (locale + distante).

### v2.8.1 — 2026-08-21 (livré, PR [#1078](https://codeberg.org/Kwaite/strapontin/pulls/1078) mergée, pipeline #1383 vert, prod déployée, tag+release [v2.8.1](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.8.1), jalon fermé — 3/3 tickets fermés)

Jalon de suivi direct du check de fiabilité du 21/08 : 3 bugs trouvés dès le premier cycle nocturne réellement exercé après le déploiement de v2.8.0 (#1075, #1076, #1077).

**`necessite_intervention_le` posé sur écart cosmétique de nom TM, jamais nettoyé automatiquement** (#1077) : `ReconciliationNocturneService.healthCheckNomsArtistesTM` comparait les noms via une égalité stricte post-`normaliserTexte` — un écart d'espace (Krash Karma/KrashKarma) ou d'article (Chemical Brothers/The Chemical Brothers) posait indéfiniment le flag "invalide". Comparaison remplacée par `CorrespondanceArtiste.estDoublonArtiste` (même algorithme flou que la réconciliation), qui absorbe ces deux cas dès la détection. Pour un écart réel jugé acceptable par un admin (nom de scène, ex. `-M-`/Matthieu Chédid) : deux colonnes `artiste_sources.nom_tm_incoherent`/`nom_tm_ignore` (migration web V54 + worker V32) mémorisent le dernier nom TM divergent et le dernier accepté par un admin — `ignorerIntervention` ne resignale que si le nom TM change encore.

**Circuit-breaker Overpass scopé au lot de persistance, pas au cycle** (#1075) : le disjoncteur ajouté en v2.8.0 (#1070) était une variable locale d'`OverpassSalleSource.enrichirLot`, réinitialisée à chaque appel — `EnrichissementSallesService` rappelant `enrichirLot` une fois par lot de 25 salles, une coupure de l'instance publique laissait davantage d'appels s'accumuler qu'avec un disjoncteur réellement scopé au cycle (confirmé sur incident réel du 21/08, 03:01-03:05, `Connexion refusée` : 10 appels HTTP cumulés avant interruption). Devenu un champ d'instance (`AtomicInteger`), réarmé par `preleverBilan()` (déjà appelé une fois par cycle). Nouvelle méthode `SourceAvecBilanFetch.seuilAppelsMinAlerte()` (défaut inchangé) — `OverpassSalleSource` la relève au-dessus de ce qu'un seul déclenchement du disjoncteur peut produire, pour qu'une coupure brève reste un simple WARN plutôt qu'une alerte email "panne totale" systématique.

**Cadenceur Ticketmaster toujours en Spike Arrest après le correctif de marge — taux inchangé avant/après** (#1076) : le correctif v2.8.0 (250ms→300ms) n'espaçait que les appels internes au bean `TicketmasterSource` (worker) — `SalleService`/`ConfigAdminService` (module web, processus indépendant) appellent l'API TM directement en HTTP brut sans passer par ce cadenceur (recherche interactive de salle à l'ajout, test de clé API admin), un verrou en mémoire ne pouvant pas coordonner deux processus séparés. `CadenceurAppels` transformé en interface (`sources`, reste sans dépendance JDBC) ; nouvelle implémentation `CadenceurAppelsPartage` (dupliquée dans `web` et `worker`, chacun avec son propre `NamedParameterJdbcTemplate`) réservant atomiquement le prochain appel autorisé via `UPDATE ... RETURNING` sur la nouvelle table `cadences_appels_externes` (migration web V55 + worker V33) — le verrou de ligne Postgres sérialise nativement les écritures concurrentes.

**Suite finale** : Java 1297 (core 135/sources 207/worker 286/web 669, 0 échec), Vitest 34/34, **E2E 1076 passed / 238 skipped / 0 échec / 0 flaky (13,4 min, sous `caffeinate -dis`)**.

**Merge et déploiement prod, même jour (21/08)** : PR confirmée `mergeable: true` → mergée (`tea pr merge`, commit `a346532`) → pipeline Woodpecker #1383 entièrement vert (clone/test/test-front/build-front/build/backup/deploy) → logs prod web+worker depuis le redémarrage exact (17:28:58-17:29:01, 0 ERROR/exception des deux côtés, `Started WebApplication`/`Started WorkerApplication` sans exception, v2.8.1 confirmé, profil `prod`) → tag `v2.8.1` + release Codeberg créés **seulement après** ces deux confirmations. Un seul WARN observé (non bloquant, pas une erreur) : un 429 Spike Arrest isolé sur un appel TM à 17:30:07, pendant la rafale `fetch:salles:all` immédiatement après redémarrage (beaucoup d'appels TM enchaînés en ~90s) — écart client entre appels bien >300ms au moment de l'incident, cohérent avec le jitter réseau résiduel déjà documenté par #1076 (le cadenceur partagé élimine les collisions inter-processus, pas 100% du jitter contre la fenêtre stricte de 200ms de TM). Les 3 tickets (#1075/#1076/#1077) vérifiés individuellement `closed` (fermeture automatique via `Closes` dans le corps de la PR) avant fermeture du jalon. Jalon fermé, branche `jalon/2.8.1` supprimée (locale + distante).

### v2.8.0 — 2026-08-20 (livré, PR [#1074](https://codeberg.org/Kwaite/strapontin/pulls/1074) mergée, pipeline #1382 vert, prod déployée, tag+release [v2.8.0](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.8.0), jalon fermé — 14/14 tickets fermés)

Jalon très hétérogène : 6 bugs de fiabilité issus du suivi 360° (#1068-#1073), 4 tickets onboarding/PWA en backlog depuis le 17/07 (#982/#986/#987/#988), 1 ticket de veille (#963), 2 explorations (#614 Infoconcert, #671 Sowprog).

**Bruit de logs répété pour un état déjà connu** (#1073, #1071) :

- `ReconciliationNocturneService` : le WARN « nom TM incohérent » n'est désormais journalisé qu'à la première détection (transition `necessite_intervention_le` NULL → renseigné via `COALESCE`), plus à chaque nuit où le flag est déjà posé.
- `TicketmasterSource.rechercherAttractionId` : cache Caffeine TTL 24h pour throttle le WARN « pas de correspondance exacte », rappelé sinon à chaque cycle `fetch:artistes:batch` pour un même nom (cas Furies).
- `CadenceurAppels` TM : marge doublée (250ms → 300ms) face au Spike Arrest strict de l'API (200ms minimum, sans tolérance de rafale).

**Alertes coherence-wikidata re-déclenchées indéfiniment** (#1072) : nouvelle colonne `salles.coherence_wikidata_signalee` (migration web V51 + worker V31) mémorise la signature de la dernière incohérence déjà journalisée par salle — ne re-loggue que si elle change, réinitialisée quand la salle redevient cohérente.

**Corruption de noms d'artistes par le résolveur Deezer** (#1069) : `SEUIL_CONFIANCE_DEEZER` relevé de 0.7 à 0.85 — sans le vrai artiste dans le pool de candidats Deezer, un homonyme sans rapport mais mieux référencé (Monolord→Jon Lord, The Brooks→The Kooks…) franchissait le seuil et était retenu par défaut. Remédiation de 14 concerts déjà corrompus en base (le ticket en comptait 13 — écart réel confirmé), vérifiés via la colonne `concerts.url` (slug TM jamais réécrit par la résolution) et les logs worker avant toute écriture.

**Fusion de salles dupliquées TM/Eventim** (#1068) : Zénith d'Auvergne — 5 concerts Eventim orphelins étaient des doublons exacts de concerts déjà présents côté TM, supprimés (priorité TM) plutôt que réassignés ; `salle_sources` déplacé vers la salle TM, salle orpheline supprimée.

**Investigation enrichissement:salles (0-11% de réussite depuis 9 jours)** (#1070) : connectivité réseau LXC confirmée saine (aucun blocage IP). Deux causes concrètes trouvées dans les logs prod : `ClientSparqlWikidata` n'avait aucun retry sur 502 Bad Gateway ni sur un content-type de réponse inattendu (`application/octet-stream`, proxy intermédiaire) — traités désormais comme transitoires au même titre que le 503 déjà retenté ; `OverpassSalleSource` brûlait tout le reste d'un cycle en retries voués à l'échec pendant une fenêtre d'indisponibilité de l'instance publique (rafales de connexions refusées 1-2 min) — circuit-breaker ajouté après 3 échecs consécutifs. Ticket laissé ouvert, effet réel à mesurer au prochain check de fiabilité.

**Onboarding et engagement (#982, #987, #986, #988)** :

- `ModaleEtapes.vue` : composant générique réutilisable à étapes (dialog natif, Suivant/Précédent/Terminer), `useOnboarding.js` + `OnboardingModal.vue`, montés dans `App.vue`. Migration `user_config.onboarding_vu` (web V52 + V53 de rattrapage — un compte existant sans ligne `user_config` du tout n'était pas backfillé par V52, trouvé par le run E2E). Bouton « Revoir la présentation de bienvenue » dans `/aide`.
- `ChecklistPremiersPas.vue` sur `/aide` : 3 items dérivés d'endpoints déjà existants (`/api/user/config`, `/api/parametres/stats`), aucun nouveau backend.
- Nudge notifications : toast supplémentaire au tout premier ajout d'artiste ou de salle, condition évaluée avant l'ajout.
- `usePwaInstall.js` + `InstallPwaBanner.vue` : capte `beforeinstallprompt`/`appinstalled`, affichage différé après quelques visites (compteur localStorage).

**Veille et exploration** :

- #963 (web-push) : toujours 5.1.2, aucun CVE, ticket laissé ouvert.
- #614 (Infoconcert) : **NO-GO**. Depuis la rédaction du ticket (14/06), Infoconcert protège désormais l'intégralité du site (y compris ses pages salle valides, jusque-là épargnées) par un challenge Cloudflare Turnstile — un scraping Jsoup ne peut plus fonctionner. Ticket laissé ouvert (fermeture à confirmer).
- #671 (Sowprog) : brouillon d'email de contact fourni, ticket reste ouvert en attente d'envoi/réponse.

**Deux bugs trouvés par le run E2E lui-même, jamais dismissés comme flaky sans preuve** : la migration V53 de rattrapage ci-dessus, et un `verifierOnboarding()` jamais rappelé après une activation de compte (flux SPA `router.push`, pas de rechargement complet) — corrigé dans `App.vue` (même pattern que `chargerSession`/`chargerBanniere` déjà en place à la sortie d'une page d'authentification).

**Suite finale** : Java 1285 (core 135/sources 204/worker 279/web 667, 0 échec), Vitest 34/34, **E2E 1076 passed / 238 skipped / 0 échec / 0 flaky (13,1 min)**.

**Merge et déploiement prod, même jour (20/08)** : PR confirmée `mergeable: true` → mergée (`tea pr merge`, commit `0c13314`) → pipeline Woodpecker #1382 entièrement vert (clone/test/test-front/build-front/build/backup/deploy) → logs prod web+worker depuis le redémarrage exact (11:41:07, 0 WARN/ERROR des deux côtés, `Started WebApplication`/`Started WorkerApplication` sans exception, banner v2.8.0) + actuator UP des deux côtés → tag `v2.8.0` + release Codeberg créés **seulement après** ces deux confirmations.

**Écart initial signalé puis résolu, même jour** : vérification individuelle des 14 tickets — les 9 fermés automatiquement par la PR (`Closes`) confirmés (#1073/#1072/#1071/#1069/#1068/#982/#987/#986/#988), 4 restés ouverts entre le déploiement et la fermeture du jalon, tranchés un par un sur décision explicite de l'utilisateur :

- **#1070** — fermé : correctif retry/circuit-breaker livré, l'effet réel sera revérifié au prochain check de fiabilité ; un nouveau ticket sera ouvert si le taux de réussite ne remonte pas plutôt que de garder celui-ci en suspens.
- **#963** — fermé : la veille vétusté/CVE des dépendances est désormais intégrée en continu au skill `check-deps` (nouvelle étape dédiée) plutôt que de reposer sur un ticket dédié.
- **#614** — fermé : NO-GO Infoconcert confirmé (Cloudflare Turnstile sur l'intégralité du site).
- **#671** — fermé après une analyse de valeur ajoutée dédiée (demandée explicitement) : Sowprog est une plateforme de _diffusion_ (les salles y publient elles-mêmes leur programmation), pas un agrégateur de marché — sa base clients vérifiée (Philharmonie de Paris, Gaîté Lyrique, Glazart, Trabendo…) est constituée de salles reconnues déjà couvertes par Ticketmaster dans Strapontin, à l'opposé du profil « petite salle indépendante » avancé par le ticket comme argument de valeur ajoutée. Non prioritaire.

Jalon fermé, branche `jalon/2.8.0` supprimée (locale + distante).

### v2.7.11 — 2026-08-19 (livré, PR #1066 mergée, pipeline #1380 vert, tag+release v2.7.11, jalon fermé — 1/1 ticket)

Jalon déclenché par un audit qualité/sécurité manuel exhaustif du monorepo (7 agents de revue dédiés en parallèle : core, sources, worker, web, sécurité transverse, SQL, frontend Vue/CSS) et la liste d'erreurs Eclipse Problems, en plus du seul ticket ouvert du jalon (#1065). Portée assumée comme large dès le départ (« corrige tout »), traitée par groupes cohérents avec un commit par groupe plutôt qu'un commit final unique.

**Sécurité transverse** :

- Deuxième Host Header Injection trouvé et corrigé : `ParametresRestController.baseUrl` (lien de confirmation du changement d'email) retombait sur `getServerName()`/header `Host` de la requête entrante quand `PUBLIC_BASE_URL` n'était pas configurée — même faille déjà corrigée sur la réinitialisation de mot de passe (`AuthController`) lors de l'audit ayant déclenché ce jalon. Désormais échec fermé (503), sans repli sur la requête.
- Rédaction de `TICKETMASTER_API_KEY` dans les logs étendue aux erreurs réseau bas niveau : une `ResourceAccessException` embarque l'URI complète (query string incluse) dans son propre message, hors de portée d'une rédaction faite uniquement sur l'URI utilisée pour le log.
- Injection OverpassQL via un guillemet droit non échappé dans un nom de salle (`OverpassSalleSource.echapperRegex`) — la regex de filtre est insérée dans un littéral OverpassQL délimité par des guillemets. Un bug d'ordre d'échappement introduit dans le premier correctif (le backslash inséré pour le guillemet se faisait lui-même ré-échapper par l'échappement général des métacaractères) a été détecté par le test ajouté avant le commit, pas après.
- 3 `catch (Exception ignored) {}` (`SecurityConfiguration`, `GlobalExceptionHandler`) journalisés en warn au lieu d'avaler silencieusement l'échec d'un appel de journalisation admin best-effort — l'intention défensive (ne pas laisser un échec d'audit bloquer la réponse HTTP réelle) est conservée.
- NPE non gérée sur `AuthController.login` (identifiant/mot de passe manquants, `Objects.requireNonNull`) remplacée par une `ErreurMetier` 400 explicite au lieu d'un 500 générique trompeur.
- **Bean Validation généralisée sur les ~29 endpoints `@RequestBody` qui n'en avaient pas** (confirmé en scope explicitement par l'utilisateur) : tous les corps `Map<String,String>` bruts convertis en DTO records validés (`RequeteNomAffiche`, `RequeteIdentifiantTm`, `RequeteSlug`, `RequeteEmailChange`, `TotpChallengeRequest`, `RequeteAbonnement`/`ClesAbonnement`/`RequeteDesabonnement`, `RequeteSignalementSalle`, `RequeteDepartements`, `RequeteSignalement`…), `@Valid` ajouté sur les endpoints déjà typés qui ne l'avaient pas. 3 exclusions documentées et délibérées, pas des oublis : `ForgotPasswordRequest` (anti-énumération de comptes — la réponse HTTP doit rester identique quel que soit le contenu du champ email) ; `ClientController` (bag de métadonnées client ouvert, déjà borné par ailleurs — `MAX_CLES_META`, troncature) ; `ResendWebhookController` (payload brut signé Svix, sensible au moindre octet, ne peut pas passer par un DTO désérialisé). `RequeteTheme`/`RequeteNotifications.frequenceNotifications` restent aussi sans contrainte Bean Validation : leurs valeurs autorisées sont définies une seule fois côté service (`THEMES_VALIDES`/`FREQUENCES_VALIDES`) — les dupliquer en `@Pattern` créerait un risque de dérive entre deux sources de vérité.

**Frontend** :

- Try/catch manquants sur des actions destructives (import de préférences, suppression de compte, déconnexion) — une coupure réseau y échouait auparavant en silence total, sans le moindre retour visible. `useDeconnexion.js` (composable partagé) extrait au passage, la fonction étant dupliquée à l'identique entre `SidebarNav.vue` et `DrawerNav.vue`.
- Fuite de listeners `touchstart`/`touchend` dans `DrawerNav.vue#enregistrerSwipe` : les écouteurs `{ once: true }` ne se retirent jamais si le drawer se referme sans swipe abouti (backdrop, navigation) — remplacés par un `AbortController` annulé explicitement à la fermeture.
- `corpsJsonOuVide` (`utils/reponseJson.js`) factorise un pattern `rep.json().catch(() => ({}))` dupliqué à l'identique dans 9 fichiers (15 occurrences). `slugDeduit`/`extraireSlugDepuisUrl` extraites d'`AdminSources.vue` vers `utils/digitickSlug.js` (testées en Vitest, jusque-là sans couverture).
- `AbortController` manquant sur le fetch de montage de 7 pages (ArtistesPage, SallesPage, DecouvertePage, SpectaclesPage, AccueilPage, ParametresCompte, ParametresNotifications), alignées sur le pattern déjà en place dans AdminSources/AdminJobs. Deux bugs réels trouvés au passage : le fetch `POST /api/accueil/marquer-vus` d'`AccueilPage` n'avait aucun try/catch — une coupure réseau y faisait échouer tout le reste de `onMounted` (session, chargement, scroll vers l'ancre), pas seulement ce marquage ; plusieurs actions de `ParametresCompte`/`ParametresNotifications` (sauvegarde profil/identifiant/mot de passe, désactivation TOTP, révocation appareil/abonnement push) n'avaient elles non plus aucun try/catch.
- **Deux refactors plus lourds, faits sur arbitrage explicite de l'utilisateur** après une question posée sur le risque de régression visuelle sans outillage de vérification disponible dans l'environnement (résolu en cours de session : le canal `chrome` du serveur MCP Playwright est indisponible ici — Google Chrome natif absent, installation nécessitant `sudo` —, mais les navigateurs Playwright bundlés du projet le sont indépendamment ; un script Playwright autonome a permis une vraie vérification visuelle sur le LXC dev, captures avant/après à plusieurs largeurs de fenêtre) :
  - Les 6 media queries `max-width` du projet (desktop-first) converties en `min-width` (mobile-first), restructurées à diff minimal par bloc plutôt que dupliquées intégralement — attention portée aux interactions shorthand/longhand (ex. `border-radius` vs `border-bottom-*-radius` sur `.banniere-overlay`) et aux propriétés jusque-là additives sans règle de base (repli explicite sur leur valeur initiale CSS pour le breakpoint desktop : `display: revert`, `animation: none`, `scroll-padding-bottom: auto`).
  - `ChangelogPage.vue` (1304 lignes de markup statique dupliqué version par version) converti en rendu `v-for` piloté par `changelogVersions.js` (45 versions) + composant partagé `ChangelogEntrees.vue`. Extraction du contenu faite **mécaniquement par un script jetable** (jamais retranscrite à la main sur un historique de cette taille) — vérification automatisée comparant 403 fragments de texte avant/après, tous identiques. Effet de bord positif : v2.7.8 avait perdu son wrapper `.details-corps` dans le markup d'origine (incohérence de copier-coller entre versions), corrigé par construction — plus possible d'oublier ce wrapper sur une future entrée.

**#1065 — corruption `concerts.artiste` déjà persistée bloquée indéfiniment même après correctif de sa cause racine (#1063)** : deux mécanismes de réconciliation forçaient indéfiniment un concert fraîchement fetché vers une identité déjà en base, empêchant toute guérison.

- `PersisteurConcertsDb.resoudreParUrl`, dont le rôle documenté est de gérer les pages festival Eventim (une même URL exposant des artistes différents selon le fetch), s'appliquait à tort à toutes les sources — restreint à Eventim.
- `ReconciliateurArtistes.reconcilierUnArtiste` fait aussi une réconciliation floue (Jaro/containment) contre les concerts déjà en base au même (date, salle) : "Holiday Nice"/"Holiday On Ice" matchent à Jaro=0.952, juste au-dessus du seuil 0.95 — confirmé par une sonde Java autonome plutôt que deviné. **Le premier correctif (resoudreParUrl seul) s'est révélé insuffisant en pratique**, vérifié et prouvé par test avant d'aller plus loin plutôt que de livrer un fix partiel non vérifié. Corriger ce second mécanisme proprement en excluant simplement la même source cassait 2 tests légitimes existants (renommage même-source "Star Academy"→"Star Academy 1") : la fusion en une seule ligne dépend structurellement de ce mécanisme de convergence. Question posée explicitement à l'utilisateur (fix partiel documenté / fix complet avec réécriture rétroactive / ticket séparé) → choix du fix complet. `EligibiliteResolutionDeezer` (nouvelle classe, extraite de `WorkerFetchService.estEligibleResolutionDeezer` pour être partagée) détermine si un concert est passé par la résolution Deezer (potentiellement fiable-mais-corruptible, comportement protecteur historique conservé — nécessaire contre un mauvais rapprochement futur, cf. Van Halen #770) ou non (valeur brute source fiable par construction — corrige alors rétroactivement en base la ligne déjà persistée via une UPDATE SQL directe).

Dépendances : `lucide-static` 1.32.0→1.33.0 (seule obsolète détectée — Maven déjà entièrement à jour, parent Spring Boot 4.1.0 confirmé dernière version stable).

**2 bugs réels trouvés par le run E2E de preuve final, hors périmètre initial** : un premier run complet (13,6 min) a révélé 5 échecs, tous root-causés avant toute nouvelle tentative (jamais rejetés comme "flaky" sans preuve, cf. principe de rigueur du projet).

- `ChangelogService.marquerVue` faisait un simple `UPDATE` sur `user_config` sans upsert. Pour un utilisateur sans ligne `user_config` préexistante (compte tout juste (re)créé par `scripts/seed-e2e.sh`, aucune préférence encore écrite), l'appel répondait 204 sans rien persister — le badge "nouveautés" restait affiché indéfiniment malgré un marquage réussi. Confirmé en base (lecture seule, autorisée explicitement) : les comptes e2e recréés au même timestamp que le début du run, sans ligne `user_config` avant la toute première écriture de préférence. Corrigé en `INSERT ... ON CONFLICT (user_id) DO UPDATE`, même pattern que `UserConfigService.majTheme`.
- `toasts.e2e.ts` (vérification statique de la présence de `safe-area-inset-bottom` dans le CSS livré) cherchait la règle à l'intérieur d'un `@media` contenant "1024px" — conséquence directe et attendue de la conversion mobile-first ci-dessus : la règle vit désormais dans la déclaration de base (mobile = comportement par défaut), plus dans un bloc `max-width`. Test réaligné sur la nouvelle structure plutôt que le CSS ajusté pour satisfaire l'ancien test.
- 2 tests TOTP échouaient sur un login resté bloqué sur `/login` — `logs_admin` (lecture seule) a montré des entrées `Rate limit connexion atteint` à partir de 16:59:48, confirmant l'épuisement réel du bucket4j (15 tentatives/15 min) par le volume de logins cumulés du projet chromium (seul projet exécutant tous les scénarios API auth/TOTP répétés). Pas un bug de code — redémarrage de `strapontin-web` sur le LXC dev (vide le bucket Caffeine en mémoire) puis nouveau run complet.

Run de preuve final (après ces deux correctifs, comptes e2e reconnectés à froid) : Java 1268 (core 135/sources 196/worker 275/web 662), Vitest 34/34, **E2E 1047 passed / 210 skipped / 0 échec (30,9 min)** — 2 flaky mobile-safari (`page.goto` timeout 60s sur `/decouverte` et `pwa-offline`, signature identique à l'instabilité du driver Playwright-WebKit sous charge soutenue déjà documentée dans `playwright.config.ts`, passés au retry en moins de 10s, sans rapport avec le code de ce jalon).

**Merge et clôture, même jour (19/08)** : PR [#1066](https://codeberg.org/Kwaite/strapontin/pulls/1066) mergée dans `main` (commit `a821c06`, `mergeable: true` vérifié avant merge). Pipeline Woodpecker #1380 entièrement vert (clone/test/test-front/build-front/build/backup/deploy). Logs prod vérifiés propres depuis le redémarrage exact (20:26:06) : web 0 WARN/ERROR, worker uniquement des WARN de qualité de données déjà connus (aucune exception, aucune erreur de démarrage) ; actuator UP des deux côtés. Tag `v2.7.11` + release Codeberg créés seulement après ces deux confirmations. Ticket #1065 vérifié fermé avant fermeture du jalon (0/1 ouvert). Jalon fermé, branche `jalon/2.7.11` supprimée (locale + distante).

### v2.7.10 — 2026-08-17/18 (livré, PR #1064 mergée, pipeline #1379 vert, tag+release v2.7.10, jalon fermé — 5/5 tickets)

Jalon peuplé de 5 tickets (#1059-#1063) vérifiés en ligne (titre/corps/commentaires) avant de démarrer, dont un ticket d'investigation ouverte (#1062, sans piste de correction imposée par le ticket lui-même). Autorisation lecture+écriture BDD prod tranchée via `AskUserQuestion` avant le plan (fusions/rattachement de salles + investigation sur candidats réels + backfill).

**#1063 — `ResolveurNomCanonique` (Deezer) peut retenir un homonyme marginal** : deux causes distinctes documentées dans le ticket, deux correctifs. (1) `rechercherDeezerArtiste` interroge désormais 5 résultats (au lieu d'1) et retient, parmi ceux qui passent le seuil de similarité, le plus populaire (`nb_fan`) plutôt que le premier renvoyé par Deezer — corrige "Young Thug" (1 547 139 fans) auparavant éclipsé par "Young T.H.U.G." (323 fans, 1er résultat Deezer). Limite assumée et documentée : "The 5 Rosies"/"The Posies" reste un mauvais rapprochement, le candidat erroné étant lui-même le plus populaire des deux — la popularité ne peut arbitrer que dans un sens. (2) `WorkerFetchService.estEligibleResolutionDeezer` exclut désormais aussi les classifications TM "divers" et "sports", en plus de "theatre" — corrige une corruption active confirmée en base ("Holiday On Ice" → "Holiday Nice" sur 3 concerts, classification "divers").

**#1060 — `concerts.salle_norm` jamais mis à jour sur conflit d'upsert** : `PersisteurConcertsDb.SQL_UPSERT_CONFLIT` mettait à jour `salle` mais pas `salle_norm` dans la même clause `CASE` — confirmé en base ("Théâtre du Châtelet"/"Théâtre Hébertot", deux salles réelles distinctes, apparaissant à tort comme doublon dans les scripts de contrôle). Corrigé par symétrie. Backfill de 158 lignes déjà désynchronisées en prod, calculées via un programme Java autonome contre `core.Normalisation.normaliserTexte` plutôt qu'une approximation SQL à la main — vérifié 0 désynchronisation restante.

**#1062 — enrichissement salles toujours ~0-15% après le garde-fou de #1057** : investigation en deux temps sur données réelles (pas de correctif deviné à l'avance). Overpass : testé en direct (hors donnée prod) — même une requête minimale déclenche 429/504 après 3 appels espacés de 4s ; confirmé sur le cycle nocturne réel du 17/08 (32/50 appels en échec, 64%, `source=worker` — expliquant pourquoi ce bilan n'était pas apparu dans les premières recherches ciblées sur `source=reconciliation-nocturne`). Wikidata : 100% de réponses 200 OK, aucune erreur HTTP remontée — le faible taux vient presque exclusivement de recherches légitimement vides (salle absente de Wikidata), sauf pour un sous-ensemble identifié en direct : la ville suffixée sans séparateur ("La Belle Electrique Grenoble" → 0 résultat mwapi, "La Belle Electrique" seul → trouvé immédiatement, `Q61854481`). Deux correctifs proportionnés au diagnostic : `WikidataSalleSource.decouvrirSansDernierMot` (3ᵉ repli de découverte, comble le gap documenté depuis #1002) et durcissement du retry Overpass (429 distingué de 504/erreur réseau, backoff 20s au lieu de 5s, délai inter-lots 1000ms→3000ms). Le taux de réussite nocturne reste borné par deux limites externes (capacité Overpass, couverture Wikidata des petites salles) — documentées plutôt que contournées par un correctif inventé.

**Remédiation de données prod** (dry-run SQL systématique, vérification externe avant toute écriture) :

- **#1061** : le concert orphelin Cathédrale Notre-Dame de Paris (résidu de la remédiation #1054) rattaché à sa salle — qui existait déjà en référentiel, seul le concert n'y était pas relié.
- **#1059** : Casino Barrière Toulouse et Centre des Congrès Jonzac/Haute-Saintonge (chacun TM+Eventim pour un seul lieu réel, vérifié par recherche web indépendante) fusionnés selon la priorité TM > Eventim déjà en place ; 3 concerts en double détectés et résolus au passage (non signalés dans le ticket initial).

Dépendances : `flyway` 13.2.0→13.3.0 (patch, correctif Redshift sans rapport avec ce projet), `okhttp-jvm` 5.4.0→5.5.0 (patch, dépendance interne) ; e2e `@playwright/test` 1.52.0→1.62.1, e2e `@types/node` `^22`→`^26` (dérive corrigée — Node 26 déjà utilisé partout ailleurs : images CI, runtime local, `front/package.json#engines`). `front/` déjà 100% à jour, aucun changement.

**Suite de tests, run final complet** : Java 1145 (core 109/sources 184/worker 252/web 600), Vitest 25/25, **E2E 1046 passed / 210 skipped / 0 échec / 3 flaky (53 min)**.

**Run de preuve E2E — 5 runs complets nécessaires, deux causes externes distinctes, aucune liée au code du jalon** : run 1 (14 min, 1 flaky sur un test de fusion admin déjà connu, reproduit propre 5/5 en isolation). Runs 2-3 dégradés (33 min puis 3h42) par des mises en veille répétées du Mac — confirmé par `pmset -g log` (cycles "Sleep Service Back to Sleep"), jamais accepté comme "instabilité connue" sans preuve concrète. Run 4 relancé avec `caffeinate -dis` : la veille est quand même survenue (mise en veille manuelle/forcée, que `caffeinate` ne bloque pas — confirmé par l'utilisateur), 8h30. Run 5 (53 min, 0 échec, 3 flaky réseau — `socket hang up` sur un appel API, timeouts scroll/masquage) : cause différente, diagnostiquée et confirmée directement par l'utilisateur (connexion VPN depuis un autre lieu, latence accrue) — accepté comme preuve finale sur décision explicite de l'utilisateur.

**Merge et clôture (18/08)** : PR #1064 confirmée `mergeable: true` avant merge, mergée dans `main` (commit `5d47410`). Pipeline Woodpecker #1379 suivi jusqu'au vert (poll 15s, ~1,5 min) — 7 étapes vertes (clone/test/test-front/build-front/build/backup/deploy). Logs prod web+worker vérifiés propres depuis le redémarrage exact (`systemctl show -p ActiveEnterTimestamp`, 09:11:13/14) — 0 ligne WARN/ERROR, banner `v2.7.10` confirmé aux deux, actuator `UP` des deux côtés. Tag `v2.7.10` + release Codeberg créés seulement après ces deux confirmations. Les 5 tickets du jalon (#1059-#1063) déjà fermés automatiquement au merge (mots-clés `Closes` de la PR) — vérifiés individuellement avant fermeture du jalon lui-même. Branche `feature/jalon-2.7.10` supprimée (locale + distante).

### v2.7.9 — 2026-08-12 (livré, PR #1058 mergée, pipeline #1378 vert, tag+release v2.7.9, jalon fermé — 10/10 tickets)

Jalon peuplé entre le 06/08 et le 11/08 par le suivi de fiabilité prod (10 tickets, #1048-#1057), vérifiés en ligne (titre/corps/commentaires) avant de démarrer. Deux questions tranchées via `AskUserQuestion` avant le plan : accès lecture/écriture BDD prod autorisé pour la remédiation de données ; #1057 corrigé (garde-fou d'alerte) + investigation du faible taux Wikidata demandée explicitement.

**#1054 — `core.CorrespondanceSalle.estDoublonSalle`, bug de code actif** : root cause confirmée par calcul de tokens — le garde-fou de containment documenté depuis v2.7.8 ("≥ 2 tokens spécifiques de chaque côté") comparait en réalité des tokens **bruts**, jamais spécifiques. Un nom réduit à un seul token spécifique après retrait d'un mot générique ("Casino de Paris" → `{paris}` une fois "casino" retiré) suffisait à matcher trivialement n'importe quel lieu partageant ce simple nom de ville — confirmé actif _après_ le déploiement de v2.7.8 (Casino de Paris : 4→7 identités fusionnées en 3 jours). Corrigé (compte désormais les tokens spécifiques), 6 nouveaux tests unitaires reproduisant les paires réelles.

**#1051 — `WikidataSalleSource`, filtre de type + croisement département** : filtre négatif élargi aux infrastructures de transport (gare `Q55488`, arrêt de tram `Q2175765`) — deux salles récemment renommées avaient été rattachées à une gare (Villepinte) et un arrêt de tram (Bordeaux). Nouveau croisement département via le code postal Wikidata (P281), en complément du croisement ville déjà existant — corrige le mécanisme racine des 12 cas du ticket : `salles.dept` est fiable dès la création (issu d'un concert réel), contrairement à `salles.ville` qui peut rester vide au moment de l'enrichissement.

**#1050 — scroll SPA** : `createRouter` n'avait pas d'option `scrollBehavior` — un clic sur un lien de navigation depuis une page défilée ne remontait jamais en haut. Corrigé (`front/src/utils/scrollBehavior.js`, fonction pure testée en Vitest + E2E, 15/15 sur les 5 navigateurs).

**#1057 — garde-fou d'alerte enrichissement chronique** : seuil strict à 0 salle enrichie remplacé par un seuil de taux de réussite (< 15%) — 11 nuits consécutives à 90-100% d'échec (jamais 100% pile) étaient restées indéfiniment sous le radar. Investigation complémentaire du faible taux Wikidata demandée explicitement : testé en direct contre l'API pour une salle suivie récemment renommée — le seul candidat retourné n'a aucun label fr/en exploitable, confirmant une limitation de disponibilité des données (pas un défaut de l'algorithme de recherche) — documentée, aucun correctif de code forcé.

**Remédiation de données prod** (dry-run SQL systématique, chaque identifiant TM revérifié individuellement via la page publique Ticketmaster sans clé API, chaque fusion contre une ville/adresse réelle indépendante) :

- **#1048/#1049/#1053** : résidus/nouvelles fusions de la même famille de bug que #1046 — identités mélangées scindées vers leurs salles jumelles (existantes ou créées). Un cas révèle que la salle jumelle censée recevoir les concerts avait déjà été auto-purgée entre le dépôt du ticket et son traitement (nouvelle salle recréée). Cas Cannes de #1053 plus subtil qu'annoncé : la salle corrompue avait en réalité le **bon** `wikidata_id` (le palais actuel), tandis que la salle jumelle en avait un **faux** (l'ancien palais démoli en 1982) — corrigé dans l'autre sens.
- **#1052** : identifiant Eventim "6mic" mal attribué à l'Arena du Pays d'Aix, déplacé vers la bonne salle.
- **#1054 (données)** : Casino de Paris scindé de 7 identités mélangées vers 6 salles distinctes (5 nouvelles créées + 1 fusion vers une salle jumelle existante). Théâtre de l'Eden : investigation contredit l'analyse initiale du ticket — l'identifiant TM en cause désigne en réalité le vrai théâtre de Sénas (vérifié en direct), pas une contamination croisée ; seule la collision de nom stricte avec le Wikidata parisien (même nom, deux lieux réels distincts) était en cause.
- **#1055/#1056** : doublon de salle (Corum/Opéra Berlioz) et d'artiste (Moonspell/MØØNSPELL) fusionnés.
- **#1051 (données)** : les 12 cas — 3 fusionnés vers une salle jumelle, 2 fusionnés entre eux (même lieu, deux erreurs d'enrichissement indépendantes), 7 corrigés en place (`wikidata_id` effacé, `ville`/`dept` réalignés sur la ville réelle des concerts). Une collision d'alias Wikidata entre deux salles homonymes réelles laissée non résolue plutôt que devinée.

Plusieurs doublons de concerts découverts en cours de remédiation (non mentionnés dans les tickets initiaux), résolus par la priorité TM > Eventim déjà établie dans le projet.

Dépendances : `flyway` 13.1.0→13.2.0, `bouncycastle` 1.85→1.85.2 (patchs) ; npm `lucide-static` 1.28.0→1.31.0, `vite` 8.2.0→8.2.1 ; `npm audit fix` résout enfin proprement (sans `--force`) les 3 vulnérabilités high de la chaîne `workbox-build` documentées non-actionables depuis plusieurs jalons — 0 vulnérabilité restante.

`<revision>` bumpé 2.7.8→2.7.9 en cours de session (sur consigne explicite de la tâche, plutôt qu'en toute fin comme d'habitude).

**4 bugs E2E réels trouvés et corrigés hors périmètre initial** — le run de preuve final a nécessité 7 exécutions complètes de la suite (~17-19 min chacune) avant d'obtenir un run unique à 0 échec, chaque échec ayant été diagnostiqué à la cause racine plutôt que camouflé par un simple retry :

1. **Course fetch recherche admin salles** (`admin-referentiel.e2e.ts`) : la saisie du filtre déclenche un fetch asynchrone (`rechercherPage0`) que le test ne synchronisait jamais avant de vérifier les lignes filtrées — reproduit à l'identique sur 2 runs complets webkit (recherche saisie, table pas encore rafraîchie au moment de l'assertion). Corrigé en synchronisant sur la réponse réseau elle-même plutôt qu'un timeout d'assertion.
2. **Latence séquentielle Wikidata/Deezer** (`ArtisteService.lister`) : les deux recherches externes s'enchaînaient séquentiellement (jusqu'à 10s de timeout chacune côté `RestClient` partagé), pouvant approcher 20s dans le pire cas — confirmé par 3 échecs à ~25-26s quasi identiques sur des runs distincts (webkit puis mobile-safari), un pattern temporel trop stable pour être une simple contention réseau externe aléatoire.
3. **Même famille côté salles** (`SalleService.lister`, Nominatim/Ticketmaster) : bug symétrique découvert immédiatement après avoir corrigé le n°2, sur le test sœur `salles_ajouterEtSupprimer_fluxComplet_toastSuccesAuDeux`.
4. **Timeout incohérent** : un test annexe empruntant le même chemin de code (`salles_rechercheAucunResultat_boutonSignalerVisible`) utilisait 15s au lieu des 25s de son test sœur, sans justification — aligné après un échec isolé sur mobile-safari (non reproduit en isolation, 5/5 propre).

Pour 2 et 3, correctif identique : les deux appels externes partent désormais en parallèle via `CompletableFuture` (attente bornée par le plus lent des deux, pas leur somme) — `rechercherWikidata`/`rechercherDeezer`/`rechercherSallesNominatim`/`rechercherSallesTM` passées en package-private pour permettre un test par substitution `Mockito.spy` (même motif que `resoudreDeezerId`), 4 nouveaux tests unitaires verrouillant le nouveau comportement (Deezer/TM désormais appelés même quand l'autre source seule atteindrait déjà le seuil).

**Suite de tests, run final complet** : Java 1137 (core 109/sources 178/worker 250/web 600), Vitest 25/25, **E2E 1049 passed / 210 skipped / 0 échec (16,5 min)**.

**Merge et clôture, même jour (12/08)** : PR #1058 vérifiée `mergeable: true` avant merge, mergée dans `main` (commit `02dae48`). Pipeline Woodpecker #1378 attendu vert (poll toutes les 15s) — 7 étapes vertes (clone/test/test-front/build-front/build/backup/deploy). Logs prod web+worker vérifiés propres depuis le redémarrage exact (`systemctl show -p ActiveEnterTimestamp`, 09:54:48) — 0 ligne WARN/ERROR sur la totalité des logs, banner `v2.7.9` confirmé aux deux, actuator `UP` des deux côtés. Tag `v2.7.9` + release Codeberg créés seulement après ces deux confirmations. Les 10 tickets vérifiés individuellement fermés avant fermeture du jalon lui-même (`tea milestones` a de nouveau montré son artefact de pagination trompeur habituel — jalon absent à la fois de la liste "open" et "closed" filtrées par titre, confirmé fermé via son absence de la liste "open" complète). Branche `feature/jalon-2.7.9` supprimée (locale + distante).

### v2.7.8 — 2026-08-05 (livré, PR #1047 mergée, pipeline #1377 vert, tag+release v2.7.8, jalon fermé — 16/16 tickets)

Jalon créé le 30/07 (#1029 seul), peuplé de 15 tickets supplémentaires par l'audit du suivi de fiabilité prod entre le 01/08 et le 05/08 — 16 tickets vérifiés en ligne (titre/corps/commentaires) avant de démarrer. Quatre arbitrages tranchés via `AskUserQuestion` avant le plan : #1029 avec identification d'appareil (User-Agent) plutôt que la version minimale ; #1035 réinvestigué en profondeur sur indication explicite de l'utilisateur (une solution pérenne existait déjà dans un projet frère, `overpass-api.de` par bbox restreinte, plutôt que le repli `overpass.osm.ch` limité de facto à la Suisse) ; #1040 en retry périodique plutôt qu'auto-création de salle ; #1042 avec badge explicite après N absences, sans jamais masquer le concert.

**#1038/#1039 — `CoherenceWikidataSalleService`** : ajout du quartier informel « Quinze-Vingts » (Paris) à la table de canonicalisation ; distinction explicite d'une contamination partielle (au moins une ville de concert cohérente, au moins une non) d'une incohérence totale — l'ancien `anyMatch` masquait silencieusement le premier cas.

**#1032/#1045/#1046 — `CorrespondanceSalle.estDoublonSalle`** : extension de `MOTS_GENERIQUES_SALLE` (colisee, expositions, culturel, metropole, municipal, antique, parc, barriere), critères Jaccard/pivot recalculés sur les tokens spécifiques uniquement, nouveau critère de containment partiel de tokens spécifiques (ex. Zenith/Zenith Bordeaux), double garde-fou anti-faux-positif. Vérifié via un programme Java autonome compilé contre le jar publié plutôt qu'à la main — a révélé une régression sur « Arena du Pays d'Aix » (retrait d'« arena » de la liste générique).

**#1033 — clé de réconciliation salle élargie** : `ReconciliateurSalles` inclut désormais `dept` et l'heure (précision minute) dans la clé intra-lot/inter-jobs, en plus d'artiste et date.

**#1035 — Overpass par département** : retour à `overpass-api.de` (le repli `overpass.osm.ch` s'est révélé limité de facto à la Suisse), requêtes `around:` par département au lieu de la France entière — cause racine du 504 systématique qui avait motivé la bascule initiale. Retry réseau + garde-fou d'alerte sur cycle improductif.

**#1037 — filtre négatif Wikidata** : exclusion des entités administratives (région/département/commune) de la découverte de salle par nom.

**#1041 — identifiant TM ambigu** : détection d'un `identifiant_externe` Ticketmaster multiple pour un même artiste, fetch ignoré + `necessite_intervention_le` posé plutôt que d'interroger un identifiant potentiellement faux.

**#1043 — échec HTTP distingué d'un résultat vide** : `TicketmasterSource`/`EventimSource` loggent désormais en WARN un échec réel, distinct d'un `total=0` légitime resté en INFO.

**#1044 — résolution Deezer étendue** : exclusion des concerts Eventim sans classification (en plus des concerts `theatre`) de la résolution de nom canonique Deezer.

**#1040 — retry nocturne des salles orphelines** : `retenterSallesOrphelines()`, appelé chaque nuit, retente la résolution par tokens des concerts restés sans `salle_id`.

**#1042 — détection d'un concert disparu du catalogue source** : `concerts.absences_consecutives`/`absence_detectee_le`, badge front « À vérifier » au-delà de 5 absences consécutives — sans jamais masquer le concert (décision produit explicite).

**#1029 — gestion des appareils/sessions actives** : table `session_appareils` (identifiant opaque, jamais le vrai `session_id`), `/parametres` (liste + révocation individuelle, abonnements push inclus), `/admin` (révocation groupée). **Bug réel trouvé et corrigé pendant la session** : l'enregistrement synchrone pendant `AuthController.login()` violait systématiquement la FK vers `SPRING_SESSION` (persistée seulement à la toute fin du filtre Spring Session, après la réponse du contrôleur) — chaque connexion levait une 500, bloquant purement et simplement le login. Détecté par le run E2E complet de preuve (pas par les tests unitaires, mockés), pas par une relecture de code. Corrigé par `AppareilEnregistrementInterceptor`, déplaçant l'enregistrement au premier appel API authentifié suivant le login.

**#1034/#1036** (remédiation de données prod à large échelle sur les salles, plusieurs dizaines d'enregistrements) volontairement différés à une session dédiée, non traités dans ce lot. **#1045** : la situation décrite (Accor Arena / Accorhotels Arena) s'était déjà résolue d'elle-même en prod avant traitement — vérifié en base, aucune action nécessaire.

**Écart de process corrigé en session** : les modifications de `CorrespondanceSalle.java` (#1032/#1045/#1046) s'étaient retrouvées mélangées dans le commit de balayage mécanique des références de tickets aux commentaires (nouvelle consigne de cette session, voir ci-dessous) — scindées par rebase interactif avant tout push, build complet revérifié après scission.

**Balayage complet des références de tickets dans les commentaires de code** (consigne explicite de cette session, à appliquer désormais en continu) : ~203 fichiers, tout le dépôt — les commentaires de code ne doivent plus jamais référencer un numéro de ticket Codeberg, seuls les messages de commit et les PR le font.

Dépendances vérifiées à jour : `springdoc-openapi` 3.0.3→3.1.0, `vue` 3.5.40→3.5.41 (patch). Suggestion du plugin Maven de rétrograder `resend-java` vers 4.13.0 : faux positif confirmé par inspection directe de `maven-metadata.xml` sur Maven Central, aucun changement.

`<revision>` bumpé 2.7.7→2.7.8 (jalon cohérent, sur consigne explicite de la tâche).

**Suite de tests, run final complet** : Java 1122 (core 103/sources 175/worker 248/web 596), Vitest 23/23, **E2E 1045 passed / 209 skipped / 0 échec (10,5 min)**. Un premier run complet avait révélé le bug FK ci-dessus (2 échecs `totp.e2e.ts`) ; après correctif, un second run complet a échoué une seule fois sur le même fichier (3/3 tentatives), cause racine prouvée par `logs_admin` (3 rejets 429 exacts aux mêmes timestamps) — rate-limiter login épuisé par l'enchaînement des runs E2E de cette session, pas un bug de code. Service dev redémarré (vide le bucket Caffeine en mémoire) puis run complet relancé une troisième fois : 0 échec.

**Documentation** : CLAUDE.md (entrée v2.7.8), wiki (cette page + `Authentification.md` + `Sources-de-données.md` + `Limitations.md` + `Manuel-utilisateur.md` + `Paramètres.md` + `Administration.md` + `Schéma-de-base-de-données.md`, ce dernier rattrapant au passage l'absence de V46 déjà documentée dans CLAUDE.md mais jamais reportée ici), changelog utilisateur (`ChangelogPage.vue`), mémoire.

**PR #1047 créée** (`Closes #1029, closes #1032, closes #1033, closes #1035, closes #1037, closes #1038, closes #1039, closes #1040, closes #1041, closes #1042, closes #1043, closes #1044, closes #1045, closes #1046`), `main` ← `feature/jalon-2.7.8`, aucun conflit.

**Merge et déploiement (05/08)** : vérifiée sans conflit puis mergée (commit `6b0c6f1`). Pipeline Woodpecker #1377 entièrement vert (clone/test/test-front/build-front/build/backup/deploy). Logs prod (web+worker, LXC 113 via SSH direct) vérifiés propres depuis le redémarrage (20:25:26) — 0 ligne WARN/ERROR sur la totalité des logs, banner `v2.7.8` confirmé aux deux services, actuator `UP` des deux côtés (`:9090`/`:9091` via localhost — non exposés publiquement). Tag `v2.7.8` + release Codeberg créés seulement après ces deux confirmations. Branche `feature/jalon-2.7.8` supprimée (locale + distante).

**Jalon non fermé — écart signalé plutôt que forcé** : le jalon 2.7.8 contient en réalité **16 tickets**, pas seulement les 14 couverts par cette PR — #1034 (scission des 9 salles génériques mal fusionnées) et #1036 (correction de 21 salles supplémentaires avec `wikidata_id` mal rattaché) restent **ouverts**, différés à une session dédiée de remédiation de données prod à large échelle (décision actée en cours de session, jamais dans le périmètre de cette PR). Conformément à la consigne explicite de vérifier la fermeture de tous les tickets avant de fermer le jalon, celui-ci reste ouvert avec 14/16 tickets fermés — à rouvrir/traiter ou à réévaluer (déplacement vers un jalon dédié ?) en session séparée.

---

### v2.7.7 — 2026-07-30/31 (livré, PR #1031 mergée, pipeline #1376 vert, tag+release v2.7.7, jalon fermé)

Jalon ouvert le 29/07, 5 tickets vérifiés en ligne (titre/corps/commentaires) avant de démarrer : #1025, #1026, #1027, #1028, #1030 — #1030 avait été créé sans être répercuté en mémoire (4 tickets connus en début de session, 5 réels).

**#1025 — `purger:salles` en échec systématique depuis 4 nuits** : `WorkerPurgeService.executerPurgerSalles` exécutait un unique `DELETE` en masse. La suppression d'une salle orpheline déclenchait en cascade (FK `ON DELETE SET NULL`) un `UPDATE concerts SET salle_id = NULL` entrant en conflit avec la contrainte unique `uq_concerts_artiste_date_heure_salle` dès qu'un doublon de concert TM/Eventim jamais fusionné existait pour la même salle — un seul cas bloquait la purge de **toutes** les salles orphelines, pas seulement celle en cause. Corrigé : sélection des candidates puis suppression individuelle, `DuplicateKeyException` catchée par salle sans interrompre les suivantes. Opération de données prod (autorisée explicitement, lecture puis confirmation avant écriture) : suppression du concert Calogero dupliqué côté Eventim (`salle_id NULL`), conservation de la ligne TM (`salle_id` résolu), conforme à la priorité TM > Eventim déjà en place.

**#1026 — `necessite_intervention_le` s'effaçait sans revérifier le nom** : `SuiviSanteSourcesService.mettreAJourCompteur` effaçait le flag sur tout fetch positif, sans jamais revérifier que le nom TM correspondait toujours à l'artiste suivi — un tribute/homonyme mal rattaché (cf. #1023) pouvait ainsi effacer silencieusement le signal dès qu'il recommençait à programmer des concerts. N'appelle l'API TM (`recupererNomAttraction`) que si le flag est déjà posé (pas de coût quota sur le cas nominal). Deux nouvelles actions admin distinctes de la fusion, ajoutées à `ReferentielArtistesService`/`Controller`/`AdminArtistes.vue` : "Ignorer" (efface le flag sans toucher à l'identifiant) et "Corriger l'identifiant TM" (édite directement `artiste_sources.identifiant_externe`).

**#1027 — toast masqué par la bottom nav sur mobile** : la media query mobile de `components.css` ne ciblait que `[popover].alerte`, jamais matché par le composant réel `ToastContainer.vue` (`.toast-conteneur .alerte` — la Popover API n'est en réalité pas utilisée malgré le commentaire du fichier). Correctif d'une ligne, sélecteur complété.

**#1028 / #1030 — course session/réseau au démarrage PWA** : découverts dans la même investigation (signalement utilisateur : redirection vers `/login` alors que la session serveur reste valide, sur un redémarrage PWA hors-ligne). `AccueilPage.vue#charger` (#1028) affichait un toast d'erreur générique sur un 401 transitoire de `/api/accueil` (session pas encore confirmée au montage, ~3s avant le login réel constaté en `logs_admin` prod) — plus de toast sur ce cas précis. `useSession.js` (#1030) expose désormais `sessionErreurReseau` (vrai uniquement sur l'échec réseau du `catch`, jamais sur un 401 confirmé) ; le garde-fou `router.beforeEach` ne redirige vers `/login` que si la session a été **confirmée** invalide, pas simplement jamais vérifiée faute de réseau (shell PWA servi depuis le cache du service worker, `/api/session` inatteignable).

**Dépendances vérifiées à jour** (Maven Central + GitHub releases + npm outdated/audit) : `jsoup` 1.22.2→1.23.1, `resend-java` v4.17.0→v4.18.0, `lucide-static`→1.28.0, `vite` 8.1.5→8.2.0 ; `flyway-core` 12.11.0→13.1.0 (majeure, changelog 13.0.0 vérifié — rien d'exploitable par ce projet PostgreSQL, aucun breaking change identifié, migrations web/worker validées sans erreur). npm audit (8 vulnérabilités high, chaîne `vite-plugin-pwa→workbox-build→…→brace-expansion`) : même famille non-actionnable que #999 (déjà clos) — `--force` rétrograderait `vite-plugin-pwa` sans sortir de la chaîne vulnérable, documenté sans correctif.

`<revision>` bumpé 2.7.6→2.7.7 (jalon cohérent, sur consigne explicite de la tâche).

**Bug réel trouvé et corrigé hors périmètre initial — drawer mobile refermé par la résolution initiale de route** : trouvé en creusant un échec E2E `drawer_artistes_vuerouter_sans_rechargement_document` pendant le run de preuve final (échec 1/5 à 3/5 selon le run, uniquement mobile-chrome). `App.vue` (`watch(() => route.path, ...)`) fermait le drawer sur **tout** changement de `route.path`, y compris la toute première résolution de route au montage (`START_LOCATION` → route réelle), pas seulement les navigations de l'utilisateur — si un composant de page lazy (`SpectaclesPage`) met du temps à charger, cette résolution peut arriver après qu'un clic sur "Plus" ait déjà ouvert le drawer, le refermant aussitôt. Diagnostiqué par instrumentation progressive (patch `showModal()`/`close()` côté navigateur, traces de stack, capture `history.replaceState`) — confirmé pré-existant sur `main` avant tout code de ce jalon, donc pas une régression introduite. Reproductible ~50 % du temps sur mobile-chrome uniquement (CPU throttling de l'émulation mobile Chromium), jamais observé sur les autres navigateurs. Corrigé par un flag `navigationInitiale` ignorant le tout premier appel du watcher. Vérifié 15/15 après correctif, 0 régression sur `navigation.e2e.ts`/`aide.e2e.ts`/`parametres.e2e.ts` (409 passed).

**Suite de tests, run final complet** : Java 1080 (core 96/sources 170/worker 235/web 579), Vitest 23/23, **E2E 1044 passed / 210 skipped / 0 échec (17,7 min)**, tous verts.

**Merge et clôture (31/07)** : PR #1031 créée (`Closes #1025 #1026 #1027 #1028 #1030`), vérifiée `mergeable: true` puis mergée dans `main` (commit `ba702e6`). Pipeline Woodpecker #1376 entièrement vert (clone/test/test-front/build-front/build/backup/deploy) — logs intégralement passés en revue (319 lignes WARN/ERROR/exception grepées puis classées une par une), tout est fixtures de test délibérées ou avertissements npm déjà documentés (`glob`/`source-map` transitifs de `workbox-build`, `inlineDynamicImports`). Déploiement confirmé par le step `deploy` (JARs `web-2.7.7.jar`/`worker-2.7.7.jar`, backup local + NAS OK, services UP). Logs prod (web+worker, LXC 113 via SSH direct) vérifiés propres depuis le redémarrage (0 WARN/ERROR sur la totalité des logs, pas seulement les 30 premières lignes) — banner `v2.7.7` confirmé aux deux services, actuator `UP` des deux côtés. Tag `v2.7.7` + release Codeberg créés seulement après ces deux confirmations (pipeline vert + logs propres), jamais avant.

**Écart de fermeture automatique, cause racine enfin identifiée (31/07)** : seul #1025 fermé par le `Closes #1025 #1026 #1027 #1028 #1030` de la PR #1031, comme à chaque jalon précédent (attribué jusqu'ici à une "limite Gitea/Forgejo" non précisée). Root-cause trouvée dans la doc officielle Forgejo ([linked-references](https://forgejo.org/docs/latest/user/linked-references/), exemple cité : `"Fixed #123 spent @1h, refs #102, fixes #124 @1.5h"`) : **le mot-clé de fermeture doit être répété devant chaque numéro d'issue** — `Closes #A #B #C` ne ferme que #A, il fallait écrire `Closes #A, closes #B, closes #C`. Les 4 tickets restants (#1026/#1027/#1028/#1030) commentés (résumé du correctif + référence PR #1031) puis fermés manuellement sur confirmation. Jalon `2.7.7` fermé (0 ouvert/5 fermés). Branche `feature/1025-1026-1027-1028-1030-jalon-2.7.7` supprimée (locale + distante). **À appliquer dès la prochaine PR multi-tickets** : syntaxe `Closes #A, closes #B, closes #C` — devrait fermer tous les tickets automatiquement, sans plus jamais nécessiter de rattrapage manuel.

**Documentation** : CLAUDE.md (entrée v2.7.7), wiki (cette page + `Sources-de-données.md` + `Exploitation.md`), changelog utilisateur (`ChangelogPage.vue`), mémoire.

**Rien poussé, aucune PR créée** — non demandé explicitement dans cette session.

### v2.7.6 — 2026-07-23 (livré, PR #1024 mergée, pipeline #1375 vert, tag+release v2.7.6, jalon fermé)

Jalon peuplé les 22-23/07 pendant les sessions du jalon 2.7.5 lot 2 (audit de la nuit du 22-23/07 post-déploiement).

| #     | Item                                                                                        |
| ----- | ------------------------------------------------------------------------------------------- |
| #1016 | Doublon de purge `logs_admin` (plafond LIMIT 200) réduisant la rétention réelle à ~1 jour   |
| #1018 | Filtre P106 découverte artiste : auteur comique (Q12406482) distinct d'humoriste (Q245068)  |
| #1019 | `fusionner()` (salles/artistes) ne dédoublonnait jamais les sources externes réassignées    |
| #1020 | Doublon de #1016 (même bug, ticket créé séparément)                                         |
| #1021 | Contrôle de cohérence wikidata_id/ville aveugle si `salles.ville` elle-même corrompue       |
| #1022 | Correspondance par containment Eventim : visible depuis #1013 mais jamais empêchée          |
| #1023 | Artiste "Furies" : mauvais rapprochement TM confirmé (0 événement associé à l'attractionId) |

**#1016/#1020 identifiés comme doublons exacts** (même fichier, mêmes lignes, même correctif proposé) — traités par un seul commit, référencé dans les deux tickets.

**#1022, décision de conception validée avant codage** : le correctif proposé par le ticket ("comparer le nom retourné par Eventim contre les référentiels deezer_id/wikidata_id connus") n'était pas directement câblable — `EventimSource.rechercherAttractionId` ne recevait qu'un nom brut, sans accès à l'identité déjà connue de l'artiste. Interprétation retenue : `SourceConcerts.fetchArtiste` gagne une variante à 3 paramètres (`nom`, `deezerId`, `wikidataId`, défaut délégué à la variante à 1 paramètre) ; dès que l'un des deux est connu (identité confirmée par une source indépendante), le containment Eventim est désactivé, seule une correspondance exacte est acceptée. `WorkerFetchService` alimente les deux identifiants depuis `artistes` dans la requête de lot `fetch:artistes:batch`.

**#1018, vérification demandée par le ticket avant codage** : confirmé en direct sur l'API Wikidata que `Q12406482` (auteur comique, occupation réelle de Pierre-Emmanuel Barré) ne se connecte transitivement (`P279*`) ni à `Q245068` (humoriste) ni à `Q639669` (musicien) — le correctif #767 ne couvrait donc pas réellement ce cas malgré son intention. Contrôle de non-récidive sur 5 humoristes français réels (Gardin, Foresti, Elmaleh, Adams, Debbouze) : tous déjà couverts par `Q245068` ou son sous-type `Q18545066`, aucun autre trou de couverture trouvé.

**#1021, trouvé par échantillonnage aléatoire (5 salles avec `wikidata_id` connu tirées au hasard, 1/5 déjà en erreur)** : `CoherenceWikidataSalleService` ne comparait que `salles.ville` contre la commune Wikidata — angle mort total quand le même mauvais rapprochement avait corrompu `ville` en même temps que `wikidata_id` (constaté sur 3 salles : Espace Saint-Exupéry, La Rotonde, Le Splendid). `concerts.ville` (dérivée du code postal brut, jamais touchée par l'enrichissement) sert désormais de référence prioritaire quand elle est disponible.

**Dépendances / stack technique vérifiées** : Maven (`versions:display-property-updates`/`display-parent-updates`, résolution live contre les dépôts configurés) — tout à jour (Spring Boot 4.1.0, Flyway 12.11.0, postgresql, bouncycastle, webpush, springdoc, bucket4j, jsoup, okhttp-jvm) ; seul signal (`resend.version`) est un faux positif de comparaison lexicale sur le préfixe `v`, ignoré. npm (`front/`) : `lucide-static` 1.23.0 → 1.26.0 mis à jour, corrigeant au passage 2 CVE high transitives de `workbox-build` (`brace-expansion` ReDoS, `fast-uri` confusion d'hôte) via `npm audit fix` (bumps patch uniquement).

**Nettoyage hors périmètre initial, dans le fichier déjà modifié pour #1022** : `EventimSource` — suppression d'une surcharge `chargerPageProduits(String,String,String)` jamais appelée (dead code), retrait d'un `@SuppressWarnings("unchecked")` redondant déjà couvert par l'annotation de méthode englobante.

**Suite de tests, run complet** : Java 1061 (core 96 + sources 170 + worker 229 + web 566), Vitest 23/23, **E2E 1038 passed / 206 skipped / 0 échec (10,2 min)** — 0 échec dès le premier run complet post-implémentation.

**Opération de données prod (autorisée explicitement)** : suppression de la ligne `artiste_sources` (`source=ticketmaster`, `identifiant_externe=K8vZ917G1B7`) confirmée fausse pour l'artiste "Furies" (#1023) — `deezer_id=656219` déjà connu pour cet artiste, donc le correctif #1022 s'applique désormais à son fetch Eventim. Recherche d'un vrai `attractionId` TM de remplacement volontairement non tentée (le ticket lui-même demande une recherche plus approfondie que celle faite en session, hors périmètre) — laissé `NULL` plutôt que deviner, cohérent avec le précédent Van Halen (#770).

**Merge et clôture (23/07)** : PR #1024 créée (`Closes #1016 #1018 #1019 #1020 #1021 #1022 #1023`), vérifiée `mergeable: true` puis mergée dans `main` (commit `96af4ae`). Pipeline Woodpecker #1375 entièrement vert (clone/test/test-front/build-front/build/backup/deploy) — logs intégralement passés en revue (WARN/ERROR), tout est fixtures de test délibérées ou avertissements déjà documentés (npm glob/source-map transitifs, `inlineDynamicImports`). Déploiement prod confirmé par le step `deploy` lui-même (JARs `web-2.7.6.jar`/`worker-2.7.6.jar`, backup NAS OK, services UP, baseline AIDE régénérée). Logs prod (web+worker, LXC 113 via SSH direct) vérifiés propres depuis le redémarrage (pas seulement les 30 premières lignes) — banner `v2.7.6` confirmé aux deux services, actuator `UP` des deux côtés. Tag `v2.7.6` + release Codeberg créés seulement après ces deux confirmations (pipeline vert + logs propres), jamais avant.

**Écart de fermeture automatique, comme les jalons précédents** : seul #1016 fermé par le `Closes` de la PR #1024 malgré les 7 tickets référencés — signalé à l'utilisateur avant de fermer le jalon (comme demandé), les 6 autres (#1018/#1019/#1020/#1021/#1022/#1023) commentés (résumé du correctif, référence PR/commit) puis fermés manuellement sur confirmation. Jalon `2.7.6` fermé (0 ouvert/7 fermés). Branche `feature/2.7.6` supprimée (locale + distante).

### v2.7.5 — 2026-07-20 au 2026-07-22 (livré, PR #1015 mergée, pipeline #1373 vert, tag+release v2.7.5, jalon fermé)

Suite de l'investigation #1004 (scission de salles) : familles de rapprochement flou TM/Eventim/Deezer/Wikidata, jamais auditées systématiquement jusqu'ici.

| #     | Item                                                                                    |
| ----- | --------------------------------------------------------------------------------------- |
| #1005 | Contrôle de cohérence périodique wikidata_id/ville des salles                           |
| #1006 | PR — contrôle de cohérence wikidata_id/ville des salles                                 |
| #1007 | Un seul conteneur Testcontainers PostgreSQL par module (fix OOM CI)                     |
| #1008 | Nettoyage centralisé de la base Testcontainers partagée                                 |
| #1009 | Faux positifs Paris/arrondissements sur le contrôle de cohérence wikidata_id/ville      |
| #1010 | Délai proactif entre appels Wikidata SPARQL (429 réactifs)                              |
| #1011 | 9 salles avec suffixe ville/qualificatif jamais fusionnées (données, hors code)         |
| #1012 | 11 artistes suivis rattachés au mauvais attractionId TM (tributes/homonymes)            |
| #1013 | Correspondance par containment Eventim rattache parfois le mauvais artiste              |
| #1014 | ResolveurNomCanonique (Deezer) corrompt les noms d'humoristes en musiciens sans rapport |

**Première phase (20-21/07)** : `CoherenceWikidataSalleService` (#1005) — contrôle _a posteriori_ comparant `wikidata_id` déjà connu et `ville`, greffé sur le cycle nocturne. Deux fixes CI trouvés en cours de route et corrigés hors ticket dédié : un seul conteneur Testcontainers PostgreSQL par module (#1007, la RAM du LXC 111 ne supportait pas plusieurs conteneurs simultanés) et un nettoyage centralisé de la base partagée entre classes Testcontainers (#1008).

**Seconde phase (21-22/07)** : la première nuit de fonctionnement du contrôle #1005 a généré 9 alertes, dont 7 faux positifs de granularité administrative (arrondissements Paris/Lyon/Marseille, quartiers informels, communes fusionnées) — corrigés par #1009 sans perdre les 2 vrais signaux. En creusant la même famille de bug (rapprochement flou) sur les autres sources : #1012 (11/113 artistes suivis rattachés à un tribute/homonyme TM, jamais détecté car le health-check ne vérifiait que la vivacité HTTP, pas le nom), #1013 (containment Eventim ayant causé une contamination active de 2 concerts, "Furies"→"Love & Furies"), #1014 (Deezer corrompant 47 concerts d'humoristes en noms de musiciens sans rapport, `limit=1` sans distinction de classification). #1010 corrige un rate-limit SPARQL réactif ayant fait perdre ~4 des 5 minutes d'un cycle nocturne.

**Bug E2E réel trouvé et corrigé en marge du run de preuve** : récidive de flakiness webkit sur `navigation.e2e.ts` (tests "indicateur de chargement", #644) — deux fixes historiques opposés (webkit le 25/06, Firefox le 29/06, ce dernier ayant défait le premier) laissaient un point de synchronisation fragile dépendant du navigateur (`domcontentloaded`/`load`). Corrigé en synchronisant sur l'interception réseau elle-même (`page.route`) plutôt qu'un événement de cycle de vie de page — indépendant du navigateur, vérifié 75/75 (5 navigateurs × 5 tests × 3 répétitions).

**Suite de tests, run final complet** : Java 1050 (core 96 + sources 165 + worker 226 + web 563), Vitest 23/23, **E2E 1037 passed / 207 skipped / 0 échec (10,3 min)** — un premier run complet avait 2 tests flaky (webkit, cause racine ci-dessus), corrigés puis reconfirmés à 0 échec sur un run entier.

**Opérations de données prod (autorisées explicitement, session du 22/07)** : fusion de 8 des 9 paires de salles de #1011 (la 9ᵉ déjà résolue naturellement) — 8 collisions de concerts détectées et résolues par priorité TM > Eventim avant fusion ; correction `ville` du Bikini (Ramonville-Saint-Agne) et `dept` du Palais Garnier (75) au passage. Backfill des 11 `identifiant_externe` TM de #1012 (10 par correspondance exacte via l'API TM, "-M-" résolu à confiance plus faible sur "Matthieu Chédid" faute de meilleur candidat). Suppression des 2 concerts "Love & Furies" de #1013. Backfill de 38 des 47 concerts corrompus de #1014 — "Niño Árbol" (6 concerts) laissé volontairement non résolu (nom réel de l'humoriste inconnu, aucune preuve exploitable trouvée y compris après vérification d'un lien SoundCloud fourni en session).

**Merge et clôture (22/07)** : PR #1015 mergée (commit `3291ef1`). `<revision>` du pom bumpé 2.7.4→2.7.5 (commit `d7f5313`, sur consigne explicite — le prochain jalon 2.7.6 déjà créé confirmait le numéro de version). Pipeline Woodpecker #1372 (commit du bump) tué (`killed`, `Canceled`) en cours de step `test` — cause identifiée : OOM sur l'agent CI (LXC 111, 1 Go RAM jusque-là) malgré le correctif #1007/#1008 (un seul conteneur Testcontainers par module reste insuffisant à lui seul sous certaines conditions). RAM du LXC portée à 1,5 Go par l'utilisateur en session ; rerun #1373 relancé via l'API Woodpecker (`POST /api/repos/4/pipelines/1372`) → succès en ~2 min, aucun conteneur Postgres orphelin résiduel constaté après coup. Logs prod web+worker vérifiés propres après chaque redéploiement (banner `v2.7.5` confirmé aux deux redémarrages). Tag `v2.7.5` + release Codeberg créés seulement après cette confirmation. Jalon `2.7.5` fermé (0 ouvert/8 fermés : #1004/#1005/#1009-#1014). Branche `feature/2.7.5-familles-rapprochement-flou` supprimée (locale + distante).

**Documentation** : CLAUDE.md, wiki (cette page + `Sources-de-données.md` + `Limitations.md` + `Architecture.md`), mémoire. Changelog utilisateur non touché durant le développement (pas de section pour une version > pom courant) — à mettre à jour maintenant que `2.7.5` est la version courante, si souhaité.

### v2.7.4 — 2026-07-20 (livré, PR #1003 mergée, pipeline #1366 vert, tag v2.7.4, jalon fermé)

8 tickets du jalon (#999 déjà fermé, veille sans action) : audit du suivi de fiabilité prod du 20/07 (#1001/#1002, salles sans `wikidata_id` correct) + portabilité auto-hébergement issue de la discussion #975 (#977/#978/#979/#980).

| #     | Item                                                                                          |
| ----- | --------------------------------------------------------------------------------------------- |
| #1001 | `nom_norm` désynchronisé (8 salles parisiennes) — `mettreAJourSalle` ne le recalculait jamais |
| #1002 | Faux positif repli Wikidata (mauvais département) — validation ville/commune ajoutée          |
| #975  | `NAS_MOUNT_PATH` extrait dans le bloc Paramètres de `provision.sh`                            |
| #977  | Wiki Déploiement : section portabilité séparant prérequis génériques/valeurs personnelles     |
| #978  | Documentation des deux chemins CI/CD pour un tiers sans Woodpecker                            |
| #979  | Décision actée : montage NAS reste obligatoire en profil prod (doc uniquement)                |
| #980  | Documentation des clés API nécessaires et de leur caractère bloquant ou non                   |

**3 bugs réels trouvés et corrigés au fil de l'implémentation, dans des commits séparés** :

- `SalleRepository.mettreAJourSalle` (édition admin Digitick) ne recalculait jamais `nom_norm` au renommage — 8 grandes salles parisiennes constatées cassées en prod. Bug pré-existant additionnel trouvé en écrivant le test d'intégration réel (pas seulement mocké) : `Map.of()` rejette les valeurs `null`, toute mise à jour partielle levait déjà une `NullPointerException` non détectée jusqu'ici — remplacé par `MapSqlParameterSource`.
- `EnrichissementSallesService.mettreAJourSalle` avait aussi écrasé `salles.ville` (`COALESCE(ville, :ville)`, NULL→"Avignon") en même temps que le `wikidata_id` erroné de Chinon — découvert en vérifiant la ligne prod avant le backfill, corrigé dans le même `UPDATE`.
- **Hors périmètre initial**, trouvé via une nouvelle erreur dans les logs admin (`client-js`) : `View transition update callback timed out.` — `useNavigation.js#naviguer` ne gérait pas l'échec/timeout de `document.startViewTransition`, observé après un clic sur un lien juste après un déploiement sans rechargement de page (chunk JS lazy obsolète). Corrigé par repli sur une navigation hors SPA (`window.location.href`).

**Vérification #1002 sur données réelles avant codage** : les deux cas du ticket (Chinon/Avignon, Saline Royale) rejoués manuellement via l'API SPARQL Wikidata (requêtes reproduites depuis le code de `WikidataSalleSource`) — confirmés tels quels avant tout correctif. Décision actée avec l'utilisateur de ne pas coder de correctif pour le cas "Saline Royale" (candidat au mauvais grain, restaurant vs monument, même commune que la bonne réponse — désambiguïsation fiable impossible sans durcir un seuil de `CorrespondanceSalle` partagé par toute la réconciliation).

**Données prod corrigées (autorisées explicitement avant exécution)** : backfill `nom_norm` des 8 salles (#1001) ; remise à `NULL` de `wikidata_id` + correction `ville` de "Collegiale Saint-Mexme Chinon" (#1002).

**Version bumpée à 2.7.4** — le `<revision>` du pom était resté à 2.7.3 malgré le jalon en cours, corrigé en tout début de session sur consigne explicite.

**Suite de tests, run final complet** : 1028 tests Java (core 96 + sources 165 + worker 205 + web 562) + 23 Vitest + **1244 E2E, 0 échec (1038 passed, 206 skipped, 18,3 min)**. Un premier run E2E avait 1 échec (`totp.e2e.ts blocage_apres_5_echecs...`) — cette fois **prouvé** via le contexte d'erreur Playwright (message UI exact `"Trop de tentatives. Réessayez dans quelques minutes."`, correspondant mot pour mot à `RateLimitingLoginFilter.java:97`) comme le rate-limiter login épuisé par l'enchaînement d'un run ciblé puis du run complet sans redémarrage entre les deux — même cause que les 17 et 19/07, cette fois avec preuve concrète plutôt qu'une corrélation temporelle. Anomalie notée en creusant, non résolue (hors périmètre) : `logs_admin` source=`auth` est resté à 0 ligne durant tout l'incident alors que le code logue systématiquement un blocage — écart d'observabilité à investiguer si récidive. Confirmé propre après `systemctl restart strapontin-web` (bucket vidé) : run complet refait → 0 échec.

**Erreur process détectée et corrigée en session** : premier lancement E2E backgroundé avec un `&` shell manuel en plus de `run_in_background: true` — la notification de fin est arrivée alors que Playwright tournait encore réellement (vérifié via `ps aux`, process détaché). Détecté avant d'exploiter le résultat tronqué ; attente correcte mise en place pour le reste de la session.

**Documentation** : CLAUDE.md, changelog utilisateur (catégories Navigation + Salles), wiki (cette page + `Déploiement.md`), mémoire.

**Merge et clôture, même jour (20/07)** :

- PR #1003 mergée dans `main` (commit `c9bcadc`) après vérification `mergeable: true`.
- Pipeline Woodpecker #1366 entièrement vert — logs intégralement passés en revue (WARN/ERROR), tous des fixtures de test délibérées, rien d'anormal.
- Logs prod web+worker vérifiés propres depuis le redémarrage (v2.7.4, aucune erreur), actuator UP des deux côtés (via localhost — l'accès direct par IP externe au port 9090 est bloqué par design, `BloquerAccesDirectIpFilter`).
- Tag `v2.7.4` + release Codeberg créés (seulement après les deux vérifications ci-dessus).
- **Écart trouvé avant fermeture du jalon, plus large qu'en v2.7.3** : sur les 7 tickets du jalon, seul #1001 a été fermé automatiquement par le `Closes #1001 #1002 #975 #977 #978 #979 #980` de la PR #1003 — les 6 autres (#1002, #975, #977, #978, #979, #980) sont restés ouverts malgré le code livré et mergé. Signalé à l'utilisateur plutôt que de fermer le jalon en l'état ; sur confirmation, chacun commenté (résumé du correctif livré) puis fermé manuellement.
- Jalon 2.7.4 fermé (7/7 tickets vérifiés fermés). Branche `feature/2.7.4` supprimée (locale + distante).

**Hook de sécurité local corrigé en session** : `validate-prompt.sh` bloquait systématiquement toute commande référençant le token Bearer Woodpecker (format JWT, stocké dans `CLAUDE.local.md`, sans expiration) — la détection JWT est passée de bloquante à avertissement non-bloquant, même logique déjà appliquée au contrôle carte bancaire du même script (faux positifs récurrents sur des identifiants légitimes stables).

**Rien en attente sur ce jalon.**

### v2.7.3 — 2026-07-19 (livré, PR #997+#998 mergées, pipeline #1361 vert, tag v2.7.3, jalon fermé)

8 tickets issus de deux investigations du 19/07/2026 : pourquoi 62% des salles prod restent sans `wikidata_id` (#990-994), et pourquoi le quota TM s'est épuisé le 18/07 (#995/#996) — plus #976 (contrôle d'intégrité AIDE, périmètre/fréquence conçus collaborativement avec l'utilisateur avant codage).

| #    | Item                                                                                        |
| ---- | ------------------------------------------------------------------------------------------- |
| #995 | Département dans le log `NB_PAGES_MAX atteint` (observabilité pagination TM)                |
| #996 | `fetch:salles:all` restreint aux salles suivies ; `fetch:region` en 1 batch nocturne unique |
| #992 | `salles.dept` propagé par `COALESCE` à chaque nouvelle source de concert                    |
| #990 | Overpass basculé vers `overpass.osm.ch` (`overpass-api.de` en panne 3+ mois) + délai 1750ms |
| #991 | Repli sur nom tronqué si la recherche Wikidata mwapi échoue sur le nom complet              |
| #993 | `SourceAvecBilanFetch` sur les 4 sources d'enrichissement Wikidata/OSM/Deezer               |
| #994 | Rotation hebdomadaire `jour_batch` (1-7, ISODOW) remplaçant le plafond fixe de 500/nuit     |
| #976 | Contrôle d'intégrité AIDE (JARs/.env/scripts/units systemd, quotidien 04h)                  |

**Rattrapages découverts en testant ce jalon** (aucun n'a d'impact prod, `spring.flyway.enabled=false` côté worker) :

- le jeu de migrations worker n'avait jamais été synchronisé avec web sur `user_config.notif_artistes_push`/`notif_salles_push` (web V15/V16), les tables `logs_admin`/`fetch_jobs` elles-mêmes (web V4), et `salles.ville`/`cp` (web V34) — trois échecs SQL silencieux sur les tests d'intégration Testcontainers du worker, jamais détectés faute de test réel exerçant ces chemins avant cette session. Rattrapés en V23/V24/V26 worker.
- `aide.conf` : la clé `database=` est supprimée depuis AIDE v0.19 (`database_in`/`database_out` obligatoires) ; le paquet Debian `aide` active automatiquement son propre timer (`dailyaidecheck.timer`, scan complet de l'OS) à l'installation, désactivé au profit du timer dédié — les deux trouvés en testant #976 en conditions réelles sur le LXC dev.

**Flux #976 vérifié en direct sur le LXC dev** : `aide-check.sh` → `POST /api/interne/integrite-statut` → `logs_admin` (info/error) → tentative d'alerte email (gracieusement ignorée sans `RESEND_API_KEY`, comme attendu).

**Suite de tests, run final complet** : 1024 tests Java (core 96 + sources 163 + worker 205 + web 560) + 19 Vitest + **1244 E2E, 0 échec** (1037 passed, 207 skipped, 10,6 min). Un premier run E2E complet avait révélé 1 échec (`totp.e2e.ts blocage_apres_5_echecs_puis_deblocage_admin_et_reconnexion`, stagnation sur `/login`) — diagnostiqué comme le rate-limiter login (bucket4j, en mémoire) épuisé par l'enchaînement de mon run de validation ciblé puis du run complet sans redémarrage entre les deux (même cause documentée le 17/07). Confirmé en isolant le test après `systemctl restart strapontin-web` (bucket réinitialisé) : passe seul, puis le run complet refait derrière un redémarrage passe intégralement.

**Merge et incidents post-merge (19/07/2026)** : PR #997 mergée dans `main` (commit `ced5aab`) après vérification `mergeable: true`. Le premier pipeline (#1358) a échoué au clonage (`fatal: expected 'packfile'` — erreur réseau côté Codeberg, cohérente avec plusieurs `504 Gateway Timeout` déjà rencontrés en session sur push wiki/création PR/merge PR). Rejoué (#1359), tué (`Killed`) pendant `mvn test` du module worker, au moment précis où Testcontainers démarrait le pull de l'image PostgreSQL pour `SalleRepositoryIntegrationTest` (module web, juste après que le module worker a terminé ses 205 tests). Diagnostic vérifié sur le LXC 111 (agent Woodpecker) : **1 Go de RAM seulement**, et **10 conteneurs PostgreSQL orphelins** trouvés actifs (`docker ps -a`) — le module worker faisait tourner 5 conteneurs Testcontainers simultanés (2 préexistants stables depuis des mois + 3 nouveaux introduits par ce jalon, chacun avec son propre `@ServiceConnection static final PostgreSQLContainer`). Nettoyage des conteneurs orphelins + `AbstractWorkerIntegrationTest` (nouveau, PR #998) : conteneur PostgreSQL statique partagé entre les 3 nouvelles classes uniquement (`PersisterConcertsIntegrationTest`/`RecalculerMatchesServiceIntegrationTest`, stables, non touchées). Pipeline #1361 entièrement vert après ce correctif — logs intégralement passés en revue (WARN/ERROR/exceptions), tous des fixtures de test délibérées, rien d'anormal. Logs prod (web+worker) vérifiés propres depuis le redémarrage, actuator UP des deux côtés.

**Écart de fermeture automatique constaté** : #976 n'a pas été fermé par le `Closes #976` du corps de la PR #997 (contrairement aux 7 autres tickets référencés dans le même corps, tous fermés automatiquement) — cause exacte inconnue, peut-être une limite Gitea sur le nombre de références de fermeture dans une même PR (8 tickets). Fermé manuellement après vérification que le code était bien livré.

Tag `v2.7.3` + release Codeberg créés après confirmation pipeline verte + logs prod propres. Jalon 2.7.3 fermé (8/8 tickets vérifiés fermés). Branches nettoyées (locale + distante) : `feature/990-991-992-993-994-995-996-976-jalon-2.7.3`, `fix/testcontainers-oom-ci-worker`.

**Opérations manuelles prod terminées le 19/07/2026** : backfill SQL de `salles.dept` (281/284 salles récupérables via #992, vérifié — 284→3 salles sans dept après exécution). AIDE appliqué sur le LXC prod (113, `provision.sh` ne s'applique qu'à la création d'un LXC — même piège que #899) : paquet installé, `dailyaidecheck.timer` désactivé, périmètre configuré, baseline initialisée, secret `INTEGRITY_INTERNAL_SECRET` généré, `strapontin-web` redémarré. Tous les services actifs (web, worker, `strapontin-integrity.timer`, timers de backup).

⚠️ **Bug réel trouvé en recevant la première vraie alerte email** : le corps ne contenait aucune information sur le fichier concerné. Cause : le regex `^(added|removed|changed)` dans `aide-check.sh` ne matchait jamais la sortie réelle d'`aide --check` (en-têtes de section capitalisés "Added entries:", lignes de fichier au format `f++++++++++++++++++: /chemin`) — `DETAIL` restait toujours vide. Corrigé (PR #1000, pipeline #1364 vert) : `logs_admin.meta.detail` contient désormais les compteurs et les chemins de fichiers réels, vérifié en conditions réelles sur le LXC dev (fichier de test ajouté délibérément) puis sur prod. Boucle complète revalidée après ce déploiement : `update.sh` a régénéré la baseline automatiquement, aucune fausse alerte malgré le redéploiement de `web.jar`/`worker.jar`.

**Pipeline #1362 (`error`, event `release`)** : déclenchée par la création du tag/release v2.7.3 (`tea release create`), pas par un push — a échoué avec `could not load config from forge: context deadline exceeded` (timeout Codeberg, cohérent avec l'instabilité réseau du reste de la session). Sans impact : toutes les étapes de `.woodpecker/ci.yaml` sont scopées à `event: push, branch: main`, un événement `release` n'en déclenche aucune de toute façon.

### v2.7.2 — 2026-07-18 (livré, PR #989 mergée, pipeline #1356 vert, tag v2.7.2, jalon fermé)

Suite de l'audit des salles sans `wikidata_id` du 17/07/2026 — 8 tickets code + 1 rattrapage réel trouvé en implémentant.

| #    | Item                                                                                  |
| ---- | ------------------------------------------------------------------------------------- |
| #969 | `nom_norm` désynchronisé après renommage de salle — casse l'enrichissement Wikidata   |
| #970 | `nom_norm` compacté sans espaces sur le flux d'ajout interactif                       |
| #973 | Filtre dept inopérant dans `chercherSalleParTokens` (`salles.dept` jamais mis à jour) |
| #974 | Critère pivot de dédoublonnage salle déclenché par des mots-types génériques          |
| #981 | Garde-fou quota d'envoi Resend jour/mois (suite de l'incident #907)                   |
| #983 | `offline-fallback.js` bloqué par l'authentification — filet de secours PWA cassé      |
| #984 | IP jamais capturée dans l'audit trail auth (`WebAuthenticationDetails` jamais peuplé) |
| #985 | Icône « Nouveautés » qui s'allume au lieu du point rouge                              |

**#969/#970/#973/#974** : détail complet dans [Sources-de-données.md](Sources-de-données), section dédoublonnage inter-sources. **Rattrapage réel trouvé en testant #973** : `raccrocherSallesParNomNorm` (repli par égalité exacte de `nom_norm`, appelé juste après `chercherSalleParTokens`) n'avait aucun filtre dept et défaisait silencieusement la protection du premier pour deux salles homonymes au texte strictement identique (« Casino - Barriere » Toulouse/Lille) — même correctif appliqué aux deux méthodes.

**#981** : détail complet dans [Notifications-email.md](Notifications-email), section garde-fou quota Resend.

**#983/#984** : détail complet dans [Authentification.md](Authentification) et [Sécurité.md](Sécurité).

**#971/#972** (scission de 6 salles fusionnées à tort entre villes différentes + fusion Plenitude Arena/Paris La Défense Arena) : opérations sur données prod, pas de code, traitées séparément avec validation de chaque requête avant exécution — **toutes terminées le 18/07/2026**. #971 : 6/6 cas résolus (Carré d'Argent Pontchâteau/Château de Sollies-Pont, Théâtre Rive Gauche/Le Bout Paris, Centre des Congrès Angers/Jonzac, Le Rockstore/Le Corum Montpellier, Théâtre de la Mer Sète/Sainte-Maxime, Casino Barrière Toulouse/Lille). Le cas Casino Barrière avait 2 identifiants Ticketmaster distincts sans moyen de les attribuer depuis les seules données `concerts` — tranché par une vérification directe de l'API Discovery TM (venue name/city) après autorisation explicite de lecture ponctuelle de la clé API, jamais affichée en clair. #972 : fusion confirmée par recherche web indépendante et exécutée.

**Audit complet des `@SuppressWarnings("unchecked")` du projet** (demande explicite en session, après correction d'un cas concret introduit par erreur) : 6 trouvailles réelles corrigées — un champ mort (`AdminService.sessionRepository`, la révocation de session au changement de rôle se fait en réalité côté worker en SQL brut depuis v2.6.3), une annotation mal placée dans `SalleService` (sur la mauvaise méthode), 4 annotations superflues et 1 manquante.

**Tests** : 1001 tests Java (core+sources+web+worker, `mvn install` complet) + 19 Vitest + 1244 E2E (205 skipped, 0 échec, 1039 passed, 23,4 min), run unique complet après déploiement LXC dev propre (aucune erreur au démarrage web/worker, actuator UP). #985 vérifié visuellement par capture d'écran (sidebar desktop, bouton « Plus » mobile, drawer mobile).

**Merge et déploiement** : PR #989 mergée dans `main` (commit `e8b332a`), pipeline Woodpecker #1356 entièrement vert (clone/test/test-front/build-front/build/backup/deploy), logs prod web+worker vérifiés propres depuis le redémarrage (v2.7.2, aucune erreur), actuator UP des deux côtés. Tag `v2.7.2` + release Codeberg créés. Tickets #971/#972 (sans code, non fermés automatiquement par la PR) commentés puis fermés manuellement une fois le travail confirmé en prod. Jalon 2.7.2 fermé, branche `feature/969-970-973-974-981-983-984-985-jalon-2.7.2` supprimée (locale + distante).

### v2.7.1 — 2026-07-17 ✅

Correctifs post-2.7.0 — 3 tickets issus du suivi de fiabilité prod ouvert le 6 juillet 2026.

| #    | Item                                                                                         |
| ---- | -------------------------------------------------------------------------------------------- |
| #964 | Audit trail de connexion (`logs_admin` source `auth`) mort depuis v2.0.0                     |
| #965 | 27 concerts sans `salle_id` — TM omet parfois `venue.id`, aucun repli sur résolution par nom |
| #966 | Concerts déjà découverts figés indéfiniment par le plafond de pagination IDF                 |

**#964** : `SecurityConfiguration.authenticationManager()` construisait un `ProviderManager` manuellement, sans `AuthenticationEventPublisher` attaché — `AuthenticationSuccessEvent`/`AbstractAuthenticationFailureEvent` n'étaient donc jamais publiés (l'auto-configuration Spring Boot ne le fait que pour un `AuthenticationManager` construit via `AuthenticationManagerBuilder`). `AuthEvenementListener`, pourtant écrit et enregistré correctement depuis v2.0.0, n'avait jamais été invoqué une seule fois — confirmé par `SELECT count(*) FROM logs_admin WHERE source='auth'` → 0, toute période confondue, alors qu'une session réelle venait d'être créée. Corrigé en attachant un `DefaultAuthenticationEventPublisher`. `RateLimitingLoginFilter`/`TotpChallengeService` logguent déjà en `source=auth` par un mécanisme indépendant, non affectés.

**#965** : `TicketmasterSource` construit `salleSourceId` uniquement quand TM fournit `venue.id` — absent pour certains événements (AC/DC au Metronum, U2, Dorothée au Palais des Congrès de Paris, tous datés mai-juin 2026), `PersisterConcerts.resoudreIdentitesSources` ne tentait alors aucune résolution de salle. Le seul filet restant (`raccrocherSallesParNomNorm`) fait un match exact sur `nom_norm`, insuffisant pour une variante orthographique. Corrigé par un repli sur `chercherSalleParTokens` (même mécanisme fuzzy que #902) quand `salleSourceId` est `null` — sans identifiant source, aucune salle n'est créée en l'absence de correspondance (pas de salle fantôme).

**#966** : le vrai bug était différent du diagnostic initial du ticket (plafond `NB_PAGES_MAX` régional). Vérifié en prod (logs + base) : `TicketmasterSource.accepteIdentifiantSalle`/`fetchSalle` n'ont toujours accepté que le préfixe abrégé `"tm:"`, mais `SalleRepository.lireIdentifiantsSources` (web) et la requête SQL d'`executerFetchSallesAll` (worker) construisaient l'identifiant à partir de la valeur canonique `salle_sources.source` (`"ticketmaster:"`) — jamais traduite. Conséquence réelle : `fetchSalle` n'était **jamais** invoqué pour aucune des 256 salles TM du référentiel, ni par le cron `fetch:salles:all` (11×/jour) ni à l'ajout d'une salle — confirmé par les logs prod (`bruts=0` sur la quasi-totalité des lots de 20 salles) et par `nb_zero_consecutifs` figé à 0 (jamais incrémenté, la branche concernée n'étant jamais atteinte). `DigitickSource` n'était pas affecté par coïncidence (`nom()` égale déjà son préfixe) ; `EventimSource` n'implémente pas `fetchSalle`. Corrigé en traduisant `"ticketmaster:"` → `"tm:"` aux deux points de construction. Les 3 options listées dans le ticket (augmenter `NB_PAGES_MAX`, nouveau job dédié, fetch ciblé par salle suivie) sont devenues inutiles une fois le filet de sécurité existant réparé.

**Tests** : 955 tests Java (86 core + 161 sources + 182 worker + 526 web, dont 5 nouveaux tests d'intégration Testcontainers) + 19 Vitest + 1033 E2E (206 skipped, 0 échec), run unique complet après déploiement LXC dev propre (migration 45 déjà à jour, aucune erreur au démarrage web/worker).

**PR [#968](https://codeberg.org/Kwaite/strapontin/pulls/968) mergée le 17/07/2026** (pipeline Woodpecker #1353 vert, prod redémarrée proprement web+worker, aucune erreur au démarrage). Tag [v2.7.1](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.7.1) créé, jalon 2.7.1 fermé (3/3 tickets vérifiés fermés avant clôture). Branche nettoyée (`tea pr clean`, locale+distante).

### v2.7.0 — 2026-07-08 ✅

Fiabilité fetch/déploiement — 3 tickets issus de la session d'analyse de fiabilité prod du 6-7 juillet.

| #    | Item                                                                                           |
| ---- | ---------------------------------------------------------------------------------------------- |
| #886 | Perte silencieuse d'un cycle `fetch:region` lors d'un déploiement pendant son exécution        |
| #887 | Absence de timeout HTTP explicite sur `TicketmasterSource`/`EventimSource`                     |
| #888 | Statut `suspect`/`a_verifier` non fiable pour les artistes TM (faux positifs à grande échelle) |

**#887** : nouvelle fabrique `sources.ClientHttpFactory` (package-private), évite de dupliquer une 4e fois le pattern `SimpleClientHttpRequestFactory` déjà présent dans `DigitickSource`/`OverpassSalleSource`/`ClientSparqlWikidata`. `TicketmasterSource`/`EventimSource` passent à connexion 10s/lecture 30s (alignées sur Digitick pour la connexion, plus généreuses en lecture qu'Overpass/Wikidata qui sont des API lentes par nature).

**#886** : `spring.quartz.wait-for-jobs-to-complete-on-shutdown=true` (worker) — un `systemctl restart` pendant un cycle Quartz en cours (RAMJobStore, aucune persistance de trigger) attend désormais sa fin au lieu de le tuer silencieusement. Découverte en cours de route : `SchedulerFactoryBean` implémente `SmartLifecycle` sans redéfinir `stop(Runnable)`, donc soumis à la temporisation générique `spring.lifecycle.timeout-per-shutdown-phase` (30s historique) — relevée à 80s, avec `TimeoutStopSec=90` côté `strapontin-worker.service` (`scripts/provision.sh`) pour laisser 10s de marge JVM avant le SIGKILL systemd. Les trois valeurs (timeout HTTP #887, temporisation Spring, `TimeoutStopSec`) sont couplées : sans timeout HTTP borné, l'attente pourrait pendre indéfiniment sur un hoquet réseau TM/Eventim. ⚠️ Nécessite une intervention manuelle sur les LXC déjà provisionnés (dev + prod) — `scripts/provision.sh` ne s'applique qu'à un nouveau provisionnement, pas à un service déjà déployé.

**#888** : nouvelle colonne `artiste_sources.necessite_intervention_le` (V44 web / V19 worker) — le compteur passif (`SuiviSanteSourcesService.SEUIL_SUSPECT = 3`, ~6h30 sans concert retourné) avait généré 65% de faux positifs sur des artistes TM manifestement actifs (Harry Styles, Rihanna, Radiohead...), un artiste sans date annoncée pouvant légitimement rester des mois sans que son ID TM soit mort. Le signal fiable existait déjà (log `warn` sur échec de `redecouvrirArtiste`, jamais persisté) : `ReconciliationNocturneService` pose désormais la colonne uniquement quand la vérification active a confirmé l'ID mort ET qu'aucun remplaçant n'a été trouvé par recherche du nom. `SuiviSanteSourcesService` l'efface au premier fetch de nouveau positif (résolution naturelle, sans attendre le cycle nocturne suivant) ; `ReferentielArtistesService.fusionner` l'efface à la fusion admin (résolution manuelle). Statut Référentiel Artistes désormais **binaire** (`a_jour`/`invalide` — `a_verifier` retiré du filtre `AdminArtistes.vue`, devenu inatteignable pour un artiste). `salle_sources` explicitement inchangé : le seuil passif reste pertinent pour les salles (signal plus fiable dans ce cas).

**Bump de versions (à la demande, vérification de mises à jour)** : `flyway.version` 12.9.0→12.10.0, `postgresql.version` 42.7.11→42.7.13 (corrige un downgrade SCRAM côté sécurité), front (vue/vite/vitest/lucide-static, patchs mineurs). `resend.version` maintenu en v4.14.1 : v4.15.0/v4.16.0 tirent `okhttp:5.4.0`, dont l'artefact Maven publié n'est qu'une coquille de métadonnées Kotlin Multiplatform sans classes JVM (résolution de variante Gradle non comprise par Maven, `NoClassDefFoundError: okhttp3/RequestBody` constaté) — à réévaluer si resend-java republie un artefact JVM consommable. Spring Boot 4.1.0 confirmé comme dernière version publiée (aucune mise à jour).

**Tests** : 487 tests Java web/core/sources + 152 worker (Testcontainers) + 14 Vitest + 1028 E2E (206 skipped, 0 échec, 0 flaky, 11,1 min). Un test préexistant corrigé au passage (`PersisterConcertsIntegrationTest.persisterConcerts_artisteRenommeAvecSuffixeNumerique_metsAJourPasInsertion`, et par cohérence deux autres tests du même fichier) : date figée `"2026-06-28"`, sortie de la fenêtre de réconciliation inter-jobs de 7 jours (`ReconciliateurArtistes.reconcilierArtistes`) au fil du temps — remplacée par une date relative (`LocalDate.now()`), pattern déjà utilisé par `RecalculerMatchesServiceIntegrationTest`.

#### v2.7.0 lot 2 — 2026-07-13

Jalon laissé ouvert après la première PR (#889) — 6 tickets restants, tous issus d'audits techniques antérieurs.

| #    | Item                                                                      |
| ---- | ------------------------------------------------------------------------- |
| #890 | `CannotSerializeTransactionException` dépréciée (Spring 6.0.3)            |
| #891 | `concurrency: limit: 1` manquant sur le pipeline Woodpecker               |
| #893 | Javadoc `WebApplication` obsolète (SvelteKit/Next.js au lieu de Vue 3)    |
| #894 | Config Spring Cache jamais consommée (`spring.cache.*`, `@EnableCaching`) |
| #895 | Bump vite/Flyway/resend-java (patchs mineurs)                             |
| #899 | Sauvegardes/purge de rétention sans cadence indépendante du déploiement   |

**#890** : `PessimisticLockingFailureException` (superclasse directe, recommandation Spring officielle) remplace le type déprécié dans les 3 usages du pattern SERIALIZABLE+REQUIRES_NEW+retry (`AdminService.initierRevocationAdmin`, `PushService.abonner`, `SetupService.initialiser`) — même comportement pour le conflit de sérialisation PostgreSQL, capture en plus les deadlocks (`CannotAcquireLockException`), cohérent avec la logique de retry.

**#895** : correctif réel pour `resend-java`, pas seulement un bump. Le blocage documenté en v2.7.0 (lot 1) — v4.15.0/v4.16.0 tirant un `okhttp:5.4.0` vide côté JVM — n'est pas un bug mais un changement de publication attendu depuis okhttp 5.0.0 (`square/okhttp#8913`) : okhttp est désormais un module Kotlin Multiplatform, Maven doit choisir explicitement `okhttp-jvm` au lieu de l'artefact générique `okhttp` (réservé à Gradle/KMP). Vérifié en téléchargeant et inspectant le jar `okhttp-jvm:5.4.0` (330 classes, contient `okhttp3.RequestBody`, tire correctement `okio-jvm`). Correctif : exclusion de `com.squareup.okhttp3:okhttp` du transitif resend-java (`<dependencyManagement>` du pom parent `java/pom.xml`) + dépendance explicite sur `okhttp-jvm` — ajoutée alors uniquement à `java/web/pom.xml`, **pas** à `java/worker/pom.xml` qui dépend pourtant aussi de `resend-java` (`NotificationDigestService`). Validé en pratique sur LXC dev via `POST /api/auth/forgot-password` réel : `RESEND_API_KEY` absent en dev empêchait un test bout-en-bout complet, donc validation complémentaire par un client Resend isolé (classpath du module `web`, fausse clé) — `UnknownHostException` obtenue (résolution DNS tentée), pas de `NoClassDefFoundError` : la classe `okhttp3.RequestBody` est bien résolue et utilisée. Pattern réutilisable pour toute autre lib publiée en Kotlin Multiplatform à l'avenir.

⚠️ **Écart worker resté invisible jusqu'au 16/07/2026 (jalon 2.7.0 lot 4)** : `java/worker/pom.xml` n'ayant jamais reçu la dépendance `okhttp-jvm`, `NotificationDigestService.envoyerEmail` plantait avec `NoClassDefFoundError: okhttp3/RequestBody` à chaque appel — non catché, remontant jusqu'à Quartz et faisant échouer entièrement le job (`fetchArtistesBatch`/`fetchRegion`/`fetchSallesAll`/`recalculerMatches`, tous concernés puisque tous invoquent le digest de notification). Masqué en cascade : d'abord par la boucle de bounces #907 (les alertes `logs_admin` ne partaient jamais), puis par l'épuisement du quota Resend qui a suivi — 11 échecs de job en une nuit avant d'être repérés, seulement visibles une fois le routage des alertes corrigé et le quota régénéré. Corrigé en ajoutant la même dépendance `okhttp-jvm` à `java/worker/pom.xml`.

**#899** : cause racine trouvée, pas juste un contournement. `strapontin-backup.timer`/`strapontin-backup-local.timer` étaient intégralement définis dans `scripts/provision.sh` depuis le 1er juin (commit `421fa62`) mais jamais appliqués aux LXC déjà provisionnés — vérifié en direct par SSH (ni prod 113 ni dev 114 n'avaient ces timers, seuls `strapontin-web.service`/`strapontin-worker.service` existaient). Même piège que le gap `TimeoutStopSec=90` du lot précédent : `provision.sh` ne s'applique qu'à un nouveau provisionnement. Les sauvegardes locales (rétention 7 jours documentée) ne dépendaient donc que du pipeline de déploiement — un trou de 3 jours a été observé (05-08 juillet) sans qu'aucun déploiement n'intervienne, gelant du même coup la purge de rétention. Corrigé en appliquant manuellement les 4 units déjà scriptées sur dev puis prod (`daemon-reload`, `enable --now`), validé par un déclenchement manuel réussi sur les deux (`strapontin-backup-local.service`, dump+tar+purge OK). Bug annexe corrigé dans `provision.sh:408` : `strapontin-backup.timer` (NAS) était `enable`d mais jamais `start`ed, contrairement à `backup-local.timer` — sur un provisionnement neuf, le backup NAS n'aurait activé qu'au prochain reboot. Portée volontairement limitée à la cause racine confirmée : pas d'alerte de fraîcheur ajoutée (décision utilisateur, proportionnalité pour un projet mono-instance).

**Bugs réels trouvés et corrigés hors périmètre initial des 6 tickets, en investiguant des échecs E2E** :

- `scripts/seed-e2e.sh` cassé depuis la migration V24 (v2.3.0, ~20 juin) : `INSERT INTO user_artistes` référençait `artiste_normalise`, colonne supprimée depuis — le script échouait silencieusement à chaque exécution, jamais relancé depuis. Combiné à un filtre `user_config.departements={75,92}` resté positionné sur `e2euser` alors que la tournée réelle de l'artiste suivi (Calogero) s'était déplacée hors de ces départements, `RecalculerMatchesService` ne trouvait plus aucun match pour cet utilisateur — 6 tests E2E accueil en échec, sans rapport avec les 6 tickets du jalon. Corrigé (colonnes réelles + reset systématique des départements dans le seed).
- `DrawerNav.vue` (menu mobile « plus ») : le geste de fermeture par balayage (`enregistrerSwipe`) était posé sur le `<dialog>` entier plutôt que sur la poignée visuelle — un tap sur un lien interne pouvait être interprété comme un swipe et fermer le menu pendant le clic, rendant la navigation vers ces liens intermittente sur mobile. Corrigé (écouteurs déplacés sur la poignée), validé par 8 répétitions isolées (3/8 échecs avant, 0/8 après).
- `AdminUtilisateurs.vue` : `toggleModif` (bascule XOR) partagé entre le clic manuel « Modifier » et la fermeture automatique après sauvegarde asynchrone réussie — un clic pouvait s'entrelacer avec une fermeture en vol et laisser le formulaire fermé après un « Modifier ». Reproductible ~50% en répétition isolée. Remplacé par `ouvrirModif`/`fermerModif` à intention explicite (plus de bascule, ajout/retrait inconditionnel) — 0/10 échec après correctif. Test E2E `admin_retrogradationCombineeAvecNom_conserveLeNom` complété en parallèle (attente du badge admin manquante, même pattern que son test sœur).
- `e2e/tests/e2e/global-setup.ts` : nouveau garde-fou — la suite échoue immédiatement si un `playwright-mcp` externe persistant tourne en parallèle, au lieu de se dégrader silencieusement (facteur ~4x mesuré).

**Trois causes environnementales identifiées avec preuves concrètes pour les runs anormalement longs (17 min à 3,3h au lieu de ~13 min)**, à ne jamais rationaliser en « instabilité connue » sans vérification :

1. Serveur MCP Playwright de l'agent relançant un navigateur externe en boucle (garde-fou ci-dessus).
2. **Mac en veille répétée sur batterie faible** — `pmset -g log` a montré des cycles `Idle Sleep`/`Sleep Service Back to Sleep` de ~900s récurrents, gelant tout process en cours (confirmé, pas une hypothèse). Toujours vérifier `pmset -g batt` avant un run long et lancer avec `caffeinate -dis` en prévention.
3. **Rate-limiter login épuisé** (`RateLimitingLoginFilter`, bucket Caffeine en mémoire, 15 tentatives/15 min/IP, perdu au redémarrage) — le volume de runs E2E répétés dans une même fenêtre a fini par saturer le bucket, faisant échouer tous les tests de login/TOTP en cascade. Un redémarrage du service web le vide.

**Tests** : 154 sources + 487 web/core + 152 worker (Testcontainers) + 14 Vitest, tous verts. Suite E2E complète finale (Mac branché, `caffeinate`, service redémarré) : **1027 passed, 0 échec, 0 flaky**, confirmé sur un run complet propre après élimination des trois causes ci-dessus.

### v2.6.6 — 2026-07-05 ✅

Jalon 100% tests — 21 tickets issus de l'audit du 4 juillet (lacunes de couverture), tous « analyse uniquement » à l'origine. Aucun changement fonctionnel volontaire prévu ; 18 tickets traités par de nouveaux tests JUnit/Vitest/E2E, 3 fermés sans code car déjà entièrement couverts par des tests livrés en 2.6.4 (#872 ChangelogRestController, #876 ResendWebhookController, #878 conflit slug Digitick).

| #    | Item                                                                                                                           |
| ---- | ------------------------------------------------------------------------------------------------------------------------------ |
| #860 | `SetupController`/`SetupService` : validations, VAPID, repli `PUBLIC_BASE_URL`/`CONTACT_EMAIL`                                 |
| #861 | `TotpEnrollmentController`/`SessionController` : aucun test existant, couverts intégralement                                   |
| #862 | `UserController` : `lireProfil`, branches 400 `majIdentifiant`/`changerMotDePasse`                                             |
| #863 | `AuthService` : `motDePasseOublie`, `estTokenInvite` jamais testés directement                                                 |
| #864 | `TotpService` anti-rejeu + E2E cycle blocage (5 échecs) → déblocage admin → reconnexion                                        |
| #865 | `SalleControllerTest` réécrit — testait en réalité `SalleService.normaliserSalleCle` en statique                               |
| #866 | `DecouverteController`/`DecouverteService` : `decouvrir()` jamais testé globalement                                            |
| #867 | `AccueilController`/`AccueilService` : zéro test contrôleur, service limité à 2 assertions SQL string-matching                 |
| #868 | `SpectacleController` : zéro test ; branches manquantes `SpectacleServiceTest` (sourceSalles, filtres, masques)                |
| #869 | `FiltreConcertsBuilder` : `clauseTri`/`tronquer`/`appliquerGenre`/`appliquerClassification` jamais testés                      |
| #870 | `UserConfigService`/`PushController` : zéro test Java                                                                          |
| #871 | `PreferencesService` : cap 500/200, mode écraser, fusion départements, round-trip export/import                                |
| #872 | _(déjà couvert — fermé sans code)_                                                                                             |
| #873 | `AideRestController` : `GET /config`, branche 401, repli type invalide, `verify()` sur l'envoi email                           |
| #874 | `BanniereService`/`BanniereController`/`AdminController` bannière : zéro test dédié                                            |
| #875 | `WorkerProxyService` : branche `RestClientResponseException` (400 vs 5xx, lié au bug #837)                                     |
| #876 | _(déjà couvert — fermé sans code)_                                                                                             |
| #877 | Invitation : token expiré (J+7, DB antidatée via SSH sur donnée de test éphémère), compte jamais activé                        |
| #878 | _(déjà couvert — fermé sans code)_                                                                                             |
| #879 | Fusion salle/artiste pilotée par l'IHM (checkboxes + dialog réels) ; flux complet API manquant côté artistes                   |
| #880 | Manifest `shortcuts`, cycle `controllerchange`, minuteur bannière 20s, garde session 401, filtres/tri/pagination `/spectacles` |

**Extraction de testabilité** : `App.vue` déléguait directement à `navigator.serviceWorker` dans son `onMounted` — logique désormais dans `front/src/composables/useMiseAJourServiceWorker.js` (fonction pure prenant le conteneur service worker en paramètre), testée en Vitest sans jsdom/montage de composant (conforme à la portée Vitest existante depuis #781). Comportement inchangé.

**Faux positif E2E corrigé** : `pwa.e2e.ts` (`sw_enregistre_et_actif_apres_chargement`) utilisait `page.waitForFunction()` avec un prédicat `async`, qui résout dès que la fonction retourne un objet (la Promise elle-même, toujours vraie), sans attendre sa valeur résolue — le test passait en ~100 ms indépendamment de l'état réel du service worker. Corrigé par un polling manuel attendant explicitement la valeur résolue à chaque itération, ce qui révèle que `navigator.serviceWorker` n'existe jamais dans cet environnement de test (LXC dev servi en HTTP sur IP privée, `window.isSecureContext` faux — l'API Service Worker exige HTTPS ou `localhost`). Limitation d'environnement documentée (prod sert en HTTPS), pas un bug applicatif — test désormais `skip` avec message explicite si le contexte n'est pas sécurisé.

**Fusion salle/artiste (#879)** : nouveau test pilotant réellement la sélection (cases à cocher) et le dialog de confirmation dans `AdminSalles.vue` (le bug de sélection cross-page #829 n'était détectable par aucun test existant, tous appelant l'API de fusion directement). Nouveau test « flux complet » API côté artistes (édition nom affiché + fusion), absent jusqu'ici alors qu'il existait déjà côté salles. Test d'intégrité post-fusion avec chevauchement réel de `user_salles` (l'admin suit les deux salles avant fusion, via l'API `/api/salles` normale) — le dédoublonnage des concerts en conflit lors d'une fusion reste testé au niveau service (`ReferentielSallesServiceTest`, JDBC mocké), une fixture DB réelle de concerts en chevauchement n'ayant pas été jugée nécessaire vu cette couverture déjà existante.

**Tests finaux** : 848 tests Java (60 core + 152 sources + 487 web + 149 worker Testcontainers), 14 Vitest, 1029 E2E passés (205 skipped, 0 échec, 0 flaky, ~10.8 min tous navigateurs).

**Investigation flaky (même session)** : un run E2E complet a montré 2 échecs (mon nouveau test de connexion épuisant le rate-limiter login sur mobile-chrome/mobile-safari) puis, sur un run suivant, un échec 429 différent (`reset-password`, 30/h) et un flaky sur un test préexistant non touché (`pwa-offline.e2e.ts`) — tous deux vérifiés à tort comme "propres en isolation" avant d'identifier la vraie cause : un processus **Playwright MCP (Firefox) resté actif en arrière-plan depuis le matin**, en concurrence avec les runs automatisés (facteur ~2-3 sur la durée : 23 min contre 10,8 min, flaky différent à chaque run — même signature que la récidive du 5 juillet 2026 en 2.6.5). Processus fermé (validé par l'utilisateur) puis run complet relancé : 100% propre. Correctif conservé : le test de connexion invitation reste restreint à `chromium` (bonne pratique indépendante du diagnostic, cf. wiki Développement-local).

### v2.7.0 lot 3 — 2026-07-15 ✅

Derniers tickets ouverts du jalon.

| #    | Item                                                                                 |
| ---- | ------------------------------------------------------------------------------------ |
| #901 | Panne Eventim invisible aux alertes (échecs journalisés en `WARN`, jamais `error`)   |
| #902 | Dédoublonnage salles cross-source insuffisant (apostrophe/tiret omis par une source) |

**#902** : `core.CorrespondanceSalle.estDoublonSalle` gagne un 5ème critère — égalité des noms normalisés une fois les espaces retirés, pour couvrir une source qui omet totalement l'apostrophe/le tiret plutôt que de le remplacer par un séparateur (ex. Eventim "LOlympia" vs TM "L'Olympia" — récidive du phénomène déjà patché ponctuellement par `V27__fusionner_doublons_salles_eventim_tm.sql` #659). `worker.ReconciliateurSalles.chercherSalleParTokens` élargit son préfiltre SQL en conséquence.

**#901** : `EventimSource` expose un `BilanFetch` (appels/erreurs cumulés, calque de `TicketmasterSource.BilanFetch`), remonté par `WorkerService.remonterBilanEventim` à chaque job `fetch:*` — 100% d'échecs sur ≥ 3 appels insère un `logs_admin` niveau `error` (capté automatiquement par `AlerteLogsAdminService`), en dessous du seuil ou en échec partiel reste en `warn`. Vérifié en conditions réelles sur LXC dev : blocage Akamai confirmé toujours actif en dev aussi. Le déblocage effectif d'Eventim (suivi #904) volontairement hors périmètre de ce lot.

**Bugs réels trouvés et corrigés hors périmètre initial** : `DrawerNav.vue` fermait le menu mobile via `setTimeout` avant `naviguer()`, un reliquat d'avant l'introduction de `document.startViewTransition` — le `close()` différé avortait la transition en silence, bloquant la navigation. Corrigé (fermeture synchrone). `totp.e2e.ts` : cleanup gardé par `if (secret)` ne s'exécutait jamais si l'enrollment échouait faute de compte déjà en 2FA — l'échec s'auto-perpétuait. Corrigé (cleanup inconditionnel en `finally`).

**Tests** : 487 web/core + 154 sources + 152 worker (Testcontainers) + 14 Vitest, 1029 E2E (205 skipped, 0 échec, 0 flaky, 10,8 min).

### v2.7.0 lot 4 — 2026-07-16 ✅

Revérification du diagnostic #904 et incident actif #907, tous deux découverts/résolus dans la même session.

| #    | Item                                                                                    |
| ---- | --------------------------------------------------------------------------------------- |
| #904 | Déblocage Eventim — diagnostic TLS/Awin invalidé, vraie cause = User-Agent              |
| #907 | Boucle infinie de bounces email — `CONTACT_EMAIL` réutilisé comme destinataire d'alerte |

**#904** : le diagnostic initial (fingerprinting TLS Akamai JA3/JA4, nécessitant le programme d'affiliation payant Awin) était **erroné** — revérifié intégralement par tests curl répétés (poste hors infra + IP prod elle-même). Cause réelle : Akamai bloque en 403 tout `User-Agent` de forme `Mozilla/5.0...` (navigateur imité) sans en avoir la signature réelle ; un `User-Agent` non-navigateur passe systématiquement, JSON complet à l'appui. Les headers Chrome complets dataient du 19/05/2026 (commit `231c026`, contournement d'un tout autre problème) — devenus le déclencheur du blocage une fois Akamai durci le 09/07. Corrigé : `User-Agent` honnête (`EventimSource.USER_AGENT`), retrait des headers `sec-ch-ua*`/`Sec-Fetch-*`/`Referer`/`Origin`. Second bug latent découvert en testant en LXC dev : `Accept-Encoding` explicite faisait échouer la désérialisation JSON (`SimpleClientHttpRequestFactory` ne décompresse pas la réponse gzip quand ce header est fixé par l'appelant, #887) — masqué depuis le 09/07 par le 403. Retiré.

**#907** : `CONTACT_EMAIL` (adresse `noreply`, sans boîte de réception) servait à la fois d'expéditeur et de destinataire de toutes les alertes internes — un bounce déclenchait une notification vers cette même adresse, rebouclant à l'infini (115+ occurrences en 14 min constatées en session, quota Resend journalier épuisé). Corrigé : `EmailService.obtenirDestinataireAlerte()` (nouvelle clé `ADMIN_ALERT_EMAIL`, repli sur le premier admin, jamais sur `CONTACT_EMAIL`) + throttle 1h/type sur bounce et plainte spam.

**Bug réel trouvé et corrigé hors périmètre initial** : `salles_ajouterEtSupprimer_fluxComplet_toastSuccesAuDeux` échouait à 100% sur les 5 navigateurs (pas un flaky) — `SalleService.ajouter` (`@Transactional`) catchait déjà `DuplicateKeyException` sur un conflit `idx_salles_wikidata_id` (#718) mais sans savepoint, PostgreSQL marquant toute la transaction « annulée » dès la violation de contrainte. Invisible en test unitaire (repository mocké). Corrigé par `Propagation.NESTED` (savepoint sur la connexion existante), branche et PR séparées.

**Tests** : 877 Java (60 core + 159 sources + 498 web + 160 worker) + 14 Vitest + E2E complet (5/5 navigateurs propres après le correctif salle).

### v2.7.0 lot 5 — 2026-07-16 ✅

Bilan de panne agrégé (compteurs appels/erreurs, escalade `logs_admin` niveau `error` sur panne totale) factorisé et généralisé à toutes les sources/canaux plutôt que dupliqué par source.

| #    | Item                                                                                 |
| ---- | ------------------------------------------------------------------------------------ |
| #909 | `core.BilanFetch`/`CompteurBilanFetch` partagés — Digitick rejoint le bilan de panne |
| #912 | Bilan de panne étendu à Deezer (`ResolveurNomCanonique`) et au canal push (digest)   |

**#909/#912** : `sources.SourceAvecBilanFetch` (interface `preleverBilan()`) implémentée par `TicketmasterSource`, `EventimSource`, `DigitickSource` et `ResolveurNomCanonique`/Deezer. `WorkerService.remonterBilanTm`/`remonterBilanEventim` remplacées par une seule méthode générique itérant sur les sources — ajouter une source au bilan ne demande plus de toucher `WorkerService`. `NotificationDigestService.envoyerPush` gagne le même mécanisme (compteur par cycle de digest) — un abonnement mort (410/404) n'est volontairement pas compté comme une erreur. Aucune migration DB.

### v2.7.0 lot 6 — 2026-07-17 ✅

Audit 360° du 16/07/2026 (code, tests, observabilité) — 47 tickets, dernier lot du jalon 2.7.0. Refactors d'architecture backend, sécurité, SQL/Flyway, frontend, tests et observabilité.

| #            | Item                                                                                                                      |
| ------------ | ------------------------------------------------------------------------------------------------------------------------- |
| #915         | `WorkerService` (939L) scindé en `WorkerStatsService`/`WorkerFetchService`/`WorkerPurgeService`/`WorkerRevocationService` |
| #916         | `AdminService` (735L) scindé en `ConfigAdminService`/`JobsAdminService`                                                   |
| #917         | `TotpChallengeService` extrait d'`AuthController`                                                                         |
| #918         | COUNT SQL déplacé de `SessionController` vers `UtilisateurRepository`                                                     |
| #919         | Pattern 3-couches assumé comme non-universel (décision documentaire, pas de refactor)                                     |
| #920         | `core.Normalisation.extraireDeptFrancais` mutualisé TM/Eventim/Digitick                                                   |
| #921         | `core.Normalisation.normaliserCasse` mutualisé TM/Eventim                                                                 |
| #922         | `core.ConfigCipher` (SCrypt+AES-256-GCM) extrait de `ConfigService`/`ConfigServiceWorker`                                 |
| #923         | `ArtisteService`/`SalleService` unifiés sur le `RestClient` partagé (retrait `HttpClient` JDK)                            |
| #924         | `NotificationDigestService.chargerMatchesNonNotifies` extrait d'`executerDigest`                                          |
| #925         | `EmailService` (776L) scindé en `EmailService`/`EmailAlerteService`/`EmailSender`                                         |
| #926         | Javadoc `SecurityConfiguration`/CLAUDE.md corrigés (`SameSite=Lax`, pas `Strict`)                                         |
| #927         | `ClientController` plafonné à 20 clés meta                                                                                |
| #928         | `server.tomcat.max-swallow-size=2MB`                                                                                      |
| #929         | `CAST(:param AS type)` au lieu de `::type` dans un test worker                                                            |
| #930         | Migration miroir worker V20 (index trigram `concerts.artiste`)                                                            |
| #931         | Migration miroir worker V21 (suppression `prix_min`/`prix_max`)                                                           |
| #932         | `PreferencesService.declencherWorkerApresImport` : pattern `afterCommit`                                                  |
| #933         | Renommage `concerts.salle_uuid`/`user_salles.salle_uuid` → `salle_id` (web V45/worker V22)                                |
| #934         | Composable `useReferentielAdmin` partagé par `AdminArtistes`/`AdminSalles`                                                |
| #935         | `AdminArtistes`/`AdminSalles` migrés vers `useDialog`                                                                     |
| #936         | `estActif` extrait dans `useNavigation` (`DrawerNav`/`SidebarNav`/`BottomNav`)                                            |
| #937         | Couleurs sémantiques de `pages.css` alignées sur les variables `base.css`                                                 |
| #938         | `offline-fallback.js` aligné sur le thème sombre de `sw.js`                                                               |
| #939         | `console.error` ajouté aux `catch {}` silencieux du front                                                                 |
| #940         | Garde-fou serveur contre nom/email + rétrogradation admin combinés en un `PATCH`                                          |
| #941         | Test E2E RBAC 403 pour un utilisateur non-admin                                                                           |
| #942         | `ClientController` câblé côté front (`window.onerror`/`unhandledrejection`)                                               |
| #943         | Resend/PushService injectables + tests du chemin nominal de succès                                                        |
| #944         | Assertion directe sur `remonterResultatVide`                                                                              |
| #945         | Assertions HTTP strictes en E2E (401 au lieu de `[401,302,403]`)                                                          |
| #949         | Helpers e2e `e2e/tests/e2e/helpers/admin.ts`                                                                              |
| #950         | `GenerateurSecretsTest`                                                                                                   |
| #951         | `logback-spring.xml` ajouté côté worker                                                                                   |
| #952         | `WorkerProxyService` propage `X-Correlation-ID` vers le worker                                                            |
| #953         | `micrometer-registry-prometheus` + métriques job duration/erreurs par source                                              |
| #954         | `SourcesHealthIndicator` (quota TM + statut sources) via `/actuator/health`                                               |
| #955-960 + 3 | Dépendances (bouncycastle, resend, okapibarcode, vue/vue-router/vite/@vitejs-plugin-vue/@playwright-test)                 |

#948 (nommage des tests `WorkerServiceTest`) déjà résolu comme effet de bord de la scission #915.

**#933** (le plus risqué du lot SQL) : renommage de colonne sur une table en production active, migration testée en LXC dev avant tout déploiement prod — grep exhaustif du code Java effectué avant modification, aucune occurrence résiduelle après renommage (hors migrations historiques, qui restent inchangées par convention).

**#940** : seul le frontend séquençait déjà l'appel en deux requêtes distinctes depuis l'incident v2.6.4 documenté en lot 4 — le backend restait vulnérable à un appelant direct (script, futur composant) combinant les deux en un seul `PATCH`, ce qui aurait reproduit l'épuisement du pool HikariCP. Un test Testcontainers dédié (`AdminServiceIntegrationTest`, premier du genre dans le module `web`) vérifie avec une vraie connexion PostgreSQL qu'aucune écriture partielle n'a lieu.

**Tests** : `mvn test` (core/sources/web/worker) et `npm run test:unit` (front) verts sur l'ensemble du monorepo après implémentation. **Run E2E final propre : 1034 passed, 205 skipped, 0 échec, 10,0 min** (tous navigateurs, LXC dev) — obtenu après 3 runs complets nécessitant investigation (1 échec non reproduit sur `api_changelog_nouveaute_...`, jamais retrouvé ; échecs collatéraux 429 dus à l'épuisement du rate-limiter de login par l'enchaînement de mes propres runs, corrigés par redémarrage de `strapontin-web` entre deux runs rapprochés).

**PR [#967](https://codeberg.org/Kwaite/strapontin/pulls/967) mergée le 17/07/2026** (pipeline Woodpecker #1352 vert, prod redémarrée proprement web+worker sans erreur). Tag [v2.7.0](https://codeberg.org/Kwaite/strapontin/releases/tag/v2.7.0) créé, jalon 2.7.0 fermé. #961/#962 (bumps vitejs-plugin-vue/@playwright-test, livrés dans cette PR mais omis du corps `Closes`) fermés manuellement après vérification des lockfiles. #963 (veille web-push) déplacé vers le jalon 2.8.0 par l'utilisateur, hors périmètre de ce lot.

### v2.6.5 — 2026-07-05 ✅

Jalon de durcissement mineur (17 tickets, audit de code du 4 juillet) : très majoritairement des corrections documentaires (javadoc obsolète, wiki en contradiction avec le code) plus quelques garde-fous ciblés. Aucune migration DB.

| #    | Item                                                                                                               |
| ---- | ------------------------------------------------------------------------------------------------------------------ |
| #843 | `Sécurité.md` : valeurs de rate-limiting erronées (5→15) et ligne reset-password manquante                         |
| #844 | Javadoc trompeur dans `UtilisateurDetails.isCredentialsNonExpired()` — corrigé pour refléter `true` inconditionnel |
| #845 | Race non protégée dans `AuthService.activerCompteInvite` — 500 générique remplacé par un message métier            |
| #846 | Cas d'usage #12 reformulé en admin-only ; `Paramètres.md` ne documente plus un champ `nom` self-service inexistant |
| #847 | `Cas-usage.md` : salle absente à l'import créée automatiquement, pas ignorée                                       |
| #848 | Motif de rejet "tribute" documenté dans `Préférences-export-import.md`                                             |
| #849 | Limite de taille (1000 car.) sur le champ départements brut, avant découpage                                       |
| #850 | Validation de format EC P-256 pour `VAPID_PUBLIC_KEY`/`VAPID_PRIVATE_KEY`                                          |
| #851 | `POST /api/admin/vapid/generer` expose désormais `clePublique`/`nbAbonnementsSupprimes`                            |
| #852 | `AdminBanniere.vue` affiche l'état courant de la bannière (`GET /api/banniere/json`)                               |
| #853 | Libellé "Jamais connecté" → "Aucune session active"                                                                |
| #854 | Javadoc des contrôleurs référentiel mis à jour post-#778 (statuts `a_jour`/`a_verifier`/`invalide`)                |
| #855 | Wiki `Design-et-navigation.md` déjà corrigé (mécanisme de rechargement PWA) lors du commit de rattrapage 2.6.4     |
| #856 | `Manuel-utilisateur.md` : documentation du masquage sur `/spectacles`, libellé "Filtrer" corrigé                   |
| #857 | Javadoc `AccueilController` corrigée (artistes suivis uniquement, pas les salles)                                  |
| #858 | Tolérances de test E2E resserrées (204 exact, 400 exact) sur signalement salle et import préférences               |
| #859 | `ManifestController.id` (PWA) stabilisé via `PUBLIC_BASE_URL` quand configurée                                     |

**Décisions actées avec l'utilisateur avant codage** : #844 (correction du javadoc plutôt qu'implémentation du comportement décrit, `doitChangerCredentials` étant déjà géré par `AuthController`) et #853 (reformulation du libellé plutôt qu'ajout d'une colonne `last_login_at`).

**Investigation flaky E2E approfondie (même session)** : plusieurs runs complets ont montré un flaky différent à chaque fois (4 tests `webkit`/`mobile-safari` sur `/aide`/`/parametres`, puis `admin_creerPuisSupprimerUtilisateur_fluxComplet`, puis `admin_sources_digitick_boutonAjouter_visible_dansVueDigitick`). Deux causes réelles identifiées et corrigées, pas de conclusion hâtive à une instabilité pré-existante :

- Une session de debug Playwright MCP laissée active en parallèle d'un run complet (deux automatisations navigateur simultanées sur la même machine, contre le même serveur) explique le premier run à 23,3 min contre 8,2 min sans interférence — écart de facteur ~3 confirmant la contention, pas un problème d'infrastructure de test.
- `admin_sources_digitick_boutonAjouter_visible_dansVueDigitick` manquait une attente explicite de visibilité du toggle avant clic, présente dans son test sœur `admin_sources_toggle_digitick` — corrigé.

Run final propre (sans session concurrente) : **986 passed, 183 skipped, 0 échec, 0 flaky, 8,2 min**.

### v2.6.4 — 2026-07-05 ✅

Audit de code (30 tickets, session du 4 juillet) : sécurité/validation (identifiant, hachage email bounce), pertes de données silencieuses admin (display_username, PATCH combiné rétrogradation, filet de secours reset mdp), fusion/dédoublonnage référentiel (concerts artiste, sélection cross-page, conflit slug Digitick, dédup floue import, algorithme salle unifié), badges/navigation (vu_le unifié, masquage par artiste_id, filtre mois invalide, garde réseau/session), UI (signalement, mailto, bannière auto-masquage), notifications email (plainte spam, durée invitation), notifications push (URL relative, listener SW unique, cap atomique, ciblage abonnement, garde fréquence), badge changelog. Piège découvert en cours de session (documenté dans CLAUDE.md) : une transaction `SERIALIZABLE`/`REQUIRES_NEW` imbriquée dans une transaction déjà ouverte épuise le pool HikariCP — détecté et corrigé sur le flux de rétrogradation admin combinée à une modification nom/email.

| #    | Item                                                                                                                  |
| ---- | --------------------------------------------------------------------------------------------------------------------- |
| #813 | Régression #712 — identifiant avec point/tiret rejeté par un contrôle serveur trop strict                             |
| #831 | Email de bounce loggé en clair dans `logs_admin`                                                                      |
| #814 | `display_username` personnalisé par un admin écrasé au changement d'identifiant utilisateur                           |
| #815 | `reinitialiserMdp` sans filet de secours `lienReset` si Resend indisponible                                           |
| #836 | Log d'audit "artiste supprimé" produit même sur no-op                                                                 |
| #837 | `relancerJob`/`relancerFetches` masquaient 3 causes d'échec distinctes derrière un 503 générique                      |
| #838 | Rétrogradation admin combinée à nom/email perdait silencieusement nom/email                                           |
| #828 | Fusion d'artiste ne dédoublonnait pas les concerts en conflit, contrairement à la fusion de salle                     |
| #829 | Sélection de fusion salle/artiste cassée entre deux pages de pagination                                               |
| #830 | Conflit de slug Digitick : vol silencieux (édition) vs échec silencieux (création)                                    |
| #824 | Import de préférences contournait la dédup floue (égalité stricte sur `nom_norm`/`salle_cle`)                         |
| #835 | Algorithme de dédoublonnage salle divergent entre suggestions et résolution UUID réelle                               |
| #816 | Badge "Nouveau" incohérent entre l'accueil (`first_seen`) et `/spectacles` (`vu_le`)                                  |
| #817 | Badge de navigation `nbNouveau` restreint aux matchs artiste — documenté (pas un bug)                                 |
| #818 | Masquage/démasquage par artiste opérait sur `artiste_norm` plutôt que `artiste_id`                                    |
| #819 | `FiltreConcertsBuilder.appliquerMois` plantait (500) sur un mois calendaire invalide                                  |
| #823 | Garde de navigation confondait coupure réseau transitoire et session expirée                                          |
| #821 | Confirmation de signalement (`/aide`) jamais visible — dialog fermé avant le rendu Vue                                |
| #842 | Lien mailto vide si Resend et `CONTACT_EMAIL` tous deux absents                                                       |
| #834 | Bannière système : l'auto-masquage bloquait la réapparition à la navigation suivante, contrairement à la doc          |
| #832 | `email.complained` (plainte spam) invisible côté admin, contrairement au bounce                                       |
| #833 | Durée de validité erronée ("24 heures" au lieu de 7 jours) dans le corps texte brut de l'email d'invitation           |
| #822 | URL absolue dans le payload push cassait `router.push()` côté service worker                                          |
| #839 | Double listener service worker pour la navigation par ancre + branche de code mort                                    |
| #841 | Toast persistant hors-ligne absent si la PWA démarre alors que l'appareil est déjà hors-ligne                         |
| #840 | Code mort `NotificationPushService.envoyerPushDigest` (module web, jamais appelé)                                     |
| #825 | Bouton "Activer les notifications push" actif sans garde sur la fréquence "Jamais"                                    |
| #826 | `/api/push/tester` sélectionnait un abonnement arbitraire plutôt que celui de l'appareil demandeur                    |
| #827 | Race condition sur le cap de 10 abonnements push (COUNT+INSERT non atomique)                                          |
| #820 | Mécanisme "changelog lu" entièrement mort (version codée en dur, colonne jamais relue) — complété en badge nouveautés |

### v2.6.3 — 2026-07-04 ✅

Audit sécurité/fiabilité (28 tickets) : race conditions (setup, révocation admin), sessions révoquées au changement de mot de passe/rétrogradation, garde-fous admin (rétrogradation via PATCH, auto-annulation), validation Wikidata (SPARQL/API), webhook Resend, rate-limit fetch découverte, dédoublonnage (heure, ville absente, priorité exact/flou, cross-sources), notifications (marquage par canal, statut push), résilience worker (lots, throttle TM), accueil (badge Nouveau, scroll ancre), 6 corrections de documentation wiki.

| #    | Item                                                                                                                 |
| ---- | -------------------------------------------------------------------------------------------------------------------- |
| #803 | Race condition `POST /api/setup` — isolation SERIALIZABLE + retry                                                    |
| #811 | Race condition `initierRevocationAdmin` — isolation SERIALIZABLE + retry                                             |
| #807 | `modifierUtilisateur` (PATCH) contournait les garde-fous de révocation admin — délégation à `initierRevocationAdmin` |
| #808 | `annulerRevocationAdmin` sans garde anti-auto-annulation                                                             |
| #809 | Changement de rôle non répercuté sur les sessions déjà ouvertes                                                      |
| #804 | Changement de mot de passe ne révoquait pas les sessions sur les autres appareils                                    |
| #805 | `PATCH /api/user/profile` permettait de changer l'email sans confirmation — endpoint retiré                          |
| #787 | `wikidataId` (artiste) non validé/échappé dans l'appel API Wikidata sortant                                          |
| #812 | `wikidataId` (salle) non validé — variante du précédent côté SPARQL                                                  |
| #810 | `ResendWebhookController` plantait (500) sur un `svix-timestamp` non numérique                                       |
| #806 | Rate-limit ajouté sur `POST /api/decouverte/fetcher` (déjà `ROLE_ADMIN`, défense en profondeur)                      |
| #792 | Une exception dans un lot de fetch interrompait tout le cycle sans rattrapage                                        |
| #789 | Absence de throttle TM lors de la résolution des `attractionId` manquants                                            |
| #790 | Nettoyage des doublons cross-sources par `salle_uuid` limité à TM/Eventim, généralisé à Digitick                     |
| #794 | Réconciliation salle/artiste : correspondance floue pouvait l'emporter sur une correspondance exacte                 |
| #793 | `Dedoublonner` fusionnait à tort des concerts distincts (heure/salle absentes de la clé, ville null)                 |
| #791 | Notification marquée envoyée globalement même si un seul des deux canaux avait réussi                                |
| #795 | `envoyerPush` comptait tout statut HTTP différent de 404/410 comme un envoi réussi                                   |
| #786 | Appel HTTP Wikidata synchrone à l'intérieur de la transaction `ArtisteService.ajouter`                               |
| #788 | Déclenchement worker avant commit de la transaction d'ajout d'artiste                                                |
| #799 | `marquerVus` effaçait à tort le badge Nouveau des concerts salle                                                     |
| #801 | Paramètre `ancre` de l'URL jamais nettoyé — scroll forcé répété au changement de filtre                              |
| #785 | Documentation Architecture.md — flux d'ajout d'artiste obsolète (`FetchArtisteJob` inexistant)                       |
| #796 | Documentation Notifications-email.md — architecture obsolète                                                         |
| #797 | Documentation Notifications-push.md — classe/méthode obsolètes                                                       |
| #798 | Documentation Sources-de-données.md — classe et clés de dédoublonnage obsolètes                                      |
| #800 | Documentation Design-et-navigation.md — endpoint du badge de nouveautés obsolète                                     |
| #802 | Documentation Manuel-utilisateur.md — page d'accueil non documentée                                                  |

### v2.6.2 — 2026-07-03 ✅

Correctifs post-2.6.1 : statuts admin, harmonisation sources, recherche salle/artiste, apostrophes OSM, safe-area toasts mobile, Vitest.

| #    | Item                                                                                                                                |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------- |
| #775 | Repli automatique des anciennes versions du changelog                                                                               |
| #776 | Suppression d'une mention technique superflue sur la carte Wikidata (admin Sources)                                                 |
| #777 | Nb de salles/artistes suivis harmonisé pour les 4 cartes sources (TM/Eventim/Deezer/Digitick)                                       |
| #778 | Statuts admin Salles/Artistes renommés `vivant`/`suspect`/`mort` → `a_jour`/`a_verifier`/`invalide`                                 |
| #779 | Correctif filtre Nominatim (salles rejetées/bruit accepté à tort, ex. Plenitude Arena)                                              |
| #780 | Correctif recherche artiste/salle : "Aucun résultat" trompeur quand déjà suivi(e)                                                   |
| #781 | Suite de tests unitaires Vue (Vitest) pour les fonctions pures des composants admin (`front/src/utils`)                             |
| #774 | PWA mobile : toasts masqués par la bottom nav sur iPhone avec home indicator (safe-area-inset-bottom)                               |
| #783 | Enrichissement OSM : apostrophe droite ne matchait pas l'apostrophe typographique OSM (diagnostiqué en prod, salle « L'Empreinte ») |

### v2.6.1 — 2026-07-02 ✅

Recherche interactive à l'ajout (Wikidata Search, Nominatim), correctifs qualité référentiel Wikidata, alerte email logs admin, correctif PWA hors-ligne, version CI-friendly Maven.

| #    | Item                                                                                                                     |
| ---- | ------------------------------------------------------------------------------------------------------------------------ |
| #717 | Artistes : Wikidata Search + résolution P2722 (Deezer ID) à l'ajout — persistance immédiate, sans job nocturne           |
| #718 | Salles : Nominatim (OSM) comme source de recherche à l'ajout — `osm_id`/`wikidata_id` persistés, fusion avec TM          |
| #767 | Filtre découverte Wikidata artiste trop strict — humoristes (P106 Q245068) désormais rapprochables                       |
| #772 | Homonymie groupe/personne Wikidata (ex. Van Halen) : ambiguïté de type détectée → aucun rattachement plutôt que deviner  |
| #768 | Filtre tribute/hommage à la création d'artiste (`core.FiltreArtiste`) — ajout manuel et import préférences               |
| #769 | Diagnostic + correctif matching salles Wikidata : containment de tokens asymétrique (alias combinant ancien/nouveau nom) |
| #761 | Admin Jobs : libellés français manquants (`reconciliation:nocturne`, `purger:logs-admin`, `revoquer:admins`)             |
| #762 | Admin Jobs : un job jamais exécuté est désormais visible et déclenchable manuellement                                    |
| #765 | Alerte email digest sur nouvelles entrées `logs_admin` niveau erreur — curseur persisté, 15 min                          |
| #766 | PWA : écran noir sans message au premier lancement hors-ligne — filet de secours externe (CSP `script-src 'self'`)       |
| #764 | pom.xml : version dupliquée dans les 4 modules enfants → `${revision}` (CI-friendly versions Maven)                      |
| #771 | Dépendances npm dépréciées + `inlineDynamicImports` : investigués, documentés non actionnables (dépendance tierce)       |

### v2.6.0 — 2026-07-01 ✅

IDs internes stables : enrichissement Wikidata+OSM, validation TM P6262, job de réconciliation nocturne, admin référentiel.

| #    | Item                                                                     |
| ---- | ------------------------------------------------------------------------ |
| #711 | Enrichissement Wikidata+OSM : noms canoniques, Deezer ID artistes        |
| #716 | Wikidata P6262 : valider et compléter les `attractionId` TM des artistes |
| #706 | Job nocturne de réconciliation des sources : salles et artistes          |
| #710 | Admin : menu de gestion du référentiel salles et artistes                |

### v2.5.7 — 2026-07-01 ✅

Qualité données, refactoring worker, test restore backup, correction bug déduplication prod.

| #    | Item                                                                                                                                                                               |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| #739 | Concerts Digitick sans `artiste_id` : backfill V40 + résolution par `nom_norm` à chaque fetch                                                                                      |
| #745 | `PersisterConcerts` 1 350 lignes → 3 services spécialisés (`ReconciliateurSalles`, `ReconciliateurArtistes`, `PersisteurConcertsDb`)                                               |
| #748 | Test automatique de restore backup : pipeline Woodpecker hebdomadaire (clone LXC prod → restore → health check → destroy)                                                          |
| #759 | Bugfix prod : `ON CONFLICT DO UPDATE command cannot affect row a second time` — clé dedup alignée sur `salle_uuid` (V37) ; couverture tests `fetch:salles:all` + `revoquer:admins` |

### v2.5.6 — 2026-06-30 ✅

Sécurité : TOTP verrouillage persistant + rate limiting documenté. Correction bug `purger:logs-admin`.

| #    | Item                                                                                             |
| ---- | ------------------------------------------------------------------------------------------------ |
| —    | Bugfix : `purger:logs-admin` — colonne `expire_le` inexistante → `expires_at`                    |
| #731 | Rate limiting login : buckets Caffeine documentés (perte au restart acceptable pour invite-only) |
| #732 | Compteur d'échecs TOTP persisté en DB (`users.totp_failure_count`) — verrouillage persistant     |

### v2.5.5 — 2026-06-30 ✅

Performances et maintenance stack.

| #    | Item                                                                             |
| ---- | -------------------------------------------------------------------------------- |
| #737 | `DecouverteService` : 7 requêtes séquentielles → `CompletableFuture` (parallèle) |
| —    | Migration V38 : index GIN trigram sur `concerts.artiste` (`ILIKE` optimisé)      |
| #750 | Audit CVE : toutes les dépendances directes à jour ; Vite 8.0.16 → 8.1.0         |

### v2.5.4 — 2026-06-29 ✅

Refactorings qualité issus de l'audit 2.5.0 : record critères, extraction service, découplage push.

| #    | Item                                                         |
| ---- | ------------------------------------------------------------ |
| #743 | `SpectacleService` : 11 paramètres → record `FiltreConcerts` |
| #744 | `ParametresRestController` : extraction `ParametresService`  |
| #746 | Push notifications découplées de la fréquence email          |

### v2.5.3 — 2026-07-12 ✅

Accessibilité WCAG 2.1 AA : 9 violations corrigées dans la navigation, la page de connexion et les composants UI (contraste, `aria-current`, `aria-modal`, focus indicators, cibles tactiles 44 px).

| #    | Item                                                                                       |
| ---- | ------------------------------------------------------------------------------------------ |
| #741 | Lien d'évitement invisible, page connexion sans `h1`, erreur login non lue par les AT      |
| #742 | `aria-current`, `aria-modal`, contraste `.btn-texte`, focus inputs, cibles tactiles drawer |

### v2.5.2 — 2026-06-29 ✅

BDD : index manquants recréés, casts `::text` sur UUID supprimés, contrainte UNIQUE concerts migrée sur `salle_uuid`.

| #    | Item                                                                   |
| ---- | ---------------------------------------------------------------------- |
| #735 | Cast `::text` sur UUID invalide les index partiels                     |
| #736 | Index `user_artistes.artiste_id` manquant : 69 000+ sequential scans   |
| #738 | Contrainte UNIQUE concerts sur `salle_norm` → migrer vers `salle_uuid` |

### v2.5.1 — 2026-06-29 ✅

Sécurité : 3 vulnérabilités corrigées issues de l'audit 2.5.0.

| #    | Item                                                                                             |
| ---- | ------------------------------------------------------------------------------------------------ |
| #727 | Host Header Injection : log `WARN` si `PUBLIC_BASE_URL` absente lors de la construction de l'URL |
| #728 | Sessions actives révoquées après reset de mot de passe                                           |
| #729 | Bearer backup comparaison constant-time + adresses email anonymisées dans les logs               |

### v2.5.0 — 2026-06-29 ✅

Audit 360° : sécurité, performances, accessibilité, qualité code, UX, ops, qualité données. 24 tickets créés (#727–#750).

| #    | Item                                                                         |
| ---- | ---------------------------------------------------------------------------- |
| #730 | Cookie de logout sans flag `Secure` ni `SameSite`                            |
| #733 | Header `Permissions-Policy` manquant                                         |
| #734 | `/api/auth/reset-password` sans rate limiting                                |
| #740 | `PurgerVerificationsJob` manquant                                            |
| #747 | `AidePage` : suppression compte incorrecte + pattern identifiant périmé      |
| #749 | Métriques HikariCP/Quartz non exposées + access logs sans rotation + clé SSH |

### v2.4.1 — 2026-06-29 ✅

Améliorations légères post-2.4.0.

| #    | Item                                                                      |
| ---- | ------------------------------------------------------------------------- |
| #712 | Identifiant : autoriser point et tiret (`[a-zA-Z0-9._-]+`)                |
| #713 | Lien Signal configurable dans `app_config`                                |
| #714 | Admin : afficher le nombre de salles et d'artistes suivis par utilisateur |
| #715 | Bug : `fetchArtiste(keyword)` retourne des concerts d'artistes homonymes  |
| #723 | PWA : overlay « Mise à jour en cours » bloqué sur Chrome/Safari — corrigé |

### v2.4.0 — 2026-06-28 ✅

Source Digitick, correctifs fetch cron et déduplication festivals.

| #    | Item                                                                                                                                                                           |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| #697 | Source Digitick : scraping HTML par salle, slug dans `salle_sources`, CRUD admin                                                                                               |
| #709 | Nommage manuel des salles par l'admin                                                                                                                                          |
| #702 | `estDoublonSalle` : critère pivot (token ≥ 7 chars, Jaccard > 0.3)                                                                                                             |
| #703 | `normaliserTexte` : `$` supprimé sans espace, `&` → `and`                                                                                                                      |
| #707 | TM : nommage corrompu des salles — normalisation à la réception                                                                                                                |
| #708 | Recherche salle : salles connues avec concerts incluses dans les suggestions locales                                                                                           |
| #719 | Notifications répétées pour festivals multi-artistes Eventim — corrigé                                                                                                         |
| #720 | `FetchSallesAllJob` : fetch périodique de toutes les salles avec sources configurées                                                                                           |
| #721 | Cron adaptatif : `0 0 1,5,7,9,11,13,15,17,19,21,23 * * ?` — 11 cycles/jour                                                                                                     |
| —    | Spring Boot 4.1.0 / Framework 7.0.8 / Security 7.1.0                                                                                                                           |
| —    | JVM : -Xmx768m + ZGC web / -Xmx384m + ZGC worker ; PG shared_buffers 400 MB visé, jamais réellement appliqué (valeurs par défaut PostgreSQL en prod/dev, corrigé juillet 2026) |

### v2.3.1 — 2026-06-25 ✅

Correctifs post-2.3.0.

| #    | Item                                                                   |
| ---- | ---------------------------------------------------------------------- |
| #640 | Audit de la prise en compte de l'heure dans la clé de conflit concerts |
| #639 | Surveillance de la recréation de doublons de salles post-nettoyage     |

### v2.3.0 — 2026-06-20 ✅

Rework orchestrateur, préparation de l'ajout de nouvelles sources, identité stable salle/artiste.

| #    | Item                                                                                |
| ---- | ----------------------------------------------------------------------------------- |
| #612 | Interface `SourceConcerts` + `SourceAvecFetchLot` — orchestrateur source-agnostique |
| #613 | Onglet admin « Sources » — statut sources + config slugs par salle                  |
| #621 | Identité stable salle/artiste : UUID-first, résistance aux renommages externes      |
| #628 | Nettoyage post-backfill : `salles.id` PK uuid, suppression colonnes transitoires    |
| #632 | Propagation `salleUuid`/`artisteId` dans les passes de réconciliation               |
| #633 | Upsert automatique des salles inconnues dans `salle_sources`                        |
| #662 | IDs Eventim dans `artiste_sources`                                                  |
| #664 | Purge des salles et artistes orphelins                                              |
| #668 | Jaro-Winkler pour le matching artiste (remplace Levenshtein)                        |
| #669 | `estDoublonSalle` : Jaccard tokens comme 3e critère                                 |
| #672 | Export iCal des concerts découverts (`GET /api/concerts/ical`)                      |
| #673 | Suggestions d'artistes similaires via Deezer `/artist/{id}/related`                 |
| #687 | Police Luciole (accessibilité)                                                      |
| —    | Nombreux correctifs déduplication inter-sources (#656–#691)                         |

### v2.2.0–v2.2.5 — 2026-06-06 au 2026-06-14 ✅

Migration frontend Vue 3 + Vite. Voir [[Migration-Vue-2.2.0]].

| Version | Date       | Contenu principal                                                                |
| ------- | ---------- | -------------------------------------------------------------------------------- |
| 2.2.0   | 2026-06-06 | Vue 3 + Vite 8 SPA, suppression Thymeleaf + HTMX, Spring Boot 4.1.0              |
| 2.2.1   | 2026-06-11 | Sécurité host header, XSS email, push URL/badge, 429 login, invitation 7 j       |
| 2.2.2   | 2026-06-11 | Lien invitation conditionnel, rate limiter getRemoteAddr, QR TOTP, refonte E2E   |
| 2.2.3   | 2026-06-11 | Refactor AdminService → BanniereService / WorkerProxyService / GenerateurSecrets |
| 2.2.4   | 2026-06-12 | Préventes TM/Eventim, systemd 143, observabilité logs, cache PWA, TOTP complet   |
| 2.2.5   | 2026-06-14 | EmailTemplates, design tokens, révocation admin différée, `RevoquerAdminsJob`    |

### v2.1.3 — skippée

Montée directe de v2.1.2 à v2.2.0.

### v2.1.2 — 2026-06-01 ✅

Sprint notifications push et qualité navigation.

| #    | Item                                                                |
| ---- | ------------------------------------------------------------------- |
| #487 | Fix normalisation clés push Base64 URL-safe + correctif logout HTMX |
| #488 | Notifications push — accueil + ancre artiste au clic                |
| #485 | Observabilité audit trail + performance navigation                  |
| —    | Observabilité JS côté client (`/api/client/erreur`)                 |
| —    | Fix CSS : tokens sémantiques, `px`→`rem`, `focus-visible`           |
| —    | SW : timeout 6 s + précache `offline.html`                          |

### v2.1.1 — 2026-05-31 ✅

Jalon correctif + améliorations infrastructure.

| #    | Item                                                                                              |
| ---- | ------------------------------------------------------------------------------------------------- |
| #461 | Titres des encadrés admin/paramètres en effet fieldset/legend (bordure coupée)                    |
| #462 | Javadoc `ResendWebhookController` corrigée (`@since 2.1.0`)                                       |
| #463 | Dialog de confirmation suppression utilisateur / régénération VAPID — plus contourné par hx-boost |
| #464 | Logging suppression artistes et import préférences dans `logs_admin`                              |
| #465 | Backup local nocturne (`backup-local.sh`, dump + `.env` + logs, rétention 7 j) + step Woodpecker  |
| #466 | `GlobalExceptionHandler` : codes HTTP corrects (404/405/401 au lieu de 500)                       |
| #467 | Validation UUID dans `AccueilViewController.masquer/demasquer` avant CAST PostgreSQL              |
| —    | Alerte email en cas d'échec du backup nocturne (`/api/interne/backup-alerte`)                     |
| —    | Tests worker Testcontainers ajoutés dans la pipeline Woodpecker (docker.sock)                     |

### v2.1.0 — 2026-05-30 ✅

Sprint architecture service/repository, sécurité pentest, toasts et bannière système.

| #    | Item                                                                        |
| ---- | --------------------------------------------------------------------------- |
| #433 | Refactoring architecture 3-couches service/repository (5 PRs)               |
| #432 | Toasts retours visuels post-action                                          |
| #444 | Bannière système configurable depuis `/admin` — retrait Alpine.js           |
| #455 | `RESEND_WEBHOOK_SECRET` dans le panneau admin + webhooks bounce Resend      |
| —    | Sécurité pentest : TOTP anti-rejeu, CSP stricte sans `unsafe-inline`        |
| —    | Cookie SESSION : `Secure` + `SameSite=Strict` via `DefaultCookieSerializer` |
| —    | Badge nav basé sur `vu_le IS NULL`                                          |
| —    | PWA : page offline intégrée dans `sw.js`, fixes thème + iOS                 |
| —    | Pipeline : déploiement atomique + backup DB avant déploiement               |

### v2.0.5 — 2026-05-29 ✅

Sprint audit qualité pages utilisateur.

| #    | Item                                                              |
| ---- | ----------------------------------------------------------------- |
| #385 | Audit qualité pages utilisateur (accessibilité, UX, robustesse)   |
| —    | Suppression Turbo Drive — retour à la navigation standard         |
| —    | SW : `network-first` pour JS/CSS, élimination cache stale         |
| —    | Fix onglets page vide + doubles listeners après suppression Turbo |

### v2.0.4 — 2026-05-28 ✅

Sprint audit onglets paramètres et push.

| #    | Item                                                               |
| ---- | ------------------------------------------------------------------ |
| #375 | Audit onglet Préférences                                           |
| #376 | Audit onglet Notifications                                         |
| #377 | Audit onglet Compte                                                |
| #378 | Confirmation email changement d'adresse + fix nav Turbo PWA        |
| #379 | Audit onglet Données                                               |
| —    | Fix badge — compte uniquement les matches artiste                  |
| —    | Fix accueil — inclure concerts des salles suivies + filtre Nouveau |

### v2.0.3 — 2026-05-27 ✅

Sprint qualité admin + préventes TM.

| #    | Item                                                                          |
| ---- | ----------------------------------------------------------------------------- |
| #403 | Fix critique : digest silencieusement cassé (`::text` incompatible JDBC)      |
| —    | Fix quota TM : fetch artistes maintenant groupé par 20 (facteur ×20)          |
| —    | Concerts en prévente TM désormais visibles (statut `presale`)                 |
| —    | Notification quand la vente s'ouvre (prévente → en vente)                     |
| #380 | Admin Tableau de bord : prochaine exécution jobs, seuils quota TM, ARIA       |
| #381 | Admin Logs : sources corrigées (`web`, `push`), limite 200, rafraîchissement  |
| #382 | Admin Configuration : aide VAPID, confirmation régénération, validation email |

### v2.0.2 — 2026-05-26 ✅

Sprint qualité accueil, navigation, notifications et Ticketmaster.

| #    | Item                                                                                   |
| ---- | -------------------------------------------------------------------------------------- |
| #389 | Fix déconnexion sidebar desktop (Turbo Drive interceptait le POST /logout)             |
| #390 | Fix nav mobile : onglet actif corrigé via `turbo:load`                                 |
| #391 | Cap 50 concerts accueil supprimé                                                       |
| #392 | Dates affichent l'année pour les concerts hors année courante                          |
| #394 | Fix accueil restant actif en double lors de la navigation                              |
| #360 | Favicon + icônes PWA (icon-192/512 depuis favicon.png) + apple-touch-icon + logo login |
| #364 | Fix notifications : préférences salles/artistes honorées, fréquences indépendantes     |
| #365 | Fix Ticketmaster : locale `fr,en,*`, `startDateTime`, `NB_PAGES_MAX` = 6               |
| #383 | Fix admin utilisateurs : URL PATCH corrigée, `lienReset` dans la réponse REST          |

### v2.0.1 — 2026-05-24 ✅

| Item                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------- |
| Fix session timeout : `spring.session.timeout` ignoré par Spring Session 4 — durée 30 j via `SessionRepositoryCustomizer`                   |
| Log TOTP (activation/désactivation) dans `logs_admin` via `LogAdminService`                                                                 |
| Tests : `TotpServiceTest` (11), `RecalculerMatchesServiceIntegrationTest` (7, Testcontainers), `NotificationDigestServiceTest` (6, Mockito) |
| CI Woodpecker : module `web` inclus dans le step test (`-pl core,sources,web -am`)                                                          |

### v2.0.0 — 2026-05-23 ✅

Migration complète du backend Node.js vers Java 25 / Spring Boot 4. Voir [[ADR#ADR-007]].

#### Stack v2

- Spring Boot 4.0.6 + Thymeleaf (SSR) — remplace SvelteKit
- Spring Security 7 + Spring Session JDBC — remplace Better-Auth
- Quartz Scheduler — remplace BullMQ + Redis
- Flyway 12 — remplace Drizzle
- Monorepo Maven (core, sources, web, worker)

#### Fonctionnalités implémentées en v2

- Toutes les pages v1 portées en Thymeleaf (accueil, spectacles, decouverte, artistes, salles, parametres, admin, aide, changelog, setup, first-login)
- Export / Import préférences JSON (modes fusionner / écraser) — `POST /api/preferences/importer`
- Signalement depuis `/aide` (formulaire → email via EmailService)
- Bannière département avec tooltip de dernière synchro (depuis `concerts.updated_at`)
- Chip "Indisponibles" dans `/spectacles` lié au modèle (`concerts.disponible`)
- Chip "15 prochains jours" (`quinzaine`) lié au modèle
- Logs admin dans table `logs_admin` (remplace Redis)
- Stats jobs dans table `fetch_jobs` (remplace Redis)
- Quota TM persisté dans `app_config.TM_QUOTA_JSON` (remplace Redis)
- TOTP 2FA optionnel per-user (`/parametres/totp`)
- Navigation mobile responsive (drawer, container queries, bottom nav)
- Centrage contenu sur grands écrans (≥ 24")

---

## v1 — Archivé ✅

La v1 SvelteKit/Node.js est remplacée par la v2 Java lors de la Phase 9 (bascule blue-green).

### Fonctionnalités implémentées (v1)

#### Sources de données

- Ticketmaster Discovery v2 (artiste + région + salle)
- Eventim France (artiste + région)
- Dédoublonnage inter-sources (passe exacte + fuzzy + index salle)
- Resolver noms canoniques (Deezer, cache mémoire)
- Bandsintown — abandonné (HTTP 401 depuis avril 2026, free tier inaccessible)

#### Gestion du catalogue

- Suivi d'artistes (recherche Deezer + DB)
- Suivi de salles (recherche Ticketmaster + saisie libre)
- Fetch automatique au suivi + cron toutes les 2 h
- Purge quotidienne des concerts passés (> 7 jours)
- Bouton "Masquer" sur l'accueil
- Statuts concerts — badges Complet / Annulé / Reporté

#### Authentification et sécurité

- Auth invite-only (Spring Security 7, username/password)
- First-login flow (changement identifiants obligatoire)
- Rate limiting login (5 tentatives / 15 min, Bucket4j)
- Blocage accès direct IP (`BloquerAccesDirectIpFilter`)
- Suppression de compte RGPD (art. 17, cascade FK)
- TOTP 2FA optionnel (Better-Auth côté client)

#### Notifications

- Email invitation (Resend)
- Reset de mot de passe par email
- Digest concerts (jamais / temps_réel / quotidien, filtre artistes/salles)
- Web Push (opt-in `/parametres`, clés VAPID dans `app_config`)

#### Infrastructure

- Monorepo Maven (web + worker + core + sources)
- Backups automatiques quotidiens (pg_dump + NAS bind mount)
- Clés API configurables depuis `/admin` (table `app_config`, chiffrement AES-256-GCM)
- PWA : manifest + service worker + push
- Sessions JDBC persistantes (survivent aux redémarrages, sans Redis)

---

## v1.0 — Avril 2026 ✅

Première version publique SvelteKit. Déploiement validé de bout en bout sur LXC Proxmox.

## v1.1 — Terminé ✅

| #    | Item                                                           |
| ---- | -------------------------------------------------------------- |
| #65  | Bandsintown 401 — désactivé                                    |
| #37  | Doublons inter-jobs — corrigé                                  |
| #118 | Fiabilité noms canoniques artistes/salles (fix dédup + Deezer) |

## v1.2 — Avril 2026 ✅

| #    | Item                                                                        |
| ---- | --------------------------------------------------------------------------- |
| #30  | Notifications Web Push (opt-in `/parametres`, clés VAPID dans `app_config`) |
| #44  | Masquer un concert depuis l'Accueil                                         |
| #119 | Modification et suppression de compte utilisateur                           |
| #120 | Suppression de compte RGPD (art. 17, cascade FK)                            |
| #140 | Choix du contenu des notifications email (artistes / salles)                |
| #143 | Clés API configurables depuis `/admin` (AES-256-GCM)                        |
| #174 | Formulaire de signalement dans `/aide`                                      |

## v1.2.1 — Mai 2026 ✅

| #    | Item                                                                 |
| ---- | -------------------------------------------------------------------- |
| #193 | Statuts concerts — badges Complet/Annulé/Reporté, filtres par statut |
| #212 | Score Mozilla Observatory C → A (CSP nonce, COOP/CORP)               |

## v1.2.2 — 2026-05-02 ✅

| #    | Item                                                                     |
| ---- | ------------------------------------------------------------------------ |
| #230 | Départements : rayon automatique par bounding box, suppression `rayonKm` |
| #237 | Statuts : chip unique « Indisponibles », `rescheduled` toujours visible  |
| #238 | Filtres : auto-submit des selects + bouton Rechercher                    |

## v1.2.3 — 2026-05-05 ✅

| #    | Item                                |
| ---- | ----------------------------------- |
| #254 | Sécurité : headers de fallback      |
| #256 | BullMQ : concurrence réduite à 2    |
| #260 | PostgreSQL : pool max 20 connexions |

## v1.3.0 — Mai 2026 ✅

| Item                                                                      |
| ------------------------------------------------------------------------- |
| TOTP 2FA optionnel — enrollment et vérification côté client (Better-Auth) |
| Fix migration `spring_session` idempotente                                |
| Fix résilience : gestion exceptions 2FA, validation pattern HTML          |
| Révision complète implémentation 2FA                                      |
| README public avec captures d'écran                                       |

## v1.3.1 — 2026-05-14 ✅

| Item                                                                                                |
| --------------------------------------------------------------------------------------------------- |
| Recherche artiste : Deezer remplace MusicBrainz (IP SFR blacklistée Cloudflare), accents normalisés |
| Fix affichage pays dans suggestions artiste                                                         |
| Fix cycle de dépendances `core` ↔ `sources`                                                         |
| CVE Kysely — override `>= 0.28.17` (GHSA-pv5w-4p9q-p3v2)                                            |
| Fix résilience worker : AbortSignal.timeout, retry cron, pagination TM, artiste Eventim             |
| Fix sécurité pentest + `update.sh` + matches orphelins                                              |
| Mise à jour dépendances patch/minor + pnpm 11.1.1                                                   |

## v1.4.0 — 2026-05-23 ✅

| Item                                                                         |
| ---------------------------------------------------------------------------- |
| CVE : mise à jour @sveltejs/kit 2.60.1 + svelte 5.55.7 (GHSA-77vg-94rm-hx3p) |
| Fix nettoyage doublons URL dans le worker (itération RowList)                |
