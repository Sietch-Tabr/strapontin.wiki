# Export / Import des préférences

## Format JSON

```json
{
  "version": 1,
  "exportedAt": "2026-01-15T10:30:00.000Z",
  "artistes": [{ "nom": "Radiohead", "nomNormalise": "radiohead" }],
  "salles": [{ "nom": "Salle Pleyel", "tmVenueId": "KovZpZAEAJeA" }],
  "config": {
    "departements": ["75", "92", "93", "94"],
    "rayonKm": 50,
    "filtreDisponibles": false,
    "notificationsEmail": false,
    "theme": "auto"
  }
}
```

## Export

```
GET /api/preferences
```

Déclenche le téléchargement du fichier `strapontin-preferences-YYYY-MM-DD.json`. Accessible depuis `/parametres` ou directement via l'URL. Protégé par session.

## Import (depuis `/parametres`)

### Mode Fusionner

- Union des artistes (les artistes existants sont conservés)
- Union des salles (les salles existantes sont conservées)
- Union des départements dans `user_config`
- Ne supprime rien

### Mode Écraser

- Remplace intégralement les artistes
- Remplace intégralement les salles
- Remplace la config **si la checkbox "Importer la configuration" est cochée**

### Checkbox "Importer la configuration"

Opt-in dans les deux modes. Si décochée, `departements`, `rayon`, `filtreDisponibles` et `theme` ne sont pas touchés, même en mode Écraser. Si le champ `theme` est absent du fichier (export ancien), le thème actuel est conservé.

### Garanties transactionnelles

Toutes les opérations DB s'exécutent dans une transaction unique → rollback complet en cas d'erreur. Soit tout est importé, soit rien ne change.

### Fetches déclenchés post-import

Après un import réussi :

- `fetch:artistes:batch` — mise à jour de tous les artistes importés
- `fetch:salle` — déclenché pour chaque salle avec `tmVenueId`
- `fetch:region` — déclenché pour chaque département nouvellement ajouté

## seed-artistes.ts (script LXC)

Script d'import en masse d'artistes pour un utilisateur, à utiliser sur le LXC en production.

```bash
# Usage standard
DATABASE_URL=... USER_EMAIL=kwaite@example.com tsx scripts/seed-artistes.ts

# Avec un fichier custom
DATABASE_URL=... USER_EMAIL=... tsx scripts/seed-artistes.ts /chemin/vers/artistes.txt
```

Format du fichier texte (défaut : `scripts/artistes-seed.txt`) :

```
# Commentaire ignoré
Radiohead
Portishead
The National
```

Un artiste par ligne. Les lignes commençant par `#` sont ignorées.
