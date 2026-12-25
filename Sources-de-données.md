# Sources de données

D'où viennent les concerts, comment ils sont rattachés au bon artiste, à la bonne salle et au bon événement, et pourquoi chaque garde-fou existe. Pour le découpage en modules et les jobs, voir [[Architecture]].

## Sources

| Source                         | Accès                                  | Usage                                                                |
| ------------------------------ | -------------------------------------- | -------------------------------------------------------------------- |
| Ticketmaster Discovery v2      | API officielle, clé, quota journalier  | Concerts par artiste, par salle, par département ; statut de vente   |
| Eventim France                 | API publique sans clé (non documentée) | Concerts par artiste, par lieu, par villes                           |
| Sites de salles                | Pages publiques, `robots.txt` respecté | Concerts de Le Triton, EMB Sannois, Usine à Chapeaux, Placeminute (6 salles), Allmol Tickets |
| Deezer                         | API publique sans clé                  | Suggestions d'artistes, nom canonique, identifiant Deezer            |
| Wikidata (SPARQL et recherche) | API publique                           | Noms canoniques, alias, coordonnées des salles, identifiants         |
| Nominatim (OpenStreetMap)      | API publique, une requête par seconde  | Identifiant Wikidata des salles, recherche à l'ajout, géocodage      |

**Écartées** : Monticket.re (conditions d'utilisation interdisant la copie sans accord, que le projet ne demandera pas), Bizouk (protection anti-robot), les billetteries Soticket (API à jeton), La Clef (contenu chargé en ajax) et File 7 (dates sans année ni heure) ; Overpass (instance publique saturée, refus et délais dépassés à chaque cycle, remplacée par Nominatim en 3.0.2), MusicBrainz (adresse IP du serveur bloquée), Bandsintown (accès refusé depuis avril 2026), Digitick (plus aucune salle couverte ; ses billetteries sont passées chez Eventim), Fnac Spectacles (protection anti-robot), Dice (collecte automatisée interdite par ses conditions d'utilisation, API réservée aux partenaires), Songkick (payant), Spotify et Last.fm (pas d'agenda exposé), OpenAgenda (hors billetterie), Setlist.fm (passé seulement). **Étudiées, non intégrées** : AgendaCulturel.fr (flux RSS par salle, mais date du concert en texte libre), Sowprog (API propre mais accès sur partenariat).

## Ticketmaster

- Classifications demandées : musique, opéra, comédie musicale ; les libellés renvoyés en français sont ramenés à des codes stables.
- **Par artiste** : lots de 20 identifiants d'attraction, sans limite de date. Un artiste qui a plusieurs identifiants Ticketmaster est ignoré le temps d'un cycle et signalé, jamais deviné.
- **Par département** : recherche autour du centre du département (table statique de 100 centres et rayons, outre-mer compris depuis la 3.0.4 : 971 à 974 et 976 n'étaient jamais interrogés), sur six mois, découpée en fenêtres de dates car Discovery ne renvoie jamais plus de 1 000 résultats (Paris en compte environ 3 500). La dernière date réellement couverte est rendue, et les absences ne sont comptées que jusqu'à elle.
- **Par salle** : identifiant de lieu Ticketmaster, six mois. La lecture des pages s'arrête sur le nombre d'événements reçus (zéro, ou le total annoncé), pas sur le nombre de concerts retenus : un lieu dont la première page ne contient aucun concert (théâtre sans attraction renseignée) est lu jusqu'au bout. Les champs de pagination ou de quota absents ou illisibles prennent une valeur par défaut et sont journalisés.
- **Plateau** : toutes les attractions d'un événement sont gardées ; une recherche par artiste retient celle qui le désigne exactement, même citée en second (un co-plateau était rejeté), avec son propre identifiant.
- **Quota** : lu dans les en-têtes de chaque réponse et conservé dans `app_config` ; seuils dans [[Exploitation]]. Les appels sont cadencés par une réservation en base, partagée avec le web. Un quota bas ne suspend que Ticketmaster : les récupérations continuent avec Eventim, sans absence comptée côté Ticketmaster. Un refus « QuotaViolation » (429) arrête les appels jusqu'à la remise à zéro annoncée, ou une heure à défaut ; une vérification de nuit interrompue ainsi reste indéterminée et ne lève ni ne pose aucune suspicion.
- **Sous-genre** : enregistré avec la classification et le genre. La recherche par département ne compte une absence qu'aux événements dont le classement fait partie de ceux qu'elle demande (musique, opéra, musical) et qu'elle renvoie : un spectacle d'humour renvoyé pour une classification secondaire n'est pas jugé absent, et un spectacle entré par une salle suivie n'y est jamais cherché. Sa disparition à la source est alors constatée par le passage par lieu (Ticketmaster : au plus une fois par 7 jours), par le contrôle des fiches figées après 14 jours sans observation, ou par le signalement d'une salle dont au moins trois fiches atteignent 5 absences.
- **Statut de vente** : `onsale`, `offsale` (complet), `presale` seulement si l'ouverture au public ou la prévente connue est encore à venir (parmi plusieurs préventes Ticketmaster, la prochaine à ouvrir est retenue, sinon la plus récente), `rescheduled`, `postponed`, `cancelled` (Ticketmaster comme Eventim, dont le champ `status` vaut `Cancelled`). Une offre « package » (VIP, adresse contenant `/pack/`) est enregistrée, mais ne porte aucun statut notifiable.
- **Département** : déduit seulement d'un code postal français (cinq chiffres), pour Ticketmaster comme pour Eventim, qui ne donne pas le pays du lieu.
- **Données nettoyées** : noms de salles en majuscules remis en casse française (`L'OLYMPIA` devient `L'Olympia`) ; département déduit du code postal seulement pour une salle française ; position du lieu (coordonnées, code postal) conservée.
- Clé d'API masquée dans tous les journaux, y compris dans les messages d'erreur réseau. Un échec HTTP est distingué d'un résultat vide.

## Eventim

API `public-api.eventim.com/websearch/search/api/exploration`, `webId=web__eventim-fr`, sans clé.

**Par artiste** : `/v1/attractions?search_term=` puis `/v1/products?attraction_ids=`. L'attraction retenue est celle dont le nom normalisé est identique au nom suivi. À défaut, une attraction qui contient ce nom n'est acceptée que si le reste est un autre nom connu de l'artiste (libellé ou alias Wikidata), par exemple « -M- Matthieu Chedid » pour « -M- » : un simple préfixe a déjà rattaché des concerts d'un autre groupe.

**Produit absent de l'API** : l'API garde les produits complets (`inStock` faux, statut `Available`) et annulés (`Cancelled`) ; un produit qui manque a été retiré du catalogue (annulation, report sous un nouvel identifiant). La fiche gagne des absences et n'est proposée à la suppression qu'à 50, jamais supprimée d'office. Pour le vérifier, la page `/event/<identifiant>/` de Fnac Spectacles (même plateforme) répond 404 pour un produit retiré ; les pages d'eventim.fr sont derrière un défi anti-robot.

**Par lieu et par villes** : Eventim n'expose aucun identifiant de salle, et `query` est ignoré pour un département. Ce qui filtre réellement :

| Paramètre     | Comportement constaté                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| `venue_names` | Nom exact du lieu (ex. « LEMPREINTE SAVIGNY LE TEMPLE CEDEX »)                                         |
| `city_names`  | Villes, orthographe Eventim, 10 au plus (400 au-delà) ; sans effet sur « Paris 01 » à « Paris 20 »     |
| `postal_code` | Code postal exact ; seul moyen d'atteindre les lieux des arrondissements parisiens                     |
| `top`         | Obligatoire avec `attraction_ids` et `postal_code`, 50 au plus, et fait alors ignorer `page`           |
| `page`        | Sans `top` : environ 20 produits par page, 103 pages au plus ; suivre `totalPages`, pas `totalResults` |

D'où deux modes : pagination par `page` pour les lieux et les villes, fenêtres de dates de 50 produits (reprises au dernier jour reçu) pour les artistes et les codes postaux. La pagination d'un lieu s'arrête sur une page sans aucun produit ou à la dernière page annoncée, jamais sur une page dont tous les produits sont hors spectacle : un lieu qui commence par des pages de visites de musée atteint quand même ses spectacles. Un lieu qui ne renvoie plus rien sous son libellé stocké (Eventim a renommé le lieu, `venue_names` est exact) est repris par son code postal, ses produits étant reconnus à l'identifiant du lieu ; un avertissement nomme le nouveau libellé. Le repli par code postal ne renvoie que les produits du lieu, même quand la réponse est tronquée. Un lieu Eventim jamais interrogé seul, d'un département suivi, l'est une première fois même si ses fiches sont récentes : le code postal, tronqué à 50 produits, ne livre qu'une partie des séances d'un lieu dense. Un lieu dont le libellé n'est plus reconnu est retrouvé par la liste des lieux de son code postal (facette `venues`, sans plafond), puis lu sous son libellé actuel.

- Le lieu Eventim d'une salle suivie se saisit dans l'administration (onglet Sources) ; il est interrogé sur 24 mois. Les villes d'un département viennent des lieux déjà connus.
- Identifiant de lieu : `internal:<nom normalisé>@<code postal>` ; la forme sans code postal reste reconnue.
- Nom d'artiste d'une récupération par lieu : extrait du titre avant le séparateur « - » (espaces insécables compris) ; un festival multi-artistes ne s'y prête pas.
- Récupération par artiste : un produit « Autres artistes - Festival », dont la partie avant le tiret nomme une autre attraction du produit sans l'artiste suivi et la suite nomme le festival, est écarté. Les festivals listent tous leurs artistes en attractions, et chaque date du festival était attribuée à chacun. Un titre qui nomme l'événement lui-même (« Les Voix de Carmen », « Firemaster Convention - Billet 1 Jour ») est gardé : Eventim liste aussi l'événement parmi les attractions. Quand un produit nomme l'artiste avant le festival (« Suzane - Les Rendez-vous Soniques #17 »), les produits titrés du seul nom de ce festival sont d'autres soirées et sont écartés ; sans un tel produit, un titre de festival seul reste gardé (Nancy Jazz Pulsations). Un concert déjà enregistré sous un produit écarté est signalé (« Date de festival attribuée à tort »). Un produit dont le titre nomme l'artiste suivi à une autre position (« Hollysiz - Drag Race France - Cerrone ») reste gardé.
- Ville : « Paris » renvoyé pour un lieu de petite couronne est corrigé d'après le nom de la salle ; « Paris 07 » devient « Paris ».
- Pass de plusieurs jours : un produit qui débute à minuit le premier jour et se termine un autre jour (`PassEventim`) est gardé comme une fiche à la date de son premier jour, marquée `date_a_confirmer` (V112) et annoncée « Date à confirmer (pass de plusieurs jours) » dans les messages, au lieu d'une fausse date de séance.
- Seules les séances de spectacle sont gardées : une requête par lieu renvoie aussi les visites de musée, les parcs de loisirs, les matchs et les produits de parking du même établissement. Sont retenues les catégories racines Concerts & Festivals, Classique & Danse, Théâtre, Humour et Spectacles ; un lieu « PARKING - … » est écarté, un produit sans catégorie est gardé. Un produit de catégorie « Sports » est aussi gardé quand sa sous-catégorie est « Autres sports » (Horse GP, T-Show), « Sports de combat » (MMA) ou « Sports mécaniques » (freestyle moto) : ce sont des séances, vendues et annulées comme telles ; un match d'équipe (basketball, hockey sur glace) reste écarté.
- Identité d'un produit Eventim : l'identifiant du produit (fin de l'adresse) est l'identité de la fiche. Un produit publié une seule fois dans le lot, porté par une seule fiche de la salle que plus aucun cycle ne revoit, la suit quand sa date ou son heure change ; un produit publié plusieurs fois dans le lot est une série de séances. Deux fiches Eventim seules d'un même créneau aux titres variantes d'un même programme (« Les 4 Saisons de Vivaldi, Ave Maria » / « Extraits, Ave Maria ») sont fusionnées chaque nuit ; un titre qui n'est que le nom du lieu prend le nom de l'ensemble qui joue.

  Disparition d'un produit Eventim : la recherche par département ne compte aucune absence Eventim (deux catégories, six mois), seul le passage par lieu la voit. Un lieu d'un département suivi est réinterrogé quand une de ses fiches à venir n'a pas d'observation depuis **trois jours** (Eventim) ou **sept jours** (Ticketmaster, dont le quota est partagé avec la production). Le réglage tient à deux constantes du worker (`JOURS_AVANT_RAFRAICHISSEMENT_EVENTIM` et `_TICKETMASTER`) ; la charge côté Eventim n'a pas été éprouvée.

  Un lieu n'est jamais réinterrogé avant ce délai (`salle_sources.dernier_fetch_le`), que ses fiches soient revues ou non : une fiche encore en vente dont les absences ont atteint le seuil avant le premier passage du lieu (Marigny, Gaîté-Montparnasse) est rattrapée, et une fiche que le lieu ne renvoie plus ne le fait pas réinterroger à chaque cycle.
- Aucun statut de vente : Eventim ne distingue pas prévente et complet.
- Une chute brutale du nombre de concerts d'un lieu est signalée (billetterie déplacée).

**Plateau d'une soirée Eventim** : Eventim attache les têtes d'affiche d'un festival à toutes ses soirées ; seules les attractions que la partie artistes du titre nomme y jouent (« Sébastien Tellier + Yael Naim + Dressed like boys - Les Rendez-Vous Soniques #17 »). Pour un titre à plusieurs noms (« Vitaa & Slimane - Versus Tour II »), l'artiste principal est le premier annoncé, quelle que soit la recherche qui a trouvé le produit : une seule fiche par séance. Les autres artistes du plateau sont enregistrés à part (`evenement_artistes`) et leurs suiveurs notifiés. Eventim ne propose aucun événement en outre-mer (villes et codes postaux testés en octobre 2026) ; un département choisi sans aucun concert est signalé à l'utilisateur.

## Sites de salles

Des salles et billetteries absentes de Ticketmaster et d'Eventim sont lues sur leur propre site : Le Triton (Les Lilas, y compris les adresses d'événement suffixées après la date et les soirées à deux plateaux, dont l'adresse se termine par l'artiste ; une fiche de l'agenda dont la date est illisible est journalisée), l'EMB (Sannois), L'Usine à Chapeaux (Rambouillet), la billetterie Placeminute, lue sur la page de chacune de ses salles (titre, catégorie, date, heure, salle et département de chaque fiche ; seuls les événements « Festival & Concert » hors « Danse » sont publiés, une plage de dates (« Du … au … ») n'est pas publiée comme un concert unique ; ses conditions d'utilisation du 12/06/2026 n'interdisent pas la lecture automatisée et son `robots.txt` n'exclut que `/assets/`, `/bundles/` et `/search.html`). Relevé du 17/12/2026 sur les 309 pages de salles du plan du site : 37 ont une liste d'événements, 8 une fiche de concert, 6 sont lues (Le Kilowatt à Vitry-sur-Seine, Le Métaphone et Le 9-9bis à Oignies, l'Abbaye de Fontfroide à Narbonne, l'église Saint-Philippe-du-Roule à Paris, le Centre de Culture Provençale à Marseille) ; le Théâtre Darius Milhaud et l'église Saint-Germain-des-Prés n'annoncent que des plages de dates ou de la danse. Ajouter une salle Placeminute est une adresse de plus dans `SitePlaceminute.PAGES_SALLES`. La billetterie du Théâtre du Rond-Point (Paris) est lue elle aussi : seules les pages de `https://www.theatredurondpoint.fr/` et les liens d'achat en HTTPS sont retenus. Sont aussi lues la billetterie Allmol Tickets (Antilles et Guyane, liste JSON publique du site). Un site à plusieurs salles est gardé salle par salle : une salle dont aucune fiche à venir n'a été revue au cycle ne gagne aucune absence, et un avertissement de l'administration le signale (mise en page modifiée ?).

- Une seule lecture par jour, à 14 h (heure de Paris), jamais la nuit : un concert découvert pendant le sommeil d'un utilisateur en fréquence « à chaque nouveau concert » le réveillerait.
- Le robot se déclare (`StrapontinBot/1.0`), lit le `robots.txt` du site comme le prévoit la RFC 9309 (le groupe de notre robot prime sur le générique, la règle la plus longue l'emporte, `Allow` à égalité, `*` et `$` sont des jokers) et espace ses requêtes de deux secondes ; un `Crawl-delay` plus long allonge la pause, jamais ne la raccourcit, plafonné à 30 secondes (`RobotsTxt`, `ClientSiteSalle`).
- Chaque site est une classe qui étend `SourceSiteSalle` ; en ajouter un revient à écrire sa classe et déclarer son bean.
- Un site qui répond vide alors que la base a des concerts à venir est un échec : aucune absence n'est comptée.
- Les pages de test sont des copies réelles des sites.

## Enrichissement (chaque nuit)

Il n'apporte pas de concerts : il fiabilise le référentiel.

- **Rotation** : chaque salle et chaque artiste a un jour de passage dans la semaine (`jour_batch`), pour qu'une entité en échec répété n'accapare jamais le cycle.
- **Wikidata** : lu sur le service de requêtes de nouvelle génération (`query-next.wikidata.org`, QLever), l'ancien (`query.wikidata.org`, Blazegraph) étant arrêté le 30 juin 2027 et saturé (60 s de calcul par minute et par client). Les candidats d'un nom viennent de l'API de recherche d'entités de Wikidata (20 au plus), leurs propriétés d'une requête SPARQL sur ces seuls candidats. Recherche par nom puis contrôle du type (musicien, groupe, humoriste, auteur comique pour un artiste ; exclusion des entités administratives, des œuvres d'art visuelles (sculpture, statue, peinture : « La Nuit » de Maillol n'est pas un club), des voies (rue, impasse, route, boulevard) et exigence de coordonnées pour une salle), alias compris, périmètre France.

  Requêtes groupées, quatre secondes entre deux appels (l'écart double après chaque 429 puis se résorbe), reprises sur 429, 502 et 503. Une salle positionnée par une billetterie à plus d'un kilomètre de sa fiche Wikidata est signalée dans les journaux d'administration (un rappel par mois), et une alerte d'enrichissement ne part que si une source est en panne ou ne répond plus que du vide. Une ambiguïté (deux candidats plausibles) est signalée, jamais tranchée.
- **Replis de recherche de salle** : nom complet, puis tronqué au premier séparateur, puis sans son dernier mot (ville accolée au nom).
- **Nominatim** : pour une salle positionnée sans identifiant Wikidata, recherche « nom, ville » dans un carré d'environ 2 km ; l'objet OpenStreetMap retenu porte une étiquette `wikidata`, un nom égal ou fortement compatible et se trouve à 300 m au plus. Repli sur le nom tronqué au séparateur.
- **Commune Wikidata** : l'ancêtre administratif qui porte un code INSEE, hors arrondissement municipal, par une déclaration en cours (sans date de fin : Le Bikini, à Toulouse jusqu'en 2001). La ville d'une salle qui porte un élément Wikidata suit cette commune quand les concerts la confirment, que sa position vienne de Wikidata ou des billetteries ; une salle sans aucune ville reçoit la commune de sa position, par géocodage inverse dans le même département (20 salles par nuit) : l'élément Wikidata de l'Opéra-Comique n'a aucune localisation. La propriété « situé dans » seule désigne souvent un quartier ou un arrondissement (« Saint-Thomas-d'Aquin »), qui devenait la ville de la salle et faisait rejeter les candidats parisiens.
- **Commune par position** : pour une salle sans élément Wikidata dont la position vient des billetteries, un géocodage inverse Nominatim (20 salles par nuit, la plus anciennement vérifiée d'abord, revérifiée tous les 90 jours) donne la commune réelle (ville, bourg ou village, jamais l'intercommunalité). La ville de la salle est alignée si cette commune est du même département et diffère de la ville publiée par les billetteries (Le K : Tinqueux et non Reims) ; chaque correction est journalisée.
- **Deezer** : nom canonique et identifiant. Un candidat dont le nom normalisé est identique l'emporte toujours sur un homonyme plus populaire. Un candidat n'est retenu que s'il est identique ou une variante orthographique du nom recherché (espaces en plus ou en moins, article initial, une lettre ajoutée ou retirée dans un mot d'au moins cinq lettres) : une lettre remplacée ou un mot différent est un autre artiste, quelle que soit la similarité (« U2 Experience » pour « Lux Experience », « Abba Gold » pour « Ebba Gold »). Les spectacles (théâtre, humour) et les concerts Eventim sans catégorie en sont exclus, Deezer ne référençant que des musiciens.
- **Alias d'artiste** : lus pour tout artiste au Q-ID connu ; un nom Ticketmaster égal à un alias (nom de scène) est accepté sans intervention.
- **Ticketmaster** : l'identifiant Ticketmaster porté par Wikidata (P7354, ancien format numérique) n'a pas de correspondance connue avec les identifiants d'attraction ; il est seulement journalisé.
- **Contrôles a posteriori** : un `wikidata_id` dont le type ne correspond plus à la salle est invalidé, coordonnées comprises ; sa cohérence se juge par la position de l'élément face à celle des lieux publiés (4 km : au-delà, l'élément désigne un autre lieu ; la salle Paul Bouin de Basse-Goulaine, à 7 km, passait pour la Salle Paul Fort de Nantes), la commune seulement à défaut de coordonnées. Ce contrôle ne fait que signaler ; il est précédé chaque nuit d'un réalignement de la position d'une salle positionnée par Wikidata sur la coordonnée actuelle de son élément (au-delà de 100 m), si bien qu'un écart restant désigne un élément d'un autre lieu, non une position périmée.

  La découverte écarte un élément dont la coordonnée n'est pas plausible pour le département de la salle, même sans ville ni code postal (Notre-Dame de Paris proposée pour une « Cathédrale » de la Marne). Une collision n'est signalée qu'entre deux salles d'un même secteur (même département, moins de 20 km). Une collision (deux salles pour un même élément) ne fusionne que si les noms désignent fortement le même lieu et si la salle qui porte déjà l'élément est positionnée par ses lieux publiés : positionnée par Wikidata, elle est toujours proche de l'élément qu'elle porte, même à tort (le Théâtre Montparnasse, porteur de l'élément du Théâtre de Poche, l'avait absorbé).

## Du concert brut à l'événement

Chaque lot de 500 concerts traverse, dans cet ordre :

1. **Concerts passés** écartés.
2. **Identités par source** : un identifiant de lieu ou d'artiste déjà connu donne directement la salle ou l'artiste. Un mapping de lieu dont le département ne correspond plus au concert est rejeté, et réassigné à la bonne salle une fois celle-ci trouvée.
3. **Positions** : la position publiée de chaque lieu est enregistrée sur son mapping, et sur sa salle si celle-ci n'a ni position Wikidata ni position de source.
4. **Salles** : rapprochement des noms dans le lot et avec la base, puis renommage par la source de référence (voir plus bas).
5. **Artistes** : rapprochement flou avec l'existant ; un nom corrompu par une résolution Deezer erronée est corrigé d'après l'URL de l'événement. Deux formes d'un même nom selon la billetterie (« Damien Gillard » / « Damien Gillard « Rude » ») ne sont pas une corruption : la forme complète est gardée, sans quoi le nom changeait à chaque passage.
6. Seconde passe sur les salles, dédoublonnage du lot, rattachement par nom normalisé exact.
7. **Événement** : existant (même artiste normalisé, date, heure et salle), sinon même salle et même date avec artiste doublon et heures compatibles, sinon même salle, date et heure avec la même affiche, sinon création. L'observation de la billetterie y est ajoutée ou mise à jour. Un produit « Artiste - Titre » dont la partie artiste est l'artiste recherché seul n'est pas l'affiche d'un festival : ses séances titrées du seul nom du spectacle restent gardées (Les Voix de Carmen). Le repli par code postal d'un lieu Eventim ne rattache que les produits de ce lieu, y compris quand la réponse est tronquée.

   Un titre Eventim qui annonce plusieurs artistes (« Vitaa & Slimane ») donne un principal, le premier nom annoncé, et des invités, quel que soit le chemin de collecte (artiste, lieu ou région) ; les invités des concerts fusionnés d'un lot sont réunis, et chaque nuit la fiche d'un artiste que le plateau d'une autre fiche du même créneau nomme rejoint cette dernière. Quand le dédoublonnage du lot a absorbé le concert d'une autre billetterie dans celui-ci, l'observation déjà connue de cette autre billetterie est rafraîchie aussi, ainsi que sa fiche (absences remises à zéro, même jour) : un produit publié ne vieillit plus parce que l'autre billetterie le publie aussi.

**Heures compatibles** : 3 minutes d'écart au plus, ou une fiche « package » d'un côté. Une matinée et une soirée restent deux événements.

**Même affiche** (`CorrespondanceArtiste.estMemeAffiche`), seulement sans artiste reconnu des deux côtés : tous les mots significatifs d'un intitulé figurent dans l'autre, une fois retirés les mots d'accompagnement (première partie, invité, tournée, feat, avec, x…) et les années. Une billetterie annonce « A + première partie B », l'autre « A & B ».

**Report Ticketmaster** : un report republié sous une autre adresse est rattaché par l'identifiant de manifestation (`idmanif`) ; date et heure sont alignées, sauf ambiguïté (plusieurs séances le même jour) ou créneau déjà occupé.

**Statut** : jamais effacé par une source qui ne le connaît pas, et jamais ramené en arrière depuis un report ou une annulation.

**Disparition** : un concert absent d'une récupération qui couvrait sa date gagne une absence ; à 5, il est noté « à vérifier » ; à 50, il est proposé à l'administrateur pour suppression. Aucune absence n'est comptée sur un périmètre injoignable (panne réseau) ni sur une réponse incomplète (quota refusé, erreur HTTP) : les concerts reçus sont gardés, la recherche par département ne couvre que les dates reçues. Une récupération hors cycle (ajout d'un artiste) ne compte aucune absence. Une salle que les billetteries ne renvoient plus du tout (au moins trois fiches à venir, toutes absentes au moins cinq fois) est signalée dans « À traiter » au lieu de voir ses concerts proposés à la suppression.

## Trouver la salle d'un concert

Dans l'ordre, chaque étape par nom étant soumise au veto de position (salle trop éloignée du lieu, ou code postal connu différent de celui du lieu sans que les noms soient identiques) :

1. **Par position** : salle à moins de 300 m du lieu publié, même département, nom doublon sans qualificatif de sous-salle divergent. Deux salles mitoyennes aux noms distincts restent distinctes.
2. **Nom exact** dans le département.
3. **Tokens** : meilleur candidat du département par recoupement de mots, validé par la règle de doublon.
4. **Sous-salle** : un nom « Complexe - Salle » (tiret précédé ou suivi d'une espace, « Th » développé en « Théâtre ») résout le complexe puis crée ou retrouve sa sous-salle ; si la recherche par mots trouve le complexe lui-même sans le qualificatif, la sous-salle est aussi créée plutôt que d'y fondre ses concerts.
5. **Clé forte** : salle d'un concert déjà en base avec même artiste, date, heure et département (noms sans rapport : « Ed&n » / « Espace Dollfus Noack »), parmi les candidats géographiquement cohérents ; seule la distance excessive l'écarte, jamais un code postal différent (les billetteries divergent sur le code postal d'un même lieu).
6. **Dernier recours** : création à la position publiée ; sans position, géocodage « nom, ville » (Nominatim), point retenu seulement s'il tombe dans le département du concert (1,5 fois le rayon du département), puis salle connue à moins de 500 m ; sinon création.

**Identité déclarée aux services externes** : Nominatim et Wikidata reçoivent `Strapontin/<version courante> (<adresse du projet>; <contact>)`, définie à un seul endroit. Le contact est la clé `CONTACT_EMAIL` de la configuration applicative (modifiable en administration, sans redémarrage) : aucune adresse personnelle n'est écrite dans le code. L'adresse du projet est la propriété `strapontin.projet.url`, reprise par le lien du code source de la page d'aide.

**Veto de position** : une salle trouvée par son nom mais géolocalisée à plus de 20 km du lieu publié est écartée. Les positions publiées s'écartent parfois de plusieurs kilomètres (centre-ville publié pour une salle de périphérie), d'où ce seuil large. Entre 300 m et 1 km, elle l'est aussi quand les noms ne sont pas fortement compatibles (mots spécifiques, sans Levenshtein ni pivot) : deux salles voisines d'un même quartier (Élysée Montmartre, Théâtre Montmartre-Galabru). Seule une position fiable compte : tirée des lieux publiés, ou Wikidata confirmée par un lieu positionné ; un géocodage du nom ou un élément Wikidata homonyme écartait la bonne salle.

**Département** : toute recherche par nom est filtrée par département, avec repli sur celui des concerts déjà rattachés si la salle n'en a pas. Une salle homonyme d'une autre ville est créée avec une clé distincte (`nom département`).

**Renommage** : seule la source de référence d'une salle la renomme (Ticketmaster si elle y est connue, sinon toute source). Si cette source la publie sous plusieurs noms, seul un nom strictement meilleur (accents, casse) remplace le nom en base, sinon la salle changeait de nom à chaque cycle (« L'Olympia » / « LOlympia »). Deux noms qui ne diffèrent que par les espaces ou l'apostrophe (« Theatre de L'Atelier » chez Ticketmaster, « Théâtre de lAtelier » chez Eventim) sont une même graphie : le nom en base ne change que pour une graphie strictement meilleure.

## Règles de doublon

**Salles** (`core.CorrespondanceSalle.estDoublonSalle`), sur les noms normalisés :

- Levenshtein normalisé de 0,75 au moins, ou inclusion des caractères ;
- Jaccard de plus de 0,5 sur les mots spécifiques ;
- mot pivot spécifique de 7 lettres au moins, avec un Jaccard de plus de 0,3 et au moins deux mots spécifiques de chaque côté ;
- égalité sans espaces (« LOlympia » / « L'Olympia ») ;
- tous les mots spécifiques (4 lettres au moins, deux au moins de chaque côté) du nom le plus court présents dans le plus long.

Une commune de trois mots ou plus accolée aux deux noms est retirée avant la comparaison, ainsi que celle qu'Eventim répète (« le safran brie comte robert brie comte robert ») : deux lieux distincts d'une même commune (Le Potomak, Le Safran) ne se rapprochent plus sur les seuls mots de la commune. Les mots spécifiques excluent les termes génériques (théâtre, château, casino, parc, église, saint…) ; « arena » est volontairement conservé. Les critères par mots ignorent le suffixe d'arrondissement d'Eventim (« … Paris 08 »).

Le pivot ignore aussi les mots de fin communs aux deux noms, la ville qu'Eventim accole (« L'Empreinte Savigny-le-Temple » / « Espace Prévert Savigny-le-Temple »), et « comédie », trop répandu pour rapprocher seul deux théâtres ; ce mot reste compté dans le Jaccard, sans quoi « Casino de Paris » et « Comédie de Paris » se réduiraient à la ville. Ces garde-fous empêchent le rapprochement de lieux distincts (Corum/Rockstore, Grande/Petite Halle de la Villette, Kursaal/La Rodia…). Sans aucun signal de lieu, le pivot et l'inclusion de caractères, les plus faibles, sont désactivés. Deux qualificatifs de sous-salle différents (« Grande Seine » / « Auditorium ») empêchent toujours le rapprochement.

**Artistes** (`core.CorrespondanceArtiste.estDoublonArtiste`) :

- Jaro de 0,95 au moins (troncatures : « aliz » / « alizee ») ;
- inclusion d'au moins 0,65 de la longueur (« star academy » / « star academy 1 ») ;
- égalité sans espaces (« N'Dour » / « NDour ») ;
- préfixe de mots complets d'au moins deux mots (« jay z » / « jay z 30 »), jamais un prénom seul.

`$` est supprimé, `&` devient `and`. Les hommages et tributes sont refusés à l'ajout.

## Fusions et contrôles nocturnes

Une salle renommée garde deux noms sans rapport : deux salles qui partagent une même séance (artiste, date, heure à moins d'une heure) et dont les positions de billetterie sont à 200 m au plus sont fusionnées sans critère de nom (L'Échappée / Théâtre de Châtillon). Les autres garde-fous restent : département, qualificatif de sous-salle, salles fiables, paires déclarées distinctes.

**Fusions automatiques**, seulement sur preuve forte :

- une fiche périmée (absente depuis 3 passages au moins, non maintenue par un administrateur), fusionnée dans l'événement vivant de même URL et de même date, ou de même manifestation Ticketmaster à la même date apparu plus d'une heure après la dernière vue de la périmée (deux séances vues au même passage restent distinctes) ;
- un produit Eventim republié à une autre date ou à une autre heure : l'ancienne fiche (au moins 3 absences, aucune autre billetterie, non maintenue par un administrateur) rejoint l'unique fiche vivante du même produit dans la même salle ;
- un concert qu'Eventim republie dans une autre salle sous un autre produit : l'ancienne fiche, que seul Eventim entretenait et qu'il ne renvoie plus depuis l'arrivée de la nouvelle (plus vue depuis plus d'un jour), rejoint l'unique fiche vivante du même artiste, du même jour et du même département, à moins d'une heure ;
- une même séance publiée par deux billetteries à moins de deux heures d'écart (ouverture des portes chez l'une, début du spectacle chez l'autre), seule de son artiste dans la salle : une seule fiche ;
- une séance publiée sans heure par une billetterie, devenue absente, et avec une heure par l'autre : la fiche sans heure rejoint la fiche horodatée vivante de la même salle ;
- un produit dont le titre désigne une visite ou un accès prioritaire seul (« Visite … », « Priority Pass », « Fast Track ») n'est pas un concert, chez Eventim comme chez Ticketmaster ; un billet combiné avec un spectacle (titre contenant « + ») reste affiché et son titre annonce la visite ;
- un titre « nom + salle » (« Sidiki Diabaté à l'Accor Arena ») ne remplace jamais le nom d'artiste déjà en base, et un nom déjà allongé ainsi est ramené au nom court ;
- un élément Wikidata qui porte plusieurs identifiants Deezer ou Ticketmaster n'en fixe aucun : la résolution par nom de Deezer prend le relais (le nom exact l'emporte) ;
- rattachement par proximité GPS d'un lieu géocodé (dernier recours) : jamais à une salle que la même billetterie nomme déjà autrement, deux noms sans mot commun d'une même source désignant deux lieux voisins (Les Caves Saint-Sabin à 66 m de La Comédie Bastille) ; le cas voulu reste une salle connue d'une autre billetterie seulement (Eventim « Ed&n » / Ticketmaster « Espace Dollfus Noack ») ;
- signalement `wikidata_coordonnees_divergentes` : clos quand la salle porte un élément Wikidata ou n'existe plus ;
- un concert déplacé : fiche périmée et un seul événement vivant de même artiste, date, heure et département dans une autre salle, avec une source commune (plusieurs candidats : journalisé, jamais deviné) ;
- deux événements de même salle, date et heure à la même affiche, sans artiste reconnu ;
- une même séance publiée sans heure par une billetterie et à une heure par l'autre (Sting à Aluna : Ticketmaster sans heure, Eventim à 16 h) : la fiche sans heure rejoint la fiche horodatée quand elles sont les seules du même artiste, de la même salle et du même jour, vivantes et de sources différentes ;
- un même spectacle publié sous deux intitulés (« Lady Macbeth de Mzensk » / « of Mtsensk ») : les deux seuls événements de leur salle à ce créneau, l'un Ticketmaster seul, l'autre Eventim seul, sans artiste reconnu ni fiche annulée, dans une salle non signalée comme mélangeant plusieurs lieux ; dans un théâtre à plusieurs scènes (quatre créneaux à deux fiches ou plus), seuls des intitulés qui se ressemblent (au moins deux mots significatifs communs couvrant les trois quarts du plus court) sont réunis, jamais deux spectacles distincts au même créneau (« Marlaguette » / « La flûte enchantée ») ;
- deux salles qui partagent un concert identique, aux noms doublons, de même département, toutes deux géolocalisées à moins de 500 m l'une de l'autre (5 km si elles partagent au moins deux concerts identiques : une position de billetterie peut être fausse de plusieurs kilomètres), hors complexe et sous-salle, jamais déclarées distinctes, ni l'une ni l'autre signalée comme mélangeant plusieurs lieux ;
- deux salles dont des lieux publiés sont à moins de 50 m sous des noms qui désignent sans ambiguïté le même lieu (mots du nom seulement, élisions (article collé au mot : « lessaion » / « essaion ») et mots d'activité comme « cinéma, musique » ignorés : « L'Européen » / « Leuropeen Paris 17 »), de même département, mêmes exclusions ; La Cigale et La Boule Noire restent distinctes.

Chaque fusion conserve toutes les observations et tous les lieux des deux salles, reporte les correspondances des utilisateurs et est journalisée, lieux reportés compris.

**Contrôles**, publiés dans « À traiter » et refermés d'eux-mêmes une fois la donnée corrigée :

- lieux d'une même salle dispersés (plus de 20 km, plus de 1 km avec des codes postaux différents, ou plus de 300 m avec des noms qui ne sont pas fortement compatibles) ;
- lieux de deux salles distantes de moins de 50 m, aux noms compatibles (salles voisines et position par défaut d'une billetterie exclues) ;
- position Wikidata à plus de 4 km des lieux de la salle (même mesure que le contrôle de cohérence ci-dessus) ;
- position hors du département de la salle (une position géocodée y est celle d'un homonyme et s'efface d'elle-même) ;
- salle aux concerts sur plusieurs départements ; salle suivie déjà reconnue contaminée ;
- salle hébergeant des lieux de noms incompatibles (un nom réduit à des mots génériques et à la ville de la salle n'en est pas un) ; doublons de salles par inclusion de noms ;
- une même production dans deux salles d'une même commune le même soir, ou deux fiches d'une même salle (`seance_dans_deux_salles`, le détail nomme alors une seule salle) : signalée seulement si les deux salles sont à 2 km au plus (ou sans position connue) et si les deux fiches ne portent pas chacune un produit Eventim distinct (deux productions de même titre), une salle à laquelle plus de trois créneaux doubles sont reconnus est un théâtre à plusieurs salles et n'est pas signalée tant que les titres de ses fiches simultanées ne sont pas des variantes d'un même programme (église aux concerts à répétition : Madeleine) (`creneau_double_meme_source`) ; un type de signalement qui dépasse 200 entrées actives en un passage écrit un avertissement dans le journal ;
- ville d'une salle contredite par sa position (`ville_salle_divergente`) : la position d'une billetterie, imprécise près d'une limite communale, tombe dans une autre commune alors que les concerts de la salle nomment sa ville actuelle ; la ville est gardée et le signalement se referme quand ville et position s'accordent, sauf si le code postal de la salle est celui de la position (la ville est alors alignée) ; une ville écrite en abrégé (« St Étienne » pour « Saint-Étienne », « Ste » pour « Sainte ») est la même ville : aucun signalement, et l'écriture de la salle est gardée ;
- fiche à venir suivie par un utilisateur que ses sources ne renvoient plus depuis environ deux jours (`fiche_suivie_en_absence`) : une billetterie peut retirer un produit encore en vente ailleurs, l'heure de la fiche est alors celle de la dernière lecture et se vérifie sur le site de la salle ;
- fiche à venir portant une adresse de prestation, d'hospitalité ou d'accès prioritaire (`produit_prestation_visible`), quelle que soit la billetterie ;
- fiche qui reçoit un doublon à la fusion nocturne trois nuits sur sept (`fusion_nocturne_repetee`) : la résolution à l'écriture ne rattache pas la republication, la fusion ne fait que corriger après coup ;
- cycles dans la hiérarchie complexe et sous-salle ; événements sans salle ni artiste depuis 14 jours ;
- invariants de données (clés orphelines, sessions sans appareil, notifications bloquées, migration en échec, comptes incohérents, identifiant externe dupliqué).

La position d'une salle sans position Wikidata est recalée chaque nuit sur la médiane de ses lieux.

Tout signalement se referme seul à la vérification suivante quand sa condition a disparu, quel que soit le contrôle qui l'a posé ; un test échoue si un contrôle publie un signalement sans prévoir sa fermeture.

## Séance annulée par une seule billetterie

Un concert ne passe à « Annulé » que si aucune autre source ne le vend encore (statut vu depuis moins de 8 jours). Une fiche annulée ne revient en vente que si une vente est observée après la dernière annonce d'annulation : qu'une billetterie cesse de la renvoyer ne suffit pas. Le désaccord reste signalé dans l’onglet « À traiter ».
