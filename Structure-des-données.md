Les données de ZwiiCMS sont contenues sous forme de tableau multidimensionnel dans le fichier data/data.json.

Le tableau contient 3 clés principales "config", "theme" et "pages", de plus chaque page contenant un module génère une clé principale portant l'id de la page et contenant les données du module.

```
config
pages
[ids des pages contenants un module]
```

### Clé "config"
```
config
    analytics                           (string)    ID de suivi de votre propriété Google Analytics
    cookieConsent                       (bool)      Affiche ou non le message de consentement
    description                         (string)    Description du site
    favicon                             (string)    Chemin vers le favicon du site
    footer                              (string)    Texte du bas de page
    index                               (string)    Id de la page d'accueil du site
    language                            (string)    Langue du site
    password                            (string)    Mot de passe administrateur du site (crypté en sha1)
    social                              (array)     Ids de vos comptes sociaux
        facebook                        (string)    Id de votre compte Facebook
        googleplus                      (string)    Id de votre compte Google+
        instagram                       (string)    Id de votre compte Instagram
        pinterest                       (string)    Id de votre compte Pinterest
        twitter                         (string)    Id de votre compte Twitter
        youtube                         (string)    Id de votre compte Youtube
    theme                               (array)     Personnalisation du thème
        class                           (array)     Liste des classes à appliquer au site
            backgroundImageRepeat       (string)    Type de répétition de l'image de fond
            backgroundImagePosition     (string)    Position de l'image de fond
            backgroundImageAttachment   (string)    Type d'attachement de l'image sur le fond
            headerHeight                (string)    Hauteur de la bannière
            headerMargin                (bool)      Aligne ou non la bannière avec le contenu du site
            headerPosition              (string)    Position de la bannière
            headerTextAlign             (string)    Alignement du texte dans la bannière
            menuHeight                  (string)    Hauteur du menu
            menuMargin                  (bool)      Aligne ou non le menu avec le contenu du site
            menuPosition                (string)    Position du menu
            menuTextAlign               (string)    Alignement du texte dans le menu
            siteRadius                  (bool)      Ajoute ou non un arrondi au coins du site
            siteShadow                  (bool)      Ajoute ou non une ombre au site
            siteWidth                   (string)    Largeur du site
        color                           (array)     Liste des couleurs utilisées par le thème
            background                  (string)    Couleur du fond
            element                     (string)    Couleur des éléments
            header                      (string)    Couleur de la bannière
            menu                        (string)    Couleur du menu
        font                            (array)     Liste des polices utilisées par le thème
            text                        (string)    Police du texte
            title                       (string)    Police des titres
        image                           (array)     Liste des images appliquées au thème
            background                  (string)    Image du fond
            header                      (string)    Image de la bannière
    title                               (string)    Titre du site
    
```

### Clé "pages"
Pour les pages je vais présenter la structure d'une page fictive, cette structure se répète pour chaque page.
```
pages
    [id de la page]
        blank               (bool)      Ouvre ou non la page fictive dans un nouvel onglet
        content             (string)    Contenu de la page fictive
        description         (string)    Méta description de la page fictive
        hideTitle           (bool)      Affiche ou non le titre de la page fictive
        metaTitle           (string)    Méta description de la page fictive
        module              (string)    Id du module rattaché à la page fictive
        modulePosition      (string)    Position du module dans la page fictive
        parent              (string)    Id de la page parente de la page fictive
        position            (int)       Position de la page fictive dans le menu
        title               (string)    Titre de la page fictive



```

### Clés des pages contenants un module
Les pages rattachées à un module disposent d'une clé portant leur id et contenant les données du module. La structure des données de chaque module est indiquée dans les pages wiki desdits modules.

Exemple d'une page avec un module fictif :
```
[id de la page]
    firstData              (type)    Première donnée du module fictif
    secondData             (type)    Seconde donnée du module fictif
```