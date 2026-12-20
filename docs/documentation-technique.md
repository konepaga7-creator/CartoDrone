# CartoDrone — documentation technique



## Description

CartoDrone est un site web pédagogique créé pour un cours de pédologie. Il montre comment cartographier une parcelle avec un drone et un GPS, comment réaliser et lire une fosse pédologique, et comment comprendre les analyses du sol. Il s'adresse aux futurs élèves du cours de pédologie et aux agriculteurs. Un outil de recommandation indique si une culture peut réussir sur la parcelle et quels apports prévoir.

## Liens

- Site en ligne (GitHub Pages) :https://konepaga7-creator.github.io/CartoDrone/
- Dépôt GitHub :https://github.com/konepaga7-creator/CartoDrone.git
- Maquette (Figma) :https://www.figma.com/proto/aoZSU3HvGtIKF0queAHApw/CartoDrone?page-id=0%3A1&node-id=1-2&p=f&viewport=109%2C-3409%2C0.51&t=al8Z9pymfMCWU9gS-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=1%3A2&show-proto-sidebar=1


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



