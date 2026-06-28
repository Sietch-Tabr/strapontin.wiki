# Limitations et comportements connus

Comportements qui ne sont pas des bugs mais des contraintes documentées du système.

---

## Sources de données

### Quota Ticketmaster épuisé

Quand le quota API Ticketmaster est épuisé, les jobs `FetchArtisteJob`, `FetchArtistesBatchJob`, `FetchRegionJob` et `FetchSalleJob` échouent silencieusement (ou avec retry Quartz). Les données en base ne sont plus mises à jour jusqu'au reset du quota. Le quota courant est visible dans `/admin`.

### Bandsintown — abandonné

HTTP 401 depuis 2026-04-10. API free tier inaccessible sans contrat partenaire. Source retirée en v2.

### Eventim — pas de fetch salle

L'API Eventim ne supporte pas la recherche par `venueId`. Les concerts Eventim d'une salle suivie n'arrivent en base que via `FetchArtisteJob` (si l'artiste est suivi) ou `FetchRegionJob` (si la salle est dans le bon département).

### MusicBrainz — bloqué et code supprimé

IP SFR blacklistée par Cloudflare depuis avril 2026 (dommage collatéral bots IA). Le code `rechercherMBArtiste` / `rechercherMBSalle` ajoutait 1,1 s de latence inutile à chaque résolution de nom — supprimé en v2.3.2 (#667). La résolution du nom canonique passe directement par Deezer (similarité ≥ 0.7).

### Concerts sans URL de billetterie

La colonne `concerts.url` est nullable. Quand une source ne fournit pas de lien de billetterie, le bouton "Billets" n'est pas affiché.

---

## Dédoublonnage

### Doublons résiduels

Le dédoublonnage fuzzy peut laisser passer des doublons si les noms divergent trop entre les sources. Cas connus non résolus :

- **Noms de salle Eventim trop reformulés** : le critère pivot (token commun ≥ 7 caractères, tickets #702) couvre les variantes de type « Grand Kursaal » ↔ « Kursaal Besancon », mais pas les reformulations profondes (« Casino d'Arras - La Grand'Scène » ↔ « Casino Arras », « Palais d'Auron » ↔ « Palais Dauron Bourges »).
- **Artistes avec caractères stylistiques** : le signe `$` est supprimé sans espace pour éviter les artiste_norm parasités (#703) mais le résultat reste légèrement différent du nom corrigé (« Chri$tian » → « chritian », pas « christian »). La réconciliation Jaro ≥ 0.95 couvre ces cas résiduels.

### Salles multi-villes

Certaines grandes salles (Stade de France, Arkea Arena, LDLC Arena) sont référencées avec des villes différentes selon les sources. L'index secondaire sur `(date, salle_normalisée)` corrige la plupart des cas mais pas tous.

---

## Worker et synchronisation

### Cron et redémarrage

Quartz persiste les triggers dans la DB. En cas de redémarrage du LXC, les jobs qui auraient dû s'exécuter pendant l'arrêt sont rattrapés au redémarrage (via `misfire handling` de Quartz). Le délai de propagation est donc borné.

### Délai de propagation

Après l'ajout d'un artiste ou d'une salle, le fetch est déclenché immédiatement via le TriggerController mais s'exécute de manière asynchrone. Les concerts peuvent prendre quelques secondes à quelques minutes à apparaître selon la charge.

---

## Salles sans tmVenueId

Une salle saisie librement (sans identifiant Ticketmaster) ne déclenche aucun `FetchSalleJob`. Ses concerts n'arrivent en base que via `FetchRegionJob` (si dans le bon département) ou `FetchArtisteJob` (si l'artiste est suivi). Ce comportement est intentionnel — voir [[Glossaire#Salle libre]].

---

## Performances

### Recalcul des matches

Le job `RecalculerMatchesJob` recalcule `user_matches` pour **tous les utilisateurs** après chaque fetch. Sur un petit nombre d'utilisateurs (usage personnel), ce n'est pas un problème. À grande échelle, il faudrait cibler uniquement les users concernés par le fetch.

---

## Authentification

### Reset de mot de passe

L'administrateur peut envoyer un lien de reset par email depuis `/admin` (via Resend). Si `RESEND_API_KEY` n'est pas configurée, le lien est affiché dans l'IHM admin à la place. Si le mot de passe temporaire est perdu sans email configuré, il faut supprimer et recréer le compte.

### Import de préférences — salles inconnues

Lors d'un import JSON de préférences, les salles référencées par `salleId` qui n'existent pas dans la table `salles` de l'instance cible sont silencieusement ignorées. La table `salles` est alimentée par les fetches — une salle TM apparaît après le premier `FetchRegionJob` ou `FetchSalleJob` qui la retourne.
