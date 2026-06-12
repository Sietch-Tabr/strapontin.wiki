# Administration

La page `/admin` est réservée aux utilisateurs avec le rôle `admin`. Elle regroupe cinq sections accessibles par onglets.

## Sections

| Ancre            | Titre           | Contenu                                                                           |
| ---------------- | --------------- | --------------------------------------------------------------------------------- |
| `#jobs`          | Tableau de bord | Quota Ticketmaster, statistiques des jobs Quartz, état du worker, bouton relancer |
| `#logs`          | Logs            | Les 200 derniers événements admin (auth, jobs, config…) avec filtres              |
| `#configuration` | Configuration   | Clés API (Ticketmaster, Resend, VAPID, URLs) + régénération VAPID                 |
| `#banniere`      | Bannière        | Publier ou effacer un message visible de tous les utilisateurs                    |
| `#utilisateurs`  | Utilisateurs    | Créer, modifier, réinitialiser le mot de passe ou supprimer des comptes           |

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

### Logs

| Méthode | Route             | Description                 |
| ------- | ----------------- | --------------------------- |
| GET     | `/api/admin/logs` | Les 200 derniers logs admin |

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

### Bannière

| Méthode | Route                 | Description                                      |
| ------- | --------------------- | ------------------------------------------------ |
| POST    | `/api/admin/banniere` | Publier `{ message, type }` (info/warning/error) |
| DELETE  | `/api/admin/banniere` | Effacer la bannière                              |

La bannière s'affiche en overlay fixe au-dessus du contenu (hors flux, pas de décalage de page) :

- **Desktop** : positionnée après la sidebar (`left: var(--sidebar-w)`), avec arrondi bas
- **Mobile** : pleine largeur, respecte `safe-area-inset-top` (encoche iOS)
- **info** et **warning** : auto-masquage après 10 s / 20 s avec barre de progression visible, réapparition à chaque navigation de page
- **error** : fermeture manuelle uniquement, pas de barre de progression
- Une fermeture manuelle (bouton ×) supprime la bannière pour toute la session (`sessionStorage`)
- L'overlay est sondé toutes les 60 s pour détecter une nouvelle bannière publiée

### Utilisateurs

| Méthode | Route                                         | Description                     |
| ------- | --------------------------------------------- | ------------------------------- |
| GET     | `/api/admin/utilisateurs`                     | Liste de tous les utilisateurs  |
| POST    | `/api/admin/utilisateurs`                     | Créer un compte `{ email }`     |
| PATCH   | `/api/admin/utilisateurs/{userId}`            | Modifier `{ nom, email, role }` |
| DELETE  | `/api/admin/utilisateurs/{userId}`            | Supprimer un compte             |
| POST    | `/api/admin/utilisateurs/{userId}/reset-mdp`  | Réinitialiser le mot de passe   |
| POST    | `/api/admin/utilisateurs/{userId}/reset-totp` | Réinitialiser la 2FA TOTP       |

La création retourne `201 { succes, email, identifiant }` et envoie automatiquement l'email d'invitation au destinataire (lien valable 7 jours).

Depuis v2.2.2, le lien d'invitation n'est **pas** exposé dans la réponse ni affiché dans l'interface admin quand un service email est configuré : il transite uniquement par email, pour éviter qu'un token d'activation soit visible en clair côté client. **Exception** : si aucun service email n'est disponible (`RESEND_API_KEY` absent), la réponse inclut `lienReset` et le dialog admin affiche le lien avec un bouton « Copier » — c'est alors le seul canal de livraison, l'admin doit le transmettre manuellement.

Les boutons **Réinit. MDP** et **Réinit. 2FA** ouvrent un dialog de confirmation affichant l'email de l'utilisateur cible avant tout appel API (depuis v2.2.5).

La **suppression** d'un compte envoie un email de notification à l'utilisateur supprimé (depuis v2.2.5). Le log admin `warn/admin/compte supprimé` est toujours produit.

Un admin ne peut pas modifier, supprimer ou réinitialiser son propre compte.

## Quota Ticketmaster — seuils

| Seuil       | Effet                                                    |
| ----------- | -------------------------------------------------------- |
| dispo < 500 | Jobs cron suspendus (les actions utilisateur continuent) |
| dispo < 200 | Badge « Quota faible » dans le tableau de bord           |
| dispo < 50  | Tous les jobs TM annulés, badge « Quota critique »       |

## Logs admin — sources et événements

Voir la section [Logs](Exploitation.md#logs) de la page Exploitation pour la liste complète des événements loggués par source.
