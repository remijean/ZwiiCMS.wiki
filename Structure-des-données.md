Les données de ZwiiCMS sont contenues sous forme de tableau multidimensionnel dans le fichier core/data.json.

Le tableau contient 3 clés principales "config", "theme" et "pages", de plus chaque page contenant un module génère une clé principale portant l'id de la page et contenant les données du module.

```
config                                
theme
pages
[ids des pages contenants un module]
```

### Clé "config"
```
config
    title                   Titre du site
    description             Description du site
    password                Mot de passe administrateur du site (crypté en sha1)
    index                   Id de la page d'accueil du site
    language                Langue du site
    analytics               Code Google Analytics
```

### Clé "theme"
```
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
```

### Clé "pages"
Pour les pages je vais présenter la structure d'une page fictive, cette structure se répète pour chaque page.
```
pages
    [id de la page]
        title               Titre de la page fictive
        description         Description de la page fictive
        Position            Position de la page fictive dans le menu
        blank               Ouvre ou non la page fictive dans un nouvel onglet
        module              Id du module rattaché à la page fictive
        content             Contenu de la page fictive
```

### Clés des pages contenants un module
Les pages rattachées à un module disposent d'une clé portant leur id et contenant les données du module. La structure des données de chaque module est indiquée dans les pages wiki desdits modules.

Exemple d'une page avec un module fictif :
```
[id de la page]
    firstData              Première donnée du module fictif
    secondData             Seconde donnée du module fictif
```