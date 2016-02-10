Le cache de ZwiiCMS permet d'enregistrer au format HTML les pages publiques du site afin d'éviter de réexécuter le traitement des pages à chaque nouvelle visite. Le cache se génère seulement si le visiteur n'est pas connecté au site afin d'éviter d'enregistrer l'interface d'administration dans le cache.

### Quand les pages sont enregistrées ?

L'enregistrement a lieu lors le premier visiteur arrive sur une page

### Faut-il supprimer le cache lors je modifie une page ?

Non au moment d'enregistrer une page le ZwiiCMS détecte les changements dans la page et supprime le fichier cache de la page modifiée, il sera alors régénéré lors de la prochaine visite.

### Faut-il supprimer le cache si je change le thème ou une autre configuration de mon site ?

Non ZwiiCMS détecte également les modifications globales (avec des répercutions sur l'ensemble des pages) et supprime la totalité du cache.

### Comment fonctionne le cache avec une page reliée à un module ?

Les pages reliées avec des modules disposent également d'un cache, lorsqu'un information est ajoutée au module le cache est alors supprimé, ex. : le cache d'une page avec un module news sera supprimé à chaque nouvelle news pour ne pas bloquer la pagination.