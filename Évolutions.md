## Le contenu de base 
Lors de l'élaboration du cahier des charges, de nombreuses fonctionnalités avait été discutées tel que :
* quatre modes de jeu (Entrainement, Match à mort, Grand prix, Capture de drapeaux)
* implémentation d'un harpon
* ajout de mines

Ceux-ci n'ont pas encore été réalisé.
L'implémentation d'une jauge de carburant a été effectuée dans la partie solo mais n'est pas encore présente dans le multijoueur (ainsi que son bonus associé).

## Fusion
Au niveau du code, nous avons dupliqué énormément de code entre les fonctionnalités solo et multijoueur. Une évolution serait de fusionner ces fichiers pour un projet plus propre (notamment à l'aide d'une interface Spaceship).

## Réorganisation
Une nouvelle organisation à l'aide de _Design Pattern_ serait envisageable, comme par exemple pour les bonus, les tirs, ...

## Migration de l'hôte
Pour éviter de mettre fin à une partie si l'hôte se déconnecte, une migration d'hôte est envisageable (le composant NetworkMigrationManager peut être utile).

## Le carburant
En ce qui concerne la jauge de carburant, elle est modifiée à chaque déplacement et le code viens d'un asset externe. Le code en commentaire était une tentative pour faire changer cette jauge de couleur en dépassant un certain seuil. Cette version n'a pas fonctionné mais le code peut être utile.

## Réapparition
Lors de la destruction des vaisseaux, le GameObject _Spaceship_ est littéralement détruit, ce qui entraine de nombreuses complications au moment de la réapparition, de nombreuses références doivent êtres réattribués par exemple. Pour rendre le code plus propre, on peut remplacer la destruction par une désactivation du sprite, du collider et du script de _Spaceship_.
Attention, il faudra annuler et détruire les bonus actifs au moment de la désactivation pour ne pas qu'ils agissent encore après la réapparition.
