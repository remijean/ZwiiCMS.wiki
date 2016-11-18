Pour installer ZwiiCMS chez Free.fr vous devez activer la version la plus récente de PHP.
Pour ce faire vous devez envoyer à la racine de votre serveur un fichier .htaccess contenant le code ci-dessous :

```
<ifDefine Free>
PHP56 1
</ifDefine>
```

Vous devez également créer un dossier "sessions" à la racine de votre site si le message d'erreur suivant apparaît au dessus de votre site :

```
Warning: session_start()...
```






Pour installer ZwiiCMS chez Free.fr vous devez activer la version la plus récente de PHP.
Pour ce faire vous devez ajouter les lignes suivantes au fichier .htaccess de ZwiiCMS ou dans un nouveau fichier .htaccess créé à la racine de votre serveur FTP si votre site se situe dans un dossier :

```
<ifDefine Free>
	PHP56 1
</ifDefine>
```

Dans le fichier core/core.php rechercher la méthode modRewriteCheck() et ajouter return false; en début de méthode :

```
public static function modRewriteCheck()
{
	return false;
	[...]
}
```

Vous devez également créer un dossier "sessions" à la racine de votre FTP si le message d'erreur suivant apparaît au dessus de votre site :

```
Warning: session_start()...
