Dans ce tutoriel nous allons voir comment créer un module à travers plusieurs exemples de modules.

## 1. Création de votre module
Dans le dossier "modules" créez un nouveau dossier avec pour nom "monmodule", à l'intérieur du dossier créez un dossier "lang" (nous y reviendrons plus tard) et un fichier "monmodule.php".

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

Good job vous avez créé votre premier module :wink: ! Vous pouvez dès maintenant le tester, rendez-vous dans l'édition d'une page et sélectionnez le module "Mon module". Bon comme vous pouvez le voir pour le moment il n'affiche qu'un simple texte dans les deux modes mais ne vous inquiétez pas nous allons y remédier dans la prochaine partie !

## 2. Enregistrer des données dans mon module

Place au chose sérieuse :sunglasses:, votre module est très beau certes mais il manque légèrement de fonctionnalités. Nous allons donc lui ajouter un champ texte afin d'afficher du texte dynamiquement dans la partie public.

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

Je vous invite à copier/coller le code ci-dessus dans votre module et de le tester. Comme vous pouvez le voir le code fonctionne (heureusement), pour comprendre le pourquoi du comment je vais vous expliquer étape par étape le fonctionnement de ce code.

```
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
```

La partie ci-dessus permet l'enregistrement des données après la validation du formulaire. `if($this->getPost('submit'))` vérifie la présence du formulaire dans la méthode POST, si il est bien là alors le code traite les données soumises.
Si vous voulez plus d'informations à propos des données soumises en méthode POST rendez-vous sur la page Les données en POST (bientôt).

Le reste du code est plutôt parlant, si vous ne le comprenez pas je vous invite à lire les pages [Gestion des données](https://github.com/remijean/ZwiiCMS/wiki/Gestion-des-donn%C3%A9es), Gestion des notifications (bientôt) et Les redirections (bientôt).

## 3. Créer plusieurs interfaces pour mon module