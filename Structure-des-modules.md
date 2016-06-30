Un module est un ensemble de deux classes monmoduleAdm et monmoduleMod. La première classe correspond à la partie administration du module quand à la seconde elle correspond à la partie public.
## 1. Les fichiers

## 2. Structure basique d'un module
Voici la structure de base d'une module : 

```
class monmoduleAdm extends common
{
    public static $name = 'Nom de mon module';

    public function index() {
        self::$content = 'Administration de mon module';
    }
}

class redirectionMod extends common
{
    public function index() {
        self::$content = 'Partie public de mon module';
    }
}
```

Le module ci-dessus affichera un simple texte mais il est fonctionnel !

## 3. Les données des modules

Les données enregistrées depuis un module sont stockées dans la page à la quelle est rattachée le module ! Par conséquence si vous supprimez une page ou changez de module les données seront supprimées.

## 4. Aller plus loin

Pour aller plus loin je vous propose de lire le tutoriel [Créer mon module](https://github.com/remijean/ZwiiCMS/wiki/Cr%C3%A9er-mon-module).