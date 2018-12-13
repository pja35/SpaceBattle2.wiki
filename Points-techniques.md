Ici vous trouverez des explications afin de clarifier les éléments les plus difficiles à appréhender dans le projet.

## Réseaux & MatchMaking
Pour permettre l'utilisation du matchmaking Unity, nous avons dû activer une option via l'interface web lié à notre projet posté sur le collab Unity. Pour y accéder via un projet collab :
* Onglet _Services_ (à côté de l'inspecteur)
* _Multiplayers_ (dans la liste des services)
* _Go to Dashboard_

## Spaceship
Ce script regroupe les fonctions liées au vaisseau comme le déplacement et les tirs. Le mouvement est décrit dans la fonction move(), elle-même appelé dans _Update()_ qui est une fonction appelée à chaque nouvelle frame, et se base entièrement sur le _Joystick Virtuel_.

En ce qui concerne les tirs, la fonction est précédé de _[Command]_ qui indique que la fonction est appelée par le client mais exécutée par le serveur.

## Caméra et contrôles
La caméra possède différents objets car elle est unique pour chaque joueur et plusieurs caméras ne doivent pas se surposer, il en va de même pour les canvas qui contiennent les contrôles. Dans le cas contraire, on peut voir apparaitre des problèmes comme une caméra centrée sur le mauvais vaisseau ou des commandes qui ne sont pas accessibles (car en dessous des contrôles d'un autre joueurs).

## Player Start
Cette classe permet de faire descendre l'identité d'un joueur dans la hiérarchie des objets. En effet, en ligne, chaque objet doit avoir une identité (qui indique ainsi l'autorité) mais les enfants ne peuvent pas en avoir et ne connaissent pas l'identité de leur père, pour savoir s'ils ont le droit d'effectuer certaines actions, ils ont donc une variable booléenne qui le leur indique et qui est initialisée à la création du joueur. 

## GUI
Chaque panneau qui doit rester accessible lors des changements de scène possède deux classes liées :
*	une classe de définition et d'instanciation
* une classe qui rend une interface persistante (qui commence par DontDestroy)

Les panneaux _CreateMatch_ et _Join_Match_ possède en plus le moyen de crée un match (avec la fonction _CreateMatch()_ dans _CreateMatch.cs_) ou d'en rejoindre (avec la fonction _JoinMatch()_ dans _Join_Match.cs_)

## Bonus
Quand un bonus est ramassé par un vaisseau, il peut soit être utilisé direct (carburant), soit durer un certain temps (bonus de tirs et de vitesse). Dans ce cas, il désactive son sprite et son collider pour ne pas être ramassé une deuxième fois, applique les modifications au vaisseau qui l'a ramassé, attends un certain temps _duration_, puis remet les paramètres du vaisseau par défaut et se détruit.

## Coroutine
Dans certains scripts (RespawnController, BonusManager, les bonus qui ont une durée), des fonctions renvoient un _IEnumerator_ et sont lancées avec _StartCoroutine(maFonction())_ : Ce sont simplement des fonctions normales qui peuvent être suspendues pendant un certain temps par _WaitForSeconds(time)_.

## Position aléatoire libre
Dans les scripts _RespawnController_ et _BonusManager_, pour faire apparaitre un bonus ou réapparaitre un vaisseau, on utilise la fonction _OverlapCircle()_ pour déterminer si il y a déjà un bonus, un vaisseau ou une planète sur la position aléatoire. Si c'est le cas on calcule une nouvelle position et on test à nouveau.

La fonction _OverlapCircle()_ fonctionne en détectant si il y a un collider dans le cercle donné, cependant l'objet _Boundary_ recouvre tout l'espace de jeu. On utilise donc le paramètre _minZ_ (réglé ici sur -100) pour ne détecter les colliders qu'au-dessus d'une certaine position sur l'axe z, et on règle la position z de _Boundary_ sur -101 (plus bas).
Tout autre objet dont le collider ne doit pas être pris en compte par cette détection devra donc être positionné en dessous de z = -100
