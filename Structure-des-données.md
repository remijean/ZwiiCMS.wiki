Les données de ZwiiCMS sont contenues sous forme de tableau multidimensionnel dans le fichier core/data.json. Voici la structure de base du fichier de données :

```
config
    title                   Titre du site
    description             Description du site
    password                Mot de passe administrateur du site (crypté en sha1)
    index                   Id de la page d'accueil du site
    language                Langue du site
    analytics               Code Google Analytics

theme
    backgroundCOlor         Couleur de fond du site
    elementColor            Couleur des éléments du site (titres, boutons, etc.)
    headerColor             Couleur de la bannière
    headerHeight            Hauteur de la bannière
    headerImage             URL de l'image de la bannière
    headerPosition          Position de la bannière
    headerTextAlign         Alignement du texte dans la bannière
    menuColor               Couleur du menu
    menuHeight              Hauteur du menu
    menuPosition            Position du menu
    menuTextAlign           Alignement du texte dans le menu
    siteMargin              Ajoute ou non une marge à la bannière et au menu lorsqu'il sont positionnés dans le site
    siteRadius              Ajoute un arrondi aux bords du site
    siteShadow              Ajoute une ombre autour du site
    siteWidth               Largeur du site

Pour les pages je vais présenter la structure d'une page, elle est répétée pour chaque page
pages
    [id de la page]
        title               Titre de la page
        description         Description de la page
        Position            Position de la page dans le menu
        blank               Ouvre ou non la page dans un nouvel onglet
        module              Id du module rattaché à la page
        content             Contenu de la page

Les pages rattachées à un module disposent d'une clé portant leur id et contenant les données du module
La structure des données de chaque module est indiquée dans la page du wiki desdits modules.

Exemple d'une page avec un module fictif :

[id de la page]
    firstData              Première donnée du module fictif
    secondData             Seconde donnée du module fictif
```