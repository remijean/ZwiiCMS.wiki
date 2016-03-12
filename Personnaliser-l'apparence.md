## Méthode simple
ZwiiCMS n'utilise pas à proprement parler des thèmes, mais l'apparence de votre site n'en reste pas moins entièrement personnalisable depuis l'interface de configuration, onglet "Personnalisation du thème". Vous pouvez entre autres modifier la couleur des différentes parties de votre site, changer la positions des éléments, ajouter une bannière, ajouter des effets, etc.

## Méthode avancée
Pour les plus expérimentés d’entre vous, il est possible de personnaliser d’avantage le thème de ZwiiCMS en modifiant le fichier core/custom.css.

Ce fichier contient l'ensemble des classes nécessaires à la personnalisation de votre site. Pour ce faire il vous suffit d'ajouter les propriétés CSS que vous désirez dans les bonnes classes.

**Attention, il est possible que certaines propriétés ne fonctionne pas, par exemple un background-color qui ne donne aucun résultat, pour palier à ce problème vous devez simple ajouter la règle !important à votre propriété. Exemple : `background-color: #000 !important;`**

Ce n'est pas recommandé pour le bon fonctionnement de ZwiiCMS mais vous pouvez également modifier le fichier core/layout.html pour ajouter vos propres balises HTML.