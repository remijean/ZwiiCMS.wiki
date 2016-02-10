Pour installer ZwiiCMS chez Free.fr vous devez activer la version la plus récente de PHP.
Pour ce faire vous devez envoyer à la racine de votre serveur un fichier .htaccess contenant le code ci-dessous :

```
<ifDefine Free>
PHP56 1
</ifDefine>
```

Vous devez également créer un dossier "sessions" à la racine de votre site si un message le message d'erreur suivant apparaît au dessus de votre site :

```
Warning: session_start()...
```
