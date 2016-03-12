ZwiiCMS est minimaliste dans sa structure, il contient donc peu de fichiers... Voici la liste complète des fichiers et dossiers du CMS :

```
core/             Dossier contenant le cœur de ZwiiCMS
    cache/        Dossier contenant les fichiers de cache
    langs/        Dossier contenant les fichiers de langue du cœur seulement et non des modules
    rewrite/      Dossier permettant de vérifier si le module d'URL Rewriting est activé
    uploads/      Dossier contenant les fichiers uploadés depuis le gestionnaire de fichiers et l'éditeur de texte
    vendor/       Dossier contenant les librairies externes
    core.js       Fichier contenant le JavaScript du cœur
    core.php      Fichier contenant le PHP du cœur
    custom.css    Fichier contenant des classes CSS vierges (à éditer pour une personnalisation avancée du thème)
    data.json     Fichier contenant les données de votre site au format JSON
    layout.html   Fichier contenant la structure HTML
    theme.css     Fichier contenant le CSS du cœur
modules/          Dossier contenant les modules (vous pouvez supprimer librement un module que vous n'utilisez pas)
.gitignore        Fichier contenant la liste des éléments à ignorer lors de l'utilisation de GitHub (vous pouvez le supprimer)
.htaccess         Fichier contenant les règles Apache (renommé .simple si vous activez l'URL Rewriting)
.rewriting        Fichier contenant les règles Apache pour l'URL Rewriting (renommé .htaccess si vous activez l'URL Rewriting)
CHANGES.md        Fichier contenant les changements effectués lors des mise à jours
index.php         Fichier d'initialisation de ZwiiCMS
LICENSE           Fichier contenant la licence
README.md         Fichier lisez-moi
```