Le projet est composé de plusieurs fichiers triés mêlant des scripts, des _prefabs_, des images et des _GameObjects_. Le dossier _Scenes_ contient les cartes, et leur contenu, ainsi que les interfaces des menus. _Assets_Extern_ contient des projets récupérer sur le _Unity Store_ qui nous ont été utiles mais qui sont encore entier (peut être utile lors d'évolution possible, cependant certains _assets_ ont été récupérés partiellement et sont intégrés directement au projet.

## Interface Homme Machine
Tous les éléments des menus sont dans le dossier _GUI_.

## Solo & multijoueur
Pour plus de facilité lors de l'implémentation, nous avons dû dupliquer les éléments pour le solo, ceux-ci se trouvent dans _Elements_Solo_, tous les autres éléments sont utilisés pour le multi.

## Le joueur
Le _prefab_ _Player 2_ est le joueur dans les modes multijoueur, il est composé d'un vaisseau mais aussi de la caméra et des contrôles.

## Les tirs
_Shot_ contient les _prefabs_ des quatre types de tirs implémentés.
