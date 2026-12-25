# Export et import des préférences

Sauvegarder ses artistes, salles et réglages dans un fichier, et les restaurer sur un autre compte ou une autre instance. Accessible depuis Paramètres → Données.

## Format du fichier

```json
{
  "version": 1,
  "exporteAt": "2026-10-03T10:30:00.000Z",
  "artistes": [{ "nom": "Radiohead", "normalise": "radiohead" }],
  "salles": [
    { "salleId": "salle pleyel", "tmVenueId": null, "nom": "Salle Pleyel" }
  ],
  "config": {
    "departements": ["75", "92"],
    "filtreDisponibles": false,
    "frequenceNotifications": "quotidien",
    "notifArtistes": true,
    "notifSalles": false,
    "notifArtistesPush": true,
    "notifSallesPush": true,
    "theme": "auto"
  }
}
```

- Seule la version `1` est acceptée ; les champs inconnus sont ignorés.
- `tmVenueId` vaut toujours `null` à l'export. À l'import, un ancien fichier qui le renseigne (identifiant de lieu Ticketmaster, chiffres et lettres) déclenche la récupération des concerts de ce lieu après l'import (`tm:<identifiant>`), sans rattacher la salle à ce lieu.

## Import

Deux modes :

| Mode                   | Artistes et salles                                    | Réglages (si « importer la configuration » est coché)  |
| ---------------------- | ----------------------------------------------------- | ------------------------------------------------------ |
| Fusionner (par défaut) | ajoutés à ceux existants                              | remplacés ; sinon, seuls les départements sont ajoutés |
| Remplacer (après confirmation) | les existants sont supprimés, ceux du fichier ajoutés | remplacés ; sinon inchangés                            |

Règles :

- Une salle est retrouvée dans le référentiel par son nom (rapprochement flou) ; inconnue, elle est créée, sans lieu de billetterie associé tant qu'aucune source ne la publie.
- Au-delà de 500 artistes ou 200 salles, l'excédent est ignoré, comme les noms vides, les noms sans lettre latine ni chiffre et les artistes de tribute ; le nombre d'éléments ignorés est indiqué.
- Le fichier fait 1 Mo au plus (2 Mo pour la requête multipart entière, `spring.servlet.multipart`) ; au-delà, l'import est refusé avant toute lecture.
- Un fichier de plus de 1 000 artistes ou 400 salles ne vient pas d'un export : il est refusé en entier.
- Trente imports par heure et par utilisateur au plus (429 au-delà).
- L'import est tout ou rien : une erreur annule l'ensemble.
- Après l'import, les concerts des artistes et des salles importés sont récupérés en arrière-plan ; un échec de cette récupération n'annule pas l'import.

Points d'entrée : voir [[Routes]] (`/api/preferences`).
