## <a name="exploration"></a>Mode Exploration
Lorsque le [robot](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot) est en mode [exploration](https://github.com/MaevaL/EcoSystem/wiki/Exploration), il a accès à des actions spécifiques: 

### Sprint
En maintenant la touche **Lshift** enfoncée, le joueur **double** la vitesse du robot. Ceci vide [l'accumulateur](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#laccumulateur) à raison de **1 point par seconde**. 

### Rayon Destructeur
En utilisant le **clic gauche**, le joueur lie son rayon destructeur à la cible la plus proche (si elle est à moins de X unités du réticule de visée). Tant qu'il maintient le **clic gauche** enfoncé,  que sa cible est visible (sur l'écran du joueur) et qu'elle est dans la portée du rayon, le rayon destructeur reste actif. Si une cible est touchée par le rayon pendant au moins **0.3** secondes d'affilée, 10 points d'énergie de [l'accumulateur](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#laccumulateur) sont consommés et la cible est détruite et drop des ressources.
 
TO DO : clarifier feedback

==> Le rayon est courbe (cf Symetra ou Moira dans Overwatch)

Portée du rayon destructeur: **10 mètres**

#### Objets destructibles
- [Arbres](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#arbres)==>[Épicéas](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#%C3%89pic%C3%A9a), [Chênes](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#ch%C3%AAne), [Acacias](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#acacia)
- [Buissons](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#buissons)
- [Herbivores](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#les-herbivores)==>[Élans](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#%C3%89lan), [Cerfs](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#cerf), [Antilopes](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#antilope)
- [Carnivores](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#les-carnivores)==>[Loups blancs](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#loup-blanc), [Loups](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#loup), [Coyotes](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#coyote)
- [Débris métalliques](https://github.com/MaevaL/EcoSystem/wiki/Exploration#d%C3%A9bris-m%C3%A9talliques)
- [Matériel électronique](https://github.com/MaevaL/EcoSystem/wiki/Exploration#mat%C3%A9riel-%C3%A9lectronique)

#### Système de drops
Lorsqu'un objet est détruit par le rayon destructeur, son modèle disparaît avec une animation (à définir) puis un modèle apparaît pour représenter la ressource dropée. Ce dernier flotte à **0.5 unités** du sol et tourne sur lui-même.
- Si le joueur peut stocker les ressources, il les ajoute à son stock s'il se trouve à moins de **1 unité** du modèle. Le modèle disparaît alors.
- Si le joueur ne peut stocker qu'une partie des ressources, le modèle ne disparaît pas et le stock ne bouge pas
- Si le stock du joueur est déjà au maximum, le modèle ne disparaît pas et le stock ne bouge pas.

Les [végétaux](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#les-v%C3%A9g%C3%A9taux) et les [animaux](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#les-herbivores) donnent toujours la même quantité de drop qu'ils soient morts ou vivants. Cependant, ils ne drop rien tant qu'il n'ont pas atteint **75%** de leur croissance.

### Rayon Tracteur
#### Sur une cible mouvante (animaux)
En utilisant le **clic droit**, le joueur lie son **rayon tracteur** à la cible la plus proche du réticule de visée (dans un rayon de X unités sur son écran). Tant qu'il maintient le **clic droit** enfoncé,  que sa cible est visible et qu'elle est dans la portée du rayon, le rayon tracteur reste actif. Si une cible est touchée par le rayon pendant au moins **0.3** secondes d'affilée, 10 points d'énergie de [l'accumulateur](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#laccumulateur) sont consommés et la cible est paralysée tant que le rayon tracteur est maintenu. Une fois qu'il est relâché, la cible reste paralysée pendant **3 secondes**.
#### Sur une cible inerte ou paralysée
En maintenant le **clic droit** enfoncé, le joueur repositionne la cible la plus proche du réticule de visée (dans un rayon de X unités sur son écran) afin qu'elle soit placée en face de du réticule visée. Il peut ensuite la déplacer à sa guise pendant une durée illimitée. La **molette** permet d'éloigner ou de rapprocher la cible pendant qu'elle est tractée. Le joueur ne peut pas déplacé les entités mouvantes directement, il doit d'abord les paralyser.

**==> Passage fluide de la paralysie au déplacement sur une cible mouvante si le joueur maintient son clic**



Portée du rayon tracteur: **10 mètres**


## <a name="construction"></a>Mode construction
Lorsque le [robot](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot) est en mode construction, il a accès à des actions spécifiques:

### Lancer une construction
Grâce au **[menu de sélection de bâtiment]**, le joueur a accès aux bâtiments qu'il peut construire.
En utilisant le **clic droit**, il peut sélectionner le [bâtiment](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents) s'il possède les [ressources](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources) nécessaires.

/!\ Une construction ne peut être lancée que si le [robot](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot) et la zone de construction sont sur le [réseau](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village#le-r%C3%A9seau).

### Rayon constructeur
Une fois le [bâtiment](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents) sélectionné, le joueur peut utiliser le rayon constructeur en maintenant le **clic droit**. Il doit rester appuyé pendant un certain temps (en fonction du [bâtiment](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents)) pour le construire. 

Pendant la construction, le MESH du [bâtiment](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents) se matérialise progressivement avec un effet de balayage. Lorsque l'effet de balayage est terminé, les [ressources](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources)nécessaires à la construction sont consommées. Une fois construit, le [bâtiment](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents) est fonctionnel.

### Rayon recycleur
Le joueur peut recycler les [bâtiments](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents) qu'il a construit en utilisant le rayon recycleur grâce au **clic gauche**. Il doit rester pendant un certain temps (en fonction du [bâtiment](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents)) pour le recycler.

Recycler un bâtiment permet de récupérer tout le [métal](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#m%C3%A9tal) et les [circuits imprimés](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#circuits-imprim%C3%A9s) qu'il a coûté lors de sa construction. 

