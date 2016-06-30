Un module est un ensemble de deux classes monmoduleAdm et monmoduleMod. La première classe correspond à la partie administration du module quand à la seconde elle correspond à la partie public.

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