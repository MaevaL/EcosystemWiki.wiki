Le joueur contrôle un robot à la fois mais peut réactiver d'autres robots au cours de la partie.
## Description
Chaque robot a les mêmes caractéristiques (à l'exception du [robot final](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#robot-final)). 

Taille: **1,2** unités

Vitesse de marche: **7** unité/s

**Distance de pas???**

Hauteur de saut: **10** unités

Longueur de saut: **A calculer**


## Se déplacer
Lorsque le joueur contrôle un robot, il peut se déplacer avec les touches Z,Q,S et D et sauter avec espace.
- Le robot a deux jambes et marche.

## Activer un autre robot
Lorsqu'un robot est désactivé, il faut le déplacer jusqu'au [réseau](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village/#réseau) pour qu'il puisse recharger sa [batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#la-batterie) et ainsi devenir utilisable.

## Changer de robot
Le joueur peut passer d'un robot à l'autre en maintenant la touche **E** pendant **2 secondes**. Si l'[accumulateur](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#laccumulateur) est utilisé pendant ce laps de temps (attaque de prédateur ou utilisation par le joueur), le changement de robot est interrompu et doit être relancé en appuyant à nouveau sur la touche **E**. S'il a plus de deux robots disponibles, le changement boucle toujours dans le même ordre (Robot 1, puis robot 2, puis robot 3...). 
- La [batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#la-batterie) et l'[accumulateur] d'un robot laissé hors du réseau ne bougent pas (ni chargement, ni déchargement) 
- Un robot laissé sur le réseau continue à se recharger même s'il n'est plus contrôlé par le joueur
- Les robots désactivés (qui n'ont plus de [batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#la-batterie)) ne figurent plus dans la boucle de changement de robot. ==> si le robot 2 est désactivé, l'ordre sera 1 - 3 - 1 - 3...

[Vidéo du changement de robot](https://youtu.be/0uIbptNbS58)

## Changer de mode
Le joueur peut appuyer sur la touche **A** pour passer du [mode exploration](https://github.com/MaevaL/EcoSystem/wiki/Modes-du-robot#exploration) au [mode construction](https://github.com/MaevaL/EcoSystem/wiki/Modes-du-robot#construction) et inversement.

## <a name="accumulateur"></a>L'accumulateur
Le robot dispose d'un accumulateur qui se vide lorsqu'il effectue certaines [actions](https://github.com/MaevaL/EcoSystem/wiki/Modes-du-robot). Il se recharge naturellement de **3 points par secondes** lorsqu'il n'a pas été utilisé depuis plus de **0.75** secondes.

Si l'énergie disponible dans l'accumulateur est insuffisante, l'énergie restante est puisée dans la [batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#la-batterie) du robot. 

Lorsque le joueur [améliore](https://github.com/MaevaL/EcoSystem/wiki/Am%C3%A9liorations-technologiques#arobot) son niveau technologique, la capacité maximale de l'accumulateur augmente.

Capacité maximale au départ: **30 points**

## <a name="batterie"></a>La batterie
Lorsque le robot n'est plus dans la zone d'influence du [réseau](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village/#réseau), il consomme **1 point de batterie par seconde**. Retourner dans la zone d'influence du [réseau](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village/#réseau) recharge la batterie au rythme de **30 points par seconde**.

La batterie maximale augmente grâce aux [améliorations technologiques](https://github.com/MaevaL/EcoSystem/wiki/Am%C3%A9liorations-technologiques).

Capacité maximale au départ: **60 points**

## Désactivation du robot
### Manque de batterie
Si la batterie atteint 0, le robot est désactivé. Le joueur perd alors le contrôle et voit une petite animation qui brouillon son écran afin de le prévenir qu'il n'a plus de batterie et que son robot se désactive.
Il prend ensuite le contrôle d'un autre robot au hasard (priorité aux robots qui sont sur le réseau). 
- Si plus aucun robot n'est activé, le dernier robot contrôlé par le joueur est ramené au centre de contrôle après un fondu au noir. On lui explique alors que son robot a été réparé et qu'il a bien merdé.

**Idée à creuser:** Certaines parties du HUD se désactivent lorsque la batterie est basse? Activer des parties du HUD augmente la conso de batterie? Vision se trouble lorsque batterie basse?
### Noyade
L'[eau](https://github.com/MaevaL/EcoSystem/wiki/Exploration#leau) constitue un obstacle pour le joueur. Si la camera passe sous l'eau, le [robot](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot) perd **immédiatement** l'intégralité de sa [batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#la-batterie). Une animation indique alors au joueur qu'[il n'a plus de batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#manque-de-batterie). De plus, le robot désactivé est téléporté sur le rivage en un point fixé au préalable pour chaque point d'eau (peut-être en rapport avec le puits). Le joueur peut ainsi le récupérer et le ramener sur le [réseau](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village#le-r%C3%A9seau) pour le réactiver.

# <a name="Robot final"></a>Robot final
Ce robot est donné au joueur lorsqu'il atteint une population de **50**.

Il fonctionne comme les autres robot mais il possède une [batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#la-batterie) qui ne s'use pas avec le temps passé hors du réseau. Ceci permet au joueur une très grande liberté d'exploration.

**A tester: La batterie du robot final est complément illimitée**