En deux mots le cœur de ZwiiCMS permet de gérer le traitement et l'affichage des données, de l'administration, des modules et du thème.

## 1. Les méthodes importantes de la classe core

### getData($key = null)

Permet d'accéder aux données de votre site.

_Pour plus d'informations sur la structure des données de ZwiiCMS je vous invite à lire la partie "[Structure des données](https://github.com/remijean/ZwiiCMS/wiki/Structure-des-donn%C3%A9es)"._

**Arguments**

* $key (string ou array) : permet de naviguer dans le tableau de données de votre site

**Exemples**

Pour récupérer toutes les pages du site : 

`$this->getData('pages');`

Pour récupérer les données d'une page : 

`$this->getData(['pages', 'id de ma page']);`

Pour récupérer le titre d'une page :

`$this->getData(['pages', 'id de ma page', 'title']);`

_Si vous regardez bien dans le premier exemple j'utilise un string comme argument puis un array dans les deux autres afin de naviguer dans mon tableau de données (grâce à l'utilisation des [])_

En cours...