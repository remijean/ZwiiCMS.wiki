Pour effectuer une mise à jour de ZwiiCMS vous devez suivre dans l’ordre les étapes suivantes :

- Renommez le dossier data en data2 sur votre serveur FTP,
- Supprimez l'ensemble des fichiers de votre serveur à l'exception du dossier data2,
- Envoyez la nouvelle version sur votre serveur,
- Supprimer le dossier data et renommez le dossier data2 en data,
- Fini, maintenant vous pouvez vous rendre sur votre site !

À noter que l'URL Rewriting est automatiquement désactivée à chaque mise à jour, vous devrez la réactiver depuis l'interface de configuration, onglet "Configuration avancée".

**Attention, certaines mises à jour peuvent engendrer des problèmes de compatibilité. Si c'est le cas, la cause et la solution sont spécifiées dans le fichier CHANGES.md.**