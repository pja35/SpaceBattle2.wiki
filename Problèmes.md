Voici les problèmes que nous avons pu identifié.

## Synchronisation

Dans le mode multijoueurs, même si les joueurs se retrouvent sur une même carte il reste un problème de synchronisation des tirs et des bonus.
En effet, en jeu, lorsque l'hôte tir tous les clients peuvent voir les tirs. Cependant, dans le cas où un client tir, seul celui-ci voit ses tirs (comme si les informations des clients n'étaient pas connues par le serveur malgré l'utilisation du _[Command]_ avec la fonction _shoot_). Ce problème implique que lorsqu'un joueur est "tué" par un autre, il n'est pas au courant et continue de jouer. Ainsi, le joueur qui l'a tué ne voit plus le vaisseau mais il peut toutefois voir les tirs venant de nulle part.

## Réapparition

Un autre problème est la réapparition en multi-joueurs. Si l'on meurt il est impossible de réapparaitre. En tant que clients il faut forcément se déconnecter puis se reconnecter à la partie.

## Bonus

Du côté des bonus, leur apparition est propre aux joueurs. C'est à dire que chaque joueur à des bonus différents qui apparaissent à différents endroits de la carte. 

## Connectivité

Il arrive parfois qu'en lançant une partie multijoueur le client ne voit pas le jeu se lancer. La raison vient du fait que son entité joueur n'est pas instanciée (de même pour sa caméra vaisseau...). Malheureusement, nous n'avons pas pu déterminer la cause exacte du problèmes mais nous supposons que celui-ci est dû à un problème de connexion.
