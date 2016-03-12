En deux mots le cœur de ZwiiCMS permet de gérer le traitement et l'affichage des données, de l'administration, des modules et du thème.

## 1. Les méthodes importantes de la classe core

### getData($keys = null)

Permet d'accéder aux données de votre site.

_Pour plus d'informations sur la structure des données de ZwiiCMS je vous invite à lire la partie "[Structure des données](https://github.com/remijean/ZwiiCMS/wiki/Structure-des-donn%C3%A9es)"._

**Arguments**

* **$keys** (string ou array) : permet de naviguer dans le tableau de données de votre site afin d'accéder à des données, si l'argument ne contient aucune valeur, la méthode retourne l'ensemble des données du site.

**Exemples**

Pour récupérer toutes les pages du site : 

`$this->getData('pages');`

Pour récupérer les données d'une page : 

`$this->getData(['pages', 'id de la page']);`

Pour récupérer le titre d'une page :

`$this->getData(['pages', 'id de la page', 'title']);`

_Si vous regardez bien dans le premier exemple j'utilise un string comme argument puis un array dans les deux autres afin de naviguer dans mon tableau de données (grâce à l'utilisation des [])_

### setData($keys)

Permet d'enregistrer des données dans votre site.

_Pour plus d'informations sur la structure des données de ZwiiCMS je vous invite à lire la partie "[Structure des données](https://github.com/remijean/ZwiiCMS/wiki/Structure-des-donn%C3%A9es)"._

**Arguments**

* **$keys** (array) : permet de naviguer dans le tableau de données de votre site afin d'ajouter des données

**Exemples**

Pour enregistrer une page : 

```
$this->setData([
    'pages',
    [id de la page],
    [
        'title' => 'Titre de la page',
        'description' => 'Description de la page',
        'position' => 10,
        'blank' => false,
        'module' => false,
        'content' => '<p>Contenu de la page</p>'
    ]
]);
```

Pour enregistrer des données dans un module (avec un module fictif) : 

```
$this->setData([
    [id de la page],
    [
        'firstData' => 'Première donnée du module',
        'secondData' => 'Seconde donnée du module'
    ]
]);
```

En cours...