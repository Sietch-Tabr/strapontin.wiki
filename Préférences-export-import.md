# Export / Import des préférences

## Format JSON

```json
{
  "version": 1,
  "exporteAt": "2026-01-15T10:30:00.000Z",
  "artistes": [{ "nom": "Radiohead", "normalise": "radiohead" }],
  "salles": [
    {
      "salleId": "salle-pleyel",
      "tmVenueId": null,
      "nom": "Salle Pleyel"
    }
  ],
  "config": {
    "departements": ["75", "92", "93", "94"],
    "filtreDisponibles": false,
    "frequenceNotifications": "jamais",
    "notifArtistes": true,
    "notifSalles": false,
    "notifArtistesPush": true,
    "notifSallesPush": true,
    "theme": "auto"
  }
}
```

Les champs inconnus dans le JSON sont silencieusement ignorés. Seule la version `1` est acceptée — un fichier avec `"version": 2` ou supérieure est rejeté avec HTTP 422.

## Export

```
GET /api/preferences
```

Déclenche le téléchargement du fichier `strapontin-preferences-YYYY-MM-DD.json`. Accessible depuis `/parametres` (section Données) ou directement via l'URL. Protégé par session.

## Import (depuis `/parametres`, section Données)

```
POST /parametres/importer   (form multipart)
POST /api/preferences/importer  (REST multipart)
```

Le fichier doit avoir le content-type `application/json` — tout autre type est rejeté avec HTTP 400.

Paramètres :

| Paramètre        | Valeurs                 | Défaut      |
| ---------------- | ----------------------- | ----------- |
| `fichier`        | fichier `.json`         | —           |
| `mode`           | `fusionner` / `ecraser` | `fusionner` |
| `importerConfig` | `true` / `false`        | `false`     |

### Réponse (succès)

```json
{ "importe": true, "artistes": 3, "salles": 1, "rejetes": 0 }
```

- `artistes` / `salles` : nombre d'éléments effectivement insérés
- `rejetes` : éléments ignorés (nom vide, cap 500 artistes / 200 salles atteint, ou artiste identifié comme tribute/hommage — `core.FiltreArtiste.estTribute`, #768). Le compteur agrège les trois motifs sans les distinguer.

### Mode Fusionner

- Union des artistes (les artistes existants sont conservés)
- Union des salles (les salles existantes sont conservées)
- Si `importerConfig=false` : union des départements uniquement dans `user_config`
- Si `importerConfig=true` : remplacement intégral de la config

### Mode Écraser

- Supprime tous les artistes existants puis insère les artistes du fichier
- Supprime toutes les salles existantes puis insère les salles du fichier
- La config est remplacée uniquement si `importerConfig=true`

### Comportement des salles

Les salles sont référencées par `salleId` (= `salles.salle_cle`, clé naturelle normalisée). Si une salle du fichier n'existe pas en base, elle est créée. **Dédup floue (v2.6.4, #824)** : la résolution passe désormais par `SalleService.resoudreSalleUuid` (même algorithme, `core.CorrespondanceSalle.estDoublonSalle`, que l'ajout interactif) plutôt qu'un `INSERT … ON CONFLICT (salle_cle) DO UPDATE` strict — avant ce correctif, importer une salle sous une graphie légèrement différente d'une salle déjà suivie (variante orthographique mineure) créait un second UUID de référentiel au lieu de réutiliser l'existant. Même principe côté artistes (`ArtisteService.resoudreArtisteId`, `CorrespondanceArtiste.estDoublonArtiste`) — ex. importer "The Rolling Stones" alors que "Rolling Stones" est déjà suivi réutilise désormais le même artiste.

> `tmVenueId` est ignoré lors de l'import depuis V24 (#628) — la colonne `tm_venue_id` a été supprimée de `user_salles`. Les anciens exports contenant un `tmVenueId` restent compatibles (le champ est lu mais non persisté dans `user_salles`).
>
> **Note : exports produits depuis V24** : `tmVenueId` vaut toujours `null` dans le fichier exporté. Les anciens exports v1 avec un `tmVenueId` non-null sont toujours importables (le champ est ignoré silencieusement).

### Caps et troncature

- Maximum 500 artistes par utilisateur
- Maximum 200 salles par utilisateur
- Les éléments excédentaires sont ignorés (comptés dans `rejetes`) — il n'y a pas d'erreur : les éléments dans la limite sont importés normalement

### Jobs post-import

Après chaque import réussi, le module web déclenche de manière asynchrone :

- `POST /trigger/artiste` → relance `fetchArtistesBatch` pour rafraîchir les concerts
- `POST /trigger/salle/{venueId}` → pour chaque salle importée avec un `tmVenueId`

Ces déclenchements sont non-bloquants : en cas d'erreur de connexion avec le worker, l'import est quand même considéré comme réussi.

### Garanties transactionnelles

Toutes les opérations DB s'exécutent dans une transaction unique → rollback complet en cas d'erreur. Soit tout est importé, soit rien ne change.
