# Export / Import des préférences

## Format JSON

```json
{
  "version": 1,
  "exporteAt": "2026-01-15T10:30:00.000Z",
  "artistes": [{ "nom": "Radiohead", "normalise": "radiohead" }],
  "salles": [{ "salleId": "salle-pleyel", "tmVenueId": "KovZpZAEAJeA" }],
  "config": {
    "departements": ["75", "92", "93", "94"],
    "filtreDisponibles": false,
    "frequenceNotifications": "jamais",
    "notifArtistes": true,
    "notifSalles": false,
    "theme": "auto"
  }
}
```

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

Paramètres :

| Paramètre       | Valeurs               | Défaut       |
| --------------- | --------------------- | ------------ |
| `fichier`       | fichier `.json`       | —            |
| `mode`          | `fusionner` / `ecraser` | `fusionner` |
| `importerConfig` | `true` / `false`     | `false`      |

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

Les salles sont référencées par `salleId` (clé naturelle dans la table `salles`). Si une salle du fichier n'existe pas en base, elle est silencieusement ignorée.

### Garanties transactionnelles

Toutes les opérations DB s'exécutent dans une transaction unique → rollback complet en cas d'erreur. Soit tout est importé, soit rien ne change.
