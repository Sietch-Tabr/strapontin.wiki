# Design et navigation

Les conventions de l'interface : styles, thème, navigation, comportement sur mobile, application installable, accessibilité. Les règles de code correspondantes sont dans `.claude/rules/frontend-vue.md`.

## Styles

- CSS sans framework, classes en français (BEM), dans `front/src/styles/` : `base.css` (variables, reset), `layout.css` (navigation, contenu), `components.css` (composants partagés), `pages.css`. Une classe utilisée par un seul composant vit dans son `<style scoped>`.
- Police système, aucune police web.
- Palette sobre : neutres et une seule couleur d'accent, dans les deux thèmes.

## Charte graphique

Un même rôle a partout le même aspect ; `front/src/charte.test.js` le vérifie à chaque build.

- Boutons : action principale `bouton-primaire` (une par zone ou dialogue), secondaire `bouton-secondaire`, annulation et action discrète `bouton-texte`, destructive `bouton-danger`, choix parmi des options `bouton-bascule` (option retenue `actif`), icône seule `bouton-icone`. Taille réduite `bouton-petit` dans les zones denses.
- Dialogues : l'action d'abord, « Annuler » ensuite ; confirmation simple par le composant partagé `DialogueConfirmation`.
- Badges, alertes, champs, blocs de réglage : classes partagées uniquement. Un composant peut placer un élément, jamais en changer l'aspect, et une classe partagée sans usage est supprimée.
- Rôles partagés : `cadre` (bordure arrondie, avec `cadre-fond`, `cadre-large`, `cadre-serre`, `cadre-avertissement`), `texte-secondaire`, `texte-note` et `texte-discret` (couleur atténuée, trois tailles), `nav-lien` (barre latérale et tiroir), `champ-compact` (zones denses de l'administration).
- Un bouton de formulaire garde la largeur de son libellé ; une action discrète (`bouton-texte`) est soulignée pour se reconnaître sans survol ; `bouton-mini` réduit une action secondaire posée près d'une action principale ; le remplissage de l'action principale vient de `--action-bg`/`--action-fg`, grises en thème sombre, avec un contraste contrôlé.
- L'aspect ne dépend que de variables de `base.css` : teintes de statut des badges, voiles et ombres, icônes dont le trait suit le thème, échelle d'espacement (`--espace-N`, N en huitièmes de rem), tailles de police (`--texte-*`), rayons (`--radius-*`). Aucune couleur ni dimension en dur dans une feuille ou un composant, aucune valeur de repli sur une variable, et le thème sombre se réduit à la redéfinition de ces variables. Seule la page hors ligne du service worker, autonome, porte ses propres valeurs.

## Thème

Automatique (préférence de l'appareil), clair ou sombre. La classe `sombre` est posée sur `<html>`. Le choix est enregistré dans un cookie (un an, pas de flash au chargement) et dans le compte (`user_config.theme`), pour suivre l'utilisateur d'un appareil à l'autre : à la connexion, le thème du compte l'emporte sur celui de l'appareil.

## Navigation

| Largeur      | Navigation                                                                                                                    |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| 1024 px et + | Barre latérale fixe : Accueil, Mes spectacles, Découverte, Mes artistes, Mes salles, puis Administration, Paramètres, Aide, Nouveautés |
| moins        | Barre du bas (Accueil, Spectacles, Découverte ; le lien garde « Mes spectacles » comme nom accessible) et bouton « Plus » ouvrant un tiroir pour le reste                         |

- Le tiroir est un `<dialog>` natif : fermeture par le fond, Échap ou glissement vers le bas.
- Un compteur sur Accueil indique les concerts d'artistes suivis pas encore vus ; il s'efface à la visite de l'accueil.
- Un point sur Nouveautés signale une version pas encore consultée.
- Toutes les pages, y compris la connexion, sont des routes Vue ; les transitions utilisent l'API View Transitions quand le navigateur la propose.

**Titre d'onglet** : « Nom de la page · Strapontin » (`utils/titrePage.js`, nom lu dans `meta.titre` de la route) ; l'accueil garde « Strapontin » ; les pages de connexion, de code de vérification, de mot de passe oublié, de nouveau mot de passe et de premier compte administrateur ont leur propre titre. Les entrées de menu portent le même nom que le titre de leur page (« Accueil », « Mes spectacles », « Invitations », « Journaux »).

**Pages à onglets** (Paramètres, Administration) : un onglet par sous-composant, chargé à sa première ouverture et conservé ensuite (`KeepAlive`). L'onglet actif figure dans l'adresse (`#compte`, `#a-traiter`…) ; sur mobile, les onglets deviennent une liste déroulante.

## Mobile

- Un seul DOM pour toutes les tailles d'écran : rien n'est dupliqué ni caché par CSS selon l'appareil.
- **Tableaux** : tous passent en cartes sous 700 px de large grâce à la classe partagée `table-cartes` ; chaque cellule reprend le libellé de sa colonne (`data-label`). Un test refuse tout tableau sans cette classe.
- Aucun défilement horizontal de la page (vérifié par les tests de bout en bout à 360 px).
- Les filtres de Mes spectacles et Découverte sont repliés sous 1024 px et s'ouvrent d'un bouton.

## Bannières

- **Bannière d'information**, publiée depuis l'administration : bandeau en haut de page, vérifié chaque minute. Information et avertissement se ferment seuls, le décompte étant suspendu au survol et au focus clavier ; une erreur reste jusqu'à fermeture.
- **Communication d'incident** : bandeau persistant sur toutes les pages, y compris la connexion, masquable par chaque utilisateur.

## Application installable

- Manifeste servi par `/manifest.json`, avec trois raccourcis (Mes spectacles, Découverte, Nouveaux concerts).
- Service worker construit par `@unplugin-pwa/vite` (stratégie `buildSW`, script classique) : il précharge les fichiers de l'application ; les fichiers à empreinte sont mis en cache un an, `index.html` et `sw.js` jamais.
- À chaque nouvelle version, le service worker prend la main immédiatement et l'application se recharge derrière un écran « Mise à jour en cours ».
- Hors connexion, une page de secours s'affiche si l'application ne démarre pas.
- Les dernières listes de l'utilisateur (accueil, Mes spectacles, Découverte, artistes, salles, session) sont gardées dans le navigateur. Sans connexion, ou si le serveur ne répond pas en 5 secondes (15 sans copie gardée), elles s'affichent avec leur ancienneté ; une connexion lente est signalée au bout de 3 secondes. L'application sonde le serveur toutes les 15 secondes et se recharge d'elle-même, une fois par minute au plus, dès qu'il répond. Rien n'est gardé pour une recherche, et tout est effacé à la déconnexion, sur une session expirée et sur les pages de connexion. Le lancement à froid d'une application installée sur iOS n'a pas été testé.
- Serveur arrêté ou muet : un appel qui n'obtient aucune réponse (réseau coupé, délai dépassé, 502/503/504) affiche « Serveur injoignable » ; l'état s'efface dès qu'une réponse arrive (même une erreur 404 ou 401 : le serveur répond). C'est distinct de « Connexion lente », qui ne dit qu'une attente de plus de 3 secondes. Les appels d'arrière-plan (bannière toutes les 60 secondes, sonde de reconnexion) ne signalent jamais de lenteur.
- Sans aucune copie gardée (premier lancement, juste après une connexion), une liste qui ne peut être lue fait afficher l'écran « Vous êtes hors ligne » à la place des pages, sans toast d'erreur ni attente de 15 secondes pour les listes suivantes ; la sonde de reconnexion recharge l'application dès que le serveur répond. Ce bandeau de données gardées n'apparaît jamais à côté de cet écran.

## Accessibilité

Objectif WCAG 2.1 niveau AA.

- Lien d'évitement vers le contenu, titre de page, taille de police relative (préférence du navigateur respectée).
- Libellé associé à chaque champ ; dialogues nommés par leur titre (`aria-labelledby`) ; icônes décoratives masquées aux lecteurs d'écran.
- Navigation : page courante signalée (`aria-current`), cibles tactiles de 44 px au moins.
- Messages d'erreur annoncés immédiatement (`role="alert"`), confirmations poliment (`role="status"`).
- Contrastes de 4,5:1 au moins ; focus visible sur tous les champs.
- Animations supprimées quand le système demande moins de mouvement (`prefers-reduced-motion`).
- Contrôle automatique : `eslint-plugin-vuejs-accessibility`, plus un test des gabarits (tableaux et dialogues).
