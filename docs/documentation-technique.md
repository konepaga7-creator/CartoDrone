# CartoDrone — documentation technique

> Remplacez chaque ligne en italique par votre texte, puis supprimez ce message.

## Description

CartoDrone est un site web pédagogique créé pour un cours de pédologie. Il montre comment cartographier une parcelle avec un drone et un GPS, comment réaliser et lire une fosse pédologique, et comment comprendre les analyses du sol. Il s'adresse aux futurs élèves du cours de pédologie et aux agriculteurs. Un outil de recommandation indique si une culture peut réussir sur la parcelle et quels apports prévoir.

## Liens

- Site en ligne (GitHub Pages) :
- Dépôt GitHub :
- Maquette (Figma) :

## Arborescence

cartodrone/
├── index.html                  page d'accueil
├── pages/
│   ├── cartographie.html       la cartographie par drone
│   ├── fosse.html              la fosse pédologique
│   ├── analyses.html           les analyses du sol
│   ├── recommandation.html     l'outil de recommandation
│   ├── a-propos.html           à propos du projet
│   └── contact.html            le formulaire de contact
├── css/
│   └── style.css               la feuille de style, commune à toutes les pages
├── js/
│   ├── script.js               le JavaScript commun (menu, formulaire)
│   └── donnees.js              les données : besoins des cultures et analyses du sol
├── images/                     les photos et dessins du site
├── videos/                     les capsules vidéo
└── docs/
    ├── documentation.md        ce document
    ├── rapport-cartographie.md rapport sur la cartographie par drone
    └── rapport-fosse.md        rapport sur la fosse pédologique

## Pages et fonctionnalités

Page	Ce qu'on y trouve	Ce que le visiteur peut faire
Accueil	Le titre, une carte de parcelle, 3 cartes (cartographie, fosse, analyses), un bandeau vers l'outil	Aller vers chaque catégorie ou vers l'outil de recommandation
Cartographie	Les 4 étapes de la mission, la photo du drone, la capsule vidéo, une ressource web	Lire, regarder la vidéo, ouvrir la ressource
Fosse pédologique	Les 4 étapes pour réaliser la fosse, la description des horizons, la vidéo, une ressource web	Lire, regarder la vidéo, ouvrir la ressource
Analyses du sol	Un tableau des résultats (pH, matière organique, azote, phosphore, potassium) avec des barres de niveau	Lire les résultats, aller vers les recommandations
Recommandation	Une liste de cultures et un résultat	Choisir une culture et lire si elle peut réussir, avec les apports à prévoir
À propos	À quoi sert le site, pour qui, ce qu'on y apprend	Lire, aller vers la page Contact
Contact	Un formulaire (nom, e-mail, profil, type de demande, superficie, message, accord)	Remplir et envoyer le formulaire

## Choix techniques

### HTML

Balises sémantiques : <header>, <nav>, <main>, <section>, <footer>. Chaque page a un seul <h1>, puis des <h2> et des <h3> dans l'ordre.
Menu : une liste <ul> de liens dans un <nav aria-label="Menu principal">. Le lien de la page en cours porte aria-current="page".
Images : chaque image a un texte alternatif (alt) et ses dimensions (width et height).
Vidéo : la balise <video controls> affiche les boutons de lecture et un texte de secours.
Tableaux : les titres de colonnes et de lignes utilisent <th scope="col"> et <th scope="row">.
Formulaires : chaque champ a un <label for="…"> relié à son id. Les champs obligatoires ont required, et type="email" fait vérifier l'adresse par le navigateur.
Résultat de la recommandation : la zone du résultat a aria-live="polite", pour qu'un lecteur d'écran lise le nouveau résultat.
Langue : <html lang="fr"> sur toutes les pages, avec un <title> et une meta description propres à chaque page.

### CSS

Charte graphique : toutes les couleurs sont des variables dans :root (--vert-fonce, --vif, --menthe, --fond, --encre, --texte…), écrites une seule fois puis réutilisées avec var(--nom). La police est Inter, la même que dans la maquette Figma.
Mise en page : Flexbox. Sur téléphone, les blocs sont l'un sous l'autre (flex-direction: column). Sur ordinateur, ils sont côte à côte (row).
Mobile first : le début du fichier décrit le téléphone, puis un seul point de rupture adapte l'ordinateur : @media (min-width: 800px).
Pourquoi 800 px : c'est à partir de cette largeur que les 7 liens du menu tiennent sur une seule ligne et que deux colonnes restent lisibles (le texte et la photo, le tableau et l'aide).
Tableaux : un tableau trop large défile de gauche à droite dans son bloc (overflow-x: auto), sans élargir la page.
Images et vidéos : max-width: 100% empêche toute image de dépasser son bloc.
Accessibilité : un contour visible au clavier (:focus-visible), et les animations sont coupées si le visiteur le demande (prefers-reduced-motion).

### JavaScript

- *Menu : comment il fonctionne, au clavier compris.*
- *Outil de recommandation : les données (`donnees.js`), le calcul (formules, unités), l'affichage du résultat.*
- *Formulaire de contact : les champs ajoutés, la validation, les messages.*

### Performances

*Poids des images et des vidéos avant et après optimisation, score Lighthouse.*

## Tests réalisés

| Test | Outil | Résultat |
|---|---|---|
| Validation HTML (chaque page) | validator.w3.org | |
| Validation CSS | jigsaw.w3.org/css-validator | |
| Accessibilité | WAVE ou axe DevTools | |
| Navigateurs | Chrome, Firefox, Edge, Safari | |
| Appareils | téléphone, tablette, ordinateur | |
| Lighthouse | outils de développement de Chrome | |

## Difficultés rencontrées et solutions

*Au moins 3 : le symptôme, la cause, la correction.*

## Sources et crédits

*Sources des données agronomiques, des images, des vidéos et des musiques.*
