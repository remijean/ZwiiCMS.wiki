Pour effectuer une mise à jour de ZwiiCMS vous devez suivre dans l’ordre les étapes suivantes :

- Sauvegardez le fichier core/data.json ainsi que le dossier core/uploads/ de votre serveur FTP,
- Supprimez l'ensemble des fichiers de votre serveur ftp,
- Envoyez la nouvelle version sur votre serveur,
- Remplacez le fichier core/data.json et le dossier core/uploads/ par ceux enregistrés précédemment,
- Fini, maintenant vous pouvez vous rendre sur votre site !

À noter que l'URL Rewriting est automatiquement désactivée à chaque mise à jour, vous devrez la réactiver depuis l'interface de configuration, onglet "Configuration avancée".

**Attention, certaines mises à jour peuvent engendrer des problèmes de compatibilité. Si c'est le cas, la cause et la solution sont spécifiées dans le fichier CHANGES.md.**