Dans ce tutoriel nous allons voir comment créer un module à travers plusieurs exemples.

## 1. Création de votre module
Dans le dossier "modules" créez un nouveau dossier avec pour nom "monmodule", à l'intérieur du dossier créez deux dossiers "lang" et "vendor" (nous y reviendrons plus tard) et un fichier "monmodule.php".

Pour terminer la création de votre module vous allez copier la structure de base d'un module dans le fichier "monmodule.php" : 

```
<?php

class monmoduleAdm extends common
{
    public static $name = 'Mon module';

    public function index() {
        self::$content = 'Partie public';
    }
}

class redirectionMod extends common
{
    public function index() {
        self::$content = 'Partie administration';
    }
}
```

Good job vous avez créé votre premier module :wink: ! Vous pouvez dès maintenant le tester, pour ce faire rendez-vous dans l'édition d'une page et sélectionnez le module "Mon module". Bon comme vous pouvez le voir pour le moment le module n'affiche qu'un simple texte dans les deux modes mais ne vous inquiétez pas nous allons y remédier dans la prochaine partie !

## 2. Enregistrer des données dans mon module

Place aux choses sérieuses :sunglasses:, votre module est très beau certes mais il manque légèrement de fonctionnalités. Nous allons donc lui ajouter un champ texte afin d'afficher du texte dynamiquement dans la partie public en l'enregistrent dans le fichier de données de ZwiiCMS.

```
<?php

class monmoduleAdm extends common
{
    public static $name = 'Mon module';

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

Je vous invite à copier/coller le code ci-dessus dans votre module puis de le tester. Comme vous pouvez le voir le code fonctionne (heureusement), pour comprendre le pourquoi du comment je vais vous expliquer étape par étape le fonctionnement de ce code.

En cours...

## 3. Créer plusieurs interfaces pour mon module

## 4. Ajouter du JavaScript dans mon module

## 5. Ajouter d'autres langues à mon module

## 6. Ajouter des librairies à mon module