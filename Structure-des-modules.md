Les modules dans ZwiiCMS s'appliquent aux pages pour leurs attribuer des fonctionnalités avancées.

## 1. La structure d'un module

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

Le module ci-dessus affichera un simple texte mais il est fonctionnel !

## 2. Enregistrer des données depuis mon module

Les données enregistrées depuis un module sont stockées dans la page à la quelle est rattachée le module, voici un exemple de code permettant d'enregistrer un texte depuis un champ texte pour ensuite l'afficher du côté public.

```
class monmoduleAdm extends common
{
    public static $name = 'Nom de mon module';

    public function index()
    {
        // Traitement du formulaire
        if($this->getPost('submit')) {
            // Modifie le texte du module
            $this->setData([$this->getUrl(0), 'text', $this->getPost('text', helper::STRING)]);
            // Enregistre les données
            $this->saveData();
            // Notification de succès
            $this->setNotification('Texte enregistré avec succès !');
            // Redirige vers l'URL courante
            helper::redirect($this->getUrl(null, false));
    }
    // Contenu de la page
    self::$content =
        template::openForm().
        template::openRow().
        template::text('text', [
            'label' => 'Texte de mon module',
            'value' => $this->getData([$this->getUrl(0), 'text'])
        ]).
        template::newRow().
        template::submit('submit', [
            'col' => 2
        ]).
        template::closeRow().
        template::closeForm();
    }
}

class monmoduleMod extends common
{
    /** Partie public de mon module qui s'affiche dans ma page */
    public function index()
    {
        // Contenu de la page
        self::$content = $this->getData([$this->getUrl(0), 'text']);
    }
}
```

## 3. Créer plusieurs interfaces pour mon module