Pour installer Zwii chez Free.fr vous devez activer la version la plus récente de PHP.
Pour ce faire vous devez ajouter les lignes suivantes au fichier .htaccess de Zwii ou dans un nouveau fichier .htaccess créé à la racine de votre serveur FTP si votre site se situe dans un dossier :

```
<ifDefine Free>
	PHP56 1
</ifDefine>
```

Dans le fichier core/core.php vous devez rechercher la méthode checkRewrite() et replacer son contenu par return false; :

```
public static function checkRewrite() {
	return false;
}
```

Vous devez également créer un dossier "sessions" à la racine de votre FTP si le message d'erreur suivant apparaît au dessus de votre site :

```
Warning: session_start()...
