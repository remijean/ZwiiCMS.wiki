## Les propriétés

### $data _[array]_

Cette propriété est un tableau multidimensionnel contenant l'ensemble des données du fichier core/data.json.

_Pour plus d'informations sur la structure des données je vous invite à lire la partie "[Structure des données](https://github.com/remijean/ZwiiCMS/wiki/Structure-des-donn%C3%A9es)"._

## Les méthodes

### getData($keys = null)

Cette méthode permet d'accéder aux données contenues dans la propriété $data.

**Argument**

* **$keys** _[string ou array]_ : une clé ou un liste de clés afin de naviguer dans la propriété $data et d'y récupérer des données, si l'argument ne contient aucune clé, la méthode retourne l'ensemble des données.

**Exemples**

* Récupérer toutes les pages du site : 

`$this->getData('pages');`

* Récupérer les données d'une page : 

`$this->getData(['pages', 'id de la page']);`

* Récupérer le titre d'une page :

`$this->getData(['pages', 'id de la page', 'title']);`

_Attention de bien utiliser un array si vous avez plusieurs clés, si vous comparez le premier et deuxième exemple vous verrez que le second utilise un array grâce aux "[]"._

### setData($keys)

Cette méthode permet d'insérer des données dans propriété $data.

**Argument**

* **$keys** _[array]_ : liste de clés et valeurs à ajouter à la propriété $data.

**Exemples**

* Insérer une nouvelle page : 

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

* Insérer des données dans un module fictif : 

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

Cette méthode permet de supprimer des données de la propriété $data.

**Argument**

* **$keys** _[string ou array]_ : une clé ou un liste de clés afin de naviguer dans la propriété $data et d'y supprimer des données.

**Exemples**

* Supprimer une page : 

`$this->removeData(['pages', 'id de la page']);`

* Supprimer les données d'un module rattaché à une page :

`$this->removeData('id de la page');`

* Supprimer la donnée firstData d'un module fictif rattaché à une page : 

`$this->removeData(['idDeLaPage', 'firstData']);`

_Attention de bien utiliser un array si vous avez plusieurs clés, si vous comparez le premier et deuxième exemple vous verrez que le premier utilise un array grâce aux "[]"._

```
$this->setData([
    'id de la page',
    [
        'firstData' => 'Première donnée du module',
        'secondData' => 'Seconde donnée du module'
    ]
]);
```

### saveData($removeAllCache = false)

Cette méthode permet d'enregistrer le contenu de la propriété $data dans le fichier core/data.json.

_Pour plus d'informations sur le fonctionnement du cache je vous invite à lire la partie "[Fonctionnement du cache](https://github.com/remijean/ZwiiCMS/wiki/Fonctionnement-du-cache)"._

**Argument**

> **$removeAllCache** _[bool]_ : Supprime l'ensemble des fichiers cache, sinon supprime juste les fichiers cache en rapport avec la page courante