_Pour plus d'informations sur la structure des données de ZwiiCMS je vous invite à lire la partie "[Structure des données](https://github.com/remijean/ZwiiCMS/wiki/Structure-des-donn%C3%A9es)"._

## Les propriétés

## Les méthodes

### getData($keys = null)

Cette méthode permet d'accéder aux données de votre site.

**Argument**

> **$keys** _[string ou array]_ : une clé ou un liste de clés afin de naviguer dans le tableau de données de votre site et d'y récupérer des données, si l'argument ne contient aucune clé, la méthode retourne l'ensemble des données du site.

**Exemples**

Récupérer toutes les pages du site : 

`$this->getData('pages');`

Récupérer les données d'une page : 

`$this->getData(['pages', 'id de la page']);`

Récupérer le titre d'une page :

`$this->getData(['pages', 'id de la page', 'title']);`

_Attention de bien utiliser un array si vous avez plusieurs clés, si vous comparez le premier et deuxième exemple vous verrez que le second utilise un array avec les "[]"._

### setData($keys)

Cette méthode permet d'enregistrer des données dans votre site.

**Argument**

> **$keys** _[array]_ : liste de clés et valeurs à ajouter aux données de votre site.

**Exemples**

Enregistrer une page : 

```
$this->setData([
    'pages',
    'id de la page',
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

Enregistrer des données dans un module (avec un module fictif) : 

```
$this->setData([
    'id de la page',
    [
        'firstData' => 'Première donnée du module',
        'secondData' => 'Seconde donnée du module'
    ]
]);
```

### removeData($keys)

Cette méthode permet de supprimer des données de votre site.

**Argument**

> **$keys** _[string ou array]_ : une clé ou un liste de clés afin de naviguer dans le tableau de données de votre site et d'y supprimer des données.

**Exemples**

Supprimer une page : 

`$this->removeData(['pages', 'id de la page']);`

Supprimer les données d'un module rattaché à une page :

`$this->removeData('id de la page');`

Supprimer la donnée firstData d'un module fictif rattaché à une page : 

`$this->removeData(['idDeLaPage', 'firstData']);`

_Attention de bien utiliser un array si vous avez plusieurs clés, si vous comparez le premier et deuxième exemple vous verrez que le premier utilise un array avec les "[]"._

En cours...