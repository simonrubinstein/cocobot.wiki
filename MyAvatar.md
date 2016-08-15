# Les avatars #

Un utilisateur sur [Coco.fr](http://www.coco.fr/) est authentifié par les valeurs « myavatar » et « mypass ». La valeur de « myavatar » est une valeur de neuf chiffres entre 100 000 000 et 990 000 000. La valeur de « mypass » est une chaîne de lettres majuscules de « A » à « Z » de vingt caractères.

Exemple :
* myavatar : 100634212
* mypass : WKBYEDPEQDFGSVRBTRXK

À la première connexion, une valeur de « myavatar » est choisie aléatoirement entre 100 000 000 et 990 000 000. Le serveur retourne la valeur « mypass » au bout d'une vingtaine de secondes. Les valeurs « myavatar » et « mypass » sont concaténées et stockées dans un cookie « samedi » du navigateur de l'utilisateur et réutilisés à la prochaine connexion, à moins que l'utilisateur utilise la navigation privée. Pour l'exemple donné, la valeur du cookie « samedi » sera « 100634212WKBYEDPEQDFGSVRBTRXK ».

À noter qu'à une valeur « myavatar » ne peut correspondre qu'une valeur « mypass ». Si à la première connexion la valeur « myavatar » choisie aléatoirement est déjà utilisée cela provoquera un bug.

Trois scripts sont disponbiles pour générer des couples « myavatar » et « mypass » :
* scripts/create-myavatars.pl
* scripts/validate-myavatars.pl
* tools/create-myavatars-list.pl

## create-myavatars.pl ##

Le script « create-myavatars.pl » crée des couples « myavatar » et « mypass » stockés dans le répertoire « var/myavatar/new ».


 

