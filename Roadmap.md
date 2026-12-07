# Roadmap

Ce qui est prévu. L'historique des versions n'est pas recopié ici : il est affiché dans l'application (page `/changelog`, source `front/src/pages/changelogVersions.js`) et publié dans les [releases GitHub](https://github.com/Sietch-Tabr/strapontin/releases).

## À venir

### 3.2.3

Liste à jour : `gh issue list --milestone 3.2.3 --state all`.

Livrés dans le jalon :

- Données et sources : #1621 (`purger:salles` et sous-salles), #1622 (titre à deux artistes), #1624 (observation Eventim non rafraîchie), #1647 (titre de spectacle pris pour un festival), #1648 (repli par code postal), #1649 (pass de plusieurs jours, « date à confirmer »), #1650 (théâtres à plusieurs scènes), #1651 (annulation annoncée), #1652 (salles sans département à l'étranger), #1653 (notification de la fiche suivie en absence), #1655 (salles sans position, géocodage).
- Textes et menus : #1641 à #1646 (digest, e-mails de compte, gabarits, messages, alertes d'administration, titres d'onglet).
- Audit de sécurité du 01/12 : #1625 (sessions anonymes), #1628 (sessions : plafond, durée absolue, renommage), #1629 (ré-authentification), #1630 (corps et réponses bornés), #1632 (verrouillage par couple identifiant et adresse, TOTP atomique), #1633 (journaux), #1636 (liens et cookies du front), #1637 (outils de test refusant la production), #1638 (valeurs hors bornes), #1639 (webhook Resend dédupliqué), #1640 (`robots.txt` complet).

Restent ouverts : #1561 (archives `.tar.gz`, pas avant le 11/12/2026), #1623 (Le Kilowatt), #1626, #1627, #1631, #1634, #1635 (livraison et durcissement du serveur de production), #1654 (Rond-Point, diagnostiqué).
