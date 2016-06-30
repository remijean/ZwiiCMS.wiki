Dans ce tutoriel nous allons voir comment créer un module à travers plusieurs exemples de modules.

## 1. Création de votre module
Dans le dossier "modules" créez un nouveau dossier avec pour nom "monmodule", à l'intérieur du dossier créez un dossier "lang" (nous y reviendrons plus tard) et un fichier "monmodule.php".

Good job :wink:, pour terminer la création de votre module vous allez copier la structure de base d'un module dans le fichier "monmodule.php" : 

```
```

## 1. Module d'enregistrement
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
    public function index()
    {
        // Contenu de la page
        self::$content = $this->getData([$this->getUrl(0), 'text']);
    }
}
```

## 3. Créer plusieurs interfaces pour mon module