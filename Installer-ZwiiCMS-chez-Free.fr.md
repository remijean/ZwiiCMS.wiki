Pour installer ZwiiCMS chez Free.fr vous devez activer la version la plus récente de PHP.
Pour ce faire vous devez envoyer à la racine de votre serveur un fichier .htaccess contenant le code ci-dessous :

```
<ifDefine Free>
PHP56 1
</ifDefine>
```