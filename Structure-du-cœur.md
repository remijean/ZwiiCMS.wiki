En deux mots le cœur de ZwiiCMS permet de gérer le traitement et l'affichage des données, de l'administration, des modules et du thème.

## 1. Les méthodes importantes de la classe core

### getData($key = null)

Permet d'accéder aux données du tableau de données.

Pour plus d'informations sur la structure des données de ZwiiCMS je vous invite à lire la partie "_[Structure des données](https://github.com/remijean/ZwiiCMS/wiki/Structure-des-donn%C3%A9es)_".

**Arguments**

> $key
> Type : string pour accéder à un groupe de données ou array pour entrer plus profondément dans un groupe de donnée
> 

**Exemples**

Pour récupérer toutes les pages du site : 

`$this->getData('pages');`

Pour récupérer les données d'une page : 

`$this->getData(['pages', 'id de ma page']);`

Pour récupérer le titre d'une page :

`$this->getData(['pages', 'id de ma page', 'title']);`

_Si vous regardez bien dans le premier exemple j'utilise un string comme argument et dans les deux autres afin de naviguer dans mon tableau de données j'utilise un array (grâce à l'utilisation des [])_

En cours...