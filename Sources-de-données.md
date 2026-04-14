# Sources de données

## Tableau des sources

| Source                    | Méthode                         | Statut                                                       |
| ------------------------- | ------------------------------- | ------------------------------------------------------------ |
| Ticketmaster Discovery v2 | API officielle (clé `.env`)     | Actif — Core                                                 |
| Bandsintown               | API gratuite (app_id `.env`)    | Dégradé — HTTP 401 depuis 2026-04-10 (issue #65, v1.1)       |
| Eventim France            | API publique reverse-engineered | Actif — Core                                                 |
| Shotgun.live              | Playwright + API interne JSON   | Phase 2                                                      |
| Dice.fm                   | Scraping Playwright             | Phase 3                                                      |
| Fnac Spectacles           | —                               | Abandonné (Cloudflare JS challenge, timeout même Playwright) |

## Ticketmaster Discovery v2

- Clé API dans `.env` : `TICKETMASTER_API_KEY`
- Classifications utilisées : `music`, `theatre`, `opera`, `musical`
- Fetch par artiste (`attractionId`) et par région (département)
- Batching : lots de 20 `attractionId` pour `fetch:artistes:batch`
- Cache Redis des `attractionId` : `strapontin:tm:attraction:{artisteNorm}` — TTL 7 jours

## Bandsintown

- Identifiant dans `.env` : `BANDSINTOWN_APP_ID`
- Fetch par nom d'artiste uniquement (pas de fetch région)
- **État (2026-04-10)** : toutes les requêtes retournent HTTP 401. L'API free tier est probablement fermée. Les erreurs sont loggées en `warn` (non bloquant — jobs continuent via `Promise.allSettled`). Issue #65 ouverte pour décider de la suite (désactivation ou remplacement).

## Eventim France

- API publique, aucune clé nécessaire
- Recherche artiste en 2 étapes :
  1. `/attractions?search_term=nom` → récupère l'`attractionId`
  2. `/products?attraction_ids=id` → récupère les événements
- Fetch région également supporté

## Dédoublonnage inter-sources (`packages/core`)

Les concerts issus de sources différentes sont fusionnés en deux passes :

### Passe 1 — exacte

Clé : `(artiste_normalisé, date, ville_normalisée)`

### Passe 2 — fuzzy

Clé : `(date, ville_normalisée)` avec similarité artiste ≥ 0.85 (SequenceMatcher)

### Fallback salle

Index secondaire sur `(date, salle_normalisée)` pour les cas où TM et Eventim donnent des villes différentes (ex. Stade de France, Arkea Arena, LDLC Arena).

### Normalisation

`_normaliser_ville()` supprime les accents et normalise les tirets avant comparaison.
