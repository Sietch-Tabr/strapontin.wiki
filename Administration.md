# Administration

La page `/admin` est réservée aux utilisateurs avec le rôle `admin`. Elle regroupe six sections accessibles par onglets.

## Sections

| Ancre            | Titre           | Contenu                                                                                                                   |
| ---------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `#jobs`          | Tableau de bord | Statistiques des jobs Quartz en deux sections (Fetches + Maintenance), état du worker, bouton relancer                    |
| `#sources`       | Sources         | État des sources de données + liste salles sans source (TM ni Eventim) + lieu Eventim interrogé par salle (saisie, test du nombre de concerts)                     |
| `#concerts`      | Concerts        | Concerts flagués par la purge nocturne (`suppression_suggeree_le`) — confirmer la suppression ou annuler le flag (v2.8.3) |
| `#logs`          | Logs            | Les 200 derniers événements admin (auth, jobs, config…) avec filtres                                                      |
| `#configuration` | Configuration   | Clés API (Ticketmaster, Resend, VAPID, URLs) + régénération VAPID                                                         |
| `#banniere`      | Bannière        | Publier ou effacer un message visible de tous les utilisateurs                                                            |
| `#utilisateurs`  | Utilisateurs    | Créer, modifier, réinitialiser le mot de passe ou supprimer des comptes                                                   |

## API REST (rôle admin requis)

Toutes les routes sont sous `/api/admin/`.

### Tableau de bord

| Méthode | Route                 | Description                                  |
| ------- | --------------------- | -------------------------------------------- |
| GET     | `/api/admin/jobs`     | Stats jobs Quartz + quota TM + jobs en cours |
| POST    | `/api/admin/relancer` | Déclenche immédiatement les fetches          |

Réponse `GET /api/admin/jobs` :

```json
{
  "statsJobs": [
    {
      "typeJob": "fetch:artistes:batch",
      "derniereExec": "2026-06-05T10:00:00Z",
      "dureeMs": 1234,
      "nbInseres": 5,
      "nbMisAJour": 2,
      "erreur": null,
      "prochaineExec": "2026-06-05T12:00:00Z"
    }
  ],
  "quotaTM": {
    "dispo": 4800,
    "total": 5000,
    "reset": 1749081600000,
    "misAJour": "2026-06-05T10:00:00Z"
  },
  "jobsEnCours": [],
  "workerLastSuccess": "2026-06-05T10:01:00Z",
  "etatQuota": "ok"
}
```

`quotaTM` peut être `null` avant le premier fetch TM. `etatQuota` : `ok` / `attention` (< 20 %) / `critique` (< 10 %).

**Job jamais exécuté (v2.6.1, #762)** : `statsJobs` inclut désormais une entrée synthétique (`derniereExec: null`) pour tout job de maintenance planifié (`prochaineExec` connue du worker) mais n'ayant encore jamais tourné — un job de maintenance tout juste ajouté au projet (ex. `reconciliation:nocturne` en v2.6.0, invisible juste après déploiement) est ainsi visible et déclenchable manuellement dès son ajout, sans attendre son premier passage cron.

### Concerts

| Méthode | Route                                              | Description                                               |
| ------- | -------------------------------------------------- | --------------------------------------------------------- |
| GET     | `/api/admin/concerts-a-confirmer`                  | Liste les concerts flagués, du plus récent au plus ancien |
| POST    | `/api/admin/concerts-a-confirmer/{uuid}/confirmer` | Supprime définitivement le concert                        |
| POST    | `/api/admin/concerts-a-confirmer/{uuid}/annuler`   | Efface le flag, remet le compteur d'absences à 0          |

**Revue manuelle avant suppression (v2.8.3, #1091)** : `WorkerPurgeService.executerPurgerConcertsNonConfirmes` (job quotidien) ne supprime plus directement les concerts jamais reconfirmés — elle pose `concerts.suppression_suggeree_le`. Le concert reste visible côté utilisateur (badge « à vérifier » inchangé) jusqu'à revue manuelle ici. Un doublon de salle jamais fusionné entre sources, ou un concert catalogué sous une autre attraction que l'artiste suivi, peuvent faire grimper le compteur d'absences pour un concert pourtant réel et toujours en vente — la suppression automatique en avait supprimé 98 lors de son premier passage, dont plusieurs confirmés en vente par vérification web indépendante.

### Logs

| Méthode | Route             | Description                 |
| ------- | ----------------- | --------------------------- |
| GET     | `/api/admin/logs` | Les 200 derniers logs admin |

**Alerte email automatique (v2.6.1, #765)** : toute nouvelle entrée de niveau `error` dans `logs_admin` déclenche un email digest à `CONTACT_EMAIL` dans les 15 minutes (agrégé — une seule entrée d'erreur ou plusieurs dans la même fenêtre = un seul email). Pas d'action requise côté admin ; le curseur de suivi est interne (`app_config`, clé `ALERTE_LOGS_ADMIN_CURSEUR`).

Réponse :

```json
[
  {
    "ts": 1749081600000,
    "niveau": "info",
    "source": "auth",
    "message": "Connexion réussie",
    "meta": "{\"ip\":\"1.2.3.4\"}"
  }
]
```

Sources possibles : `auth`, `admin`, `push`, `web`, `worker`. Niveaux : `info`, `warn`, `error`.

### Configuration

| Méthode | Route                      | Description                              |
| ------- | -------------------------- | ---------------------------------------- |
| GET     | `/api/admin/config`        | Statuts des clés de configuration        |
| PATCH   | `/api/admin/config`        | Sauvegarder une clé `{ cle, valeur }`    |
| GET     | `/api/admin/info`          | Informations système (APP_CONFIG_SECRET) |
| POST    | `/api/admin/vapid/generer` | Génère de nouvelles clés VAPID           |

Réponse `GET /api/admin/config` : liste de `{ cle, presente, valeur, secret }`.

- `valeur` renseignée uniquement pour `CONTACT_EMAIL` et `PUBLIC_BASE_URL` (en clair).
- Clés gérées : `TICKETMASTER_API_KEY`, `RESEND_API_KEY`, `RESEND_WEBHOOK_SECRET`, `CONTACT_EMAIL`, `PUBLIC_BASE_URL`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`.

`CONTACT_EMAIL` est l'adresse d'expédition des emails (`From:` et `Reply-To:`). Elle doit appartenir à un domaine vérifié dans le compte Resend. Valeur requise pour que les envois email fonctionnent.

Réponse `GET /api/admin/info` : `{ "appConfigSecretPresente": true }`.

> Régénérer les clés VAPID invalide tous les abonnements push — les utilisateurs devront se réabonner.

**Format validé (v2.6.5, #850)** : `VAPID_PUBLIC_KEY`/`VAPID_PRIVATE_KEY` sont désormais validées par `AdminService.validerFormatConfig` comme les autres clés (base64 URL-safe sans padding, 87/43 caractères — longueurs fixes d'une clé EC P-256 générée par `VapidService`). Un appel direct à `PATCH /api/admin/config` avec une valeur mal formée est rejeté (400) plutôt que d'être accepté silencieusement.

**Réponse `POST /api/admin/vapid/generer` (v2.6.5, #851)** : `{ succes, action, clePublique, nbAbonnementsSupprimes }` — le nombre d'abonnements invalidés était auparavant seulement loggé (`logs_admin`), invisible dans la réponse elle-même.

### Bannière

| Méthode | Route                 | Description                                      |
| ------- | --------------------- | ------------------------------------------------ |
| POST    | `/api/admin/banniere` | Publier `{ message, type }` (info/warning/error) |
| DELETE  | `/api/admin/banniere` | Effacer la bannière                              |

**État courant affiché dans l'onglet Bannière (v2.6.5, #852)** : `AdminBanniere.vue` consomme au montage l'endpoint public existant `GET /api/banniere/json` (celui déjà utilisé par le layout Vue pour tous les utilisateurs) plutôt qu'un nouvel endpoint admin dédié — avant ce correctif, l'onglet n'affichait jamais si un message était déjà publié, lequel, ni de quel type.

La bannière s'affiche en overlay fixe au-dessus du contenu (hors flux, pas de décalage de page) :

- **Desktop** : positionnée après la sidebar (`left: var(--sidebar-w)`), avec arrondi bas
- **Mobile** : pleine largeur, respecte `safe-area-inset-top` (encoche iOS)
- **info** et **warning** : auto-masquage après 10 s / 20 s avec barre de progression visible, réapparition à chaque navigation de page
- **error** : fermeture manuelle uniquement, pas de barre de progression
- Une fermeture manuelle (bouton ×) supprime la bannière pour toute la session (`sessionStorage`)
- L'overlay est sondé toutes les 60 s pour détecter une nouvelle bannière publiée

### Utilisateurs

| Méthode | Route                                                | Description                                                           |
| ------- | ---------------------------------------------------- | --------------------------------------------------------------------- |
| GET     | `/api/admin/utilisateurs`                            | Liste de tous les utilisateurs                                        |
| POST    | `/api/admin/utilisateurs`                            | Créer un compte `{ email }`                                           |
| PATCH   | `/api/admin/utilisateurs/{userId}`                   | Modifier `{ nom, email, role }` (tous optionnels)                     |
| DELETE  | `/api/admin/utilisateurs/{userId}`                   | Supprimer un compte                                                   |
| POST    | `/api/admin/utilisateurs/{userId}/reset-mdp`         | Réinitialiser le mot de passe                                         |
| POST    | `/api/admin/utilisateurs/{userId}/reset-totp`        | Réinitialiser la 2FA TOTP                                             |
| POST    | `/api/admin/utilisateurs/{userId}/revoquer-admin`    | Initier la révocation différée (7 jours)                              |
| DELETE  | `/api/admin/utilisateurs/{userId}/revoquer-admin`    | Annuler une révocation en cours                                       |
| POST    | `/api/admin/utilisateurs/{userId}/revoquer-sessions` | Révoquer toutes les sessions actives de l'utilisateur (v2.7.8, #1029) |

La création retourne `201 { succes, email, identifiant }` et envoie automatiquement l'email d'invitation au destinataire (lien valable 7 jours).

Depuis v2.2.2, le lien d'invitation n'est **pas** exposé dans la réponse ni affiché dans l'interface admin quand un service email est configuré : il transite uniquement par email, pour éviter qu'un token d'activation soit visible en clair côté client. **Exception** : si aucun service email n'est disponible (`RESEND_API_KEY` absent), la réponse inclut `lienReset` et le dialog admin affiche le lien avec un bouton « Copier » — c'est alors le seul canal de livraison, l'admin doit le transmettre manuellement.

Le **PATCH** accepte `{ nom, email, role }` (tous optionnels). Modifier le champ `nom` met à jour `display_username`. Tout changement de rôle dans l'interface déclenche un dialog de confirmation avant l'appel API.

**Rétrogradation combinée à nom/email (v2.6.4, #838)** : le front envoie deux requêtes HTTP séquentielles plutôt qu'un PATCH unique — d'abord `PATCH { nom, email }` (sans `role`), puis `POST /revoquer-admin`. Avant ce correctif, un seul PATCH combinant les trois champs perdait silencieusement nom/email (seule la révocation était appliquée). Les regrouper dans un seul PATCH imbriquant `initierRevocationAdmin` (transaction `SERIALIZABLE`/`REQUIRES_NEW`) dans la transaction déjà ouverte de `modifierUtilisateur` a aussi été tenté puis abandonné : ça épuise le pool de connexions HikariCP (`CannotCreateTransactionException`) car la transaction imbriquée réclame une seconde connexion pendant que la première est encore ouverte sur le même thread.

Si le nouveau rôle est `admin`, un email de promotion est envoyé automatiquement à l'utilisateur promu.

Les boutons **Réinit. MDP** et **Réinit. 2FA** ouvrent un dialog de confirmation affichant l'email de l'utilisateur cible avant tout appel API (depuis v2.2.5). Le bouton **Révoquer sessions** (v2.7.8, #1029, même pattern de confirmation) supprime toutes les lignes `SPRING_SESSION` de l'utilisateur (filtrées par `PRINCIPAL_NAME`) — déconnecte immédiatement tous ses appareils, sans changer son mot de passe ni sa 2FA.

**Filet de secours Resend indisponible (v2.6.4, #815)** : comme `POST /utilisateurs` (création), `POST /reset-mdp` inclut désormais `lienReset` dans la réponse si `RESEND_API_KEY` n'est pas configuré — avant ce correctif, seule la création de compte avait ce filet de secours ; un admin n'avait aucun moyen de transmettre le lien de réinitialisation à un utilisateur bloqué sans Resend configuré.

La **suppression** d'un compte envoie un email de notification à l'utilisateur supprimé (depuis v2.2.5). Le log admin `warn/admin/compte supprimé` est toujours produit.

Un admin ne peut pas modifier, supprimer ou réinitialiser son propre compte depuis le panneau admin. Il peut supprimer son compte depuis `/parametres` sauf s'il est le seul administrateur de l'instance (409, message d'erreur explicite).

#### Révocation admin différée (depuis v2.2.5)

Rétrograder un administrateur déclenche une révocation **différée de 7 jours** plutôt qu'une rétrogradation immédiate — garanti côté serveur depuis v2.6.3 (#807) : `AdminService.modifierUtilisateur` détecte qu'un `PATCH { role: "user" }` cible un compte actuellement `admin` et délègue systématiquement à `initierRevocationAdmin` (mêmes garde-fous), qu'il soit appelé depuis le panneau ou directement en API.

- `POST /revoquer-admin` : positionne `revocation_admin_le = now() + 7 jours` en transaction `SERIALIZABLE` (`REQUIRES_NEW`) avec retry sur conflit (v2.6.3, #811), envoie un email de préavis à l'admin visé, loggue l'action.
- Un badge « révocation dans X jours » apparaît sur la carte de l'utilisateur.
- `DELETE /revoquer-admin` : annule la révocation (remet `revocation_admin_le` à `NULL`).
- **Garde** : impossible de révoquer le seul admin restant (409). Impossible de se révoquer soi-même (400) — cette garde couvre désormais aussi l'annulation (`DELETE`, v2.6.3, #808), auparavant seul endpoint de gestion utilisateur à ne pas la vérifier.
- Un job Quartz horaire (`revoquer:admins`) exécute le changement de rôle effectif quand la date est dépassée, puis révoque les sessions actives des comptes rétrogradés (v2.6.3, #809).
- `GET /api/admin/utilisateurs` expose `revocationAdminLe` (ISO 8601, `null` si aucune révocation en cours).

## Quota Ticketmaster — seuils

| Seuil       | Effet                                                    |
| ----------- | -------------------------------------------------------- |
| dispo < 500 | Jobs cron suspendus (les actions utilisateur continuent) |
| dispo < 200 | Badge « Quota faible » dans le tableau de bord           |
| dispo < 50  | Tous les jobs TM annulés, badge « Quota critique »       |

## Logs admin — sources et événements

Voir la section [Logs](Exploitation.md#logs) de la page Exploitation pour la liste complète des événements loggués par source.
