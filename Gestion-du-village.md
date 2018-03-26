## <a name="humains"></a>Les humains
Le [but du jeu](https://github.com/MaevaL/EcoSystem/wiki/Conditions-de-victoire-et-de-d%C3%A9faite) est d'atteindre un certain nombre d'individus humains. Ce nombre évolue en fonction du contentement de la population.

### Le contentement
La jauge de contentement varie de 0 à **150**. A 0, un humain meurt toutes les **10 secondes** jusqu'à ce que la jauge remonte. A partir de 110, si la nourriture et les places disponibles sont à plus de **35 chacune**, un humain arrive toutes les **10 secondes** jusqu'à ce que la jauge baisse.

La jauge de contentement est, en réalité, la somme de trois "sous-jauges" qui varient de 0 à 50. 
#### La nourriture

Chaque humain ajoute une consommation **10** points de nourriture par seconde à la consommation de la population humaine. Si cette demande est juste satisfaite, la nourriture est à 35/50. La jauge de nourriture varie linéairement de 0 à 50. **(Nourriture reçue)/(besoin en nourriture) X 35**

Si la jauge de nourriture arrive en dessous de **20**, les humains expriment leur mécontentement en manifestant ; ils émettent alors des [gaz à effet de serre]( https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#la-pollution-de-lair). Si elle atteint **10**, un humain meurt toutes les **20** secondes.

1 [Céréales](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#c%C3%A9r%C3%A9ales) = **5** points de nourriture

1 [Viandes](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#viande) = **15** points de nourriture

#### Les places disponibles

Chaque humain ajoute une demande d'une place disponible à la demande de la population humaine. Si cette demande est satisfaite, la jauge de places disponibles est à 35/50. Si cette demande est juste satisfaite, la nourriture est à 35/50. La jauge de nourriture varie linéairement de 0 à 50. **(Places disponibles)/(besoin en place) X 35**


Si la jauge de places disponibles arrive en dessous de **20**, les humains expriment leur mécontentement en manifestant ; ils émettent alors des [gaz à effet de serre]( https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#la-pollution-de-lair). Si elle atteint **10**, un humain meurt toutes les **20** secondes.

#### L'eau

Chaque humain ajoute une consommation **10** points d'eau par seconde à la consommation de la population humaine. Si cette demande est juste satisfaite, l'eau est à 35/50. La jauge d'eau varie linéairement de 0 à 50. **(Eau reçue)/(besoin en Eau) X 35**

Si la jauge d'eau arrive en dessous de **20**, les humains expriment leur mécontentement en manifestant ; ils émettent alors des [gaz à effet de serre]( https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#la-pollution-de-lair). Si elle atteint **10**, un humain meurt toutes les **20** secondes.

## <a name="stockage"></a>L'espace de stockage

L'espace de stockage maximum de chaque ressource dépend du [niveau technologique](https://github.com/MaevaL/EcoSystem/wiki/Am%C3%A9liorations-technologiques) du [centre de contrôle](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents).

**Chaque type de ressource possède un stockage dédié séparé des autres ressources. Ainsi, remplir le stock de bois ne limite pas le stock de métal.**

Le stockage se remplit automatiquement lorsque des ressources sont produites par certains [bâtiments](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents) et lorsque le joueur collecte des ressources en [explorant](https://github.com/MaevaL/EcoSystem/wiki/Exploration).

Il se vide automatiquement lorsque certains [bâtiments](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents) consomment des ressources et lorsque le joueur lance une nouvelle [construction](https://github.com/MaevaL/EcoSystem/wiki/Modes-du-robot#construction).

## <a name="ressources"></a>Les flux de ressources
Les flux de production fonctionnent tous en suivant le même principe. La variation dans le stock est égale à la différence entre la production et la consommation. Ainsi, si la production est supérieure à la consommation, le stock se remplit. A l'inverse, si la production est inférieure à la consommation, le stock se vide. Enfin, si la production est égale à la consommation, le stock ne varie pas.

### La consommation d'énergie
Certains [bâtiments](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents) produisent de l'énergie alors que d'autres en consomment. Dans tous les cas, ils doivent être reliés au [réseau](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village/#réseau) pour fonctionner.

Si la production d'électricité est inférieure à la consommation et que l'espace de [stockage](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village/#stockage) est vide, une [habitation](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#habitations) est désactivée jusqu'à ce qu'il n'y ait plus d'[habitation](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#habitations) à désactiver ou que la production soit supérieure ou égale à la consommation. Si ce n'est pas suffisant, une [pompe]( https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#pompes) est désactivée jusqu'à ce que la production soit supérieure ou égale à la consommation.

### La consommation d'eau
Les [pompes](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#pompes) peuvent être placées sur les [puits](https://github.com/MaevaL/EcoSystem/wiki/Points-D'inter%C3%AAt#puit) afin de récolter l'eau. Ceci permet d'alimenter  les [champs](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#champs) et les [enclos d'élevage](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#enclos) et d'augmenter le [contentement des humains](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village#le-contentement). Chaque [pompes](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#pompes) fait baisser le [niveau de l'eau](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#le-niveau-de-leau) d'une valeur fixe. Si le [niveau de l'eau](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#le-niveau-de-leau) devrait être baissé en dessous de **0**, le rendement de toutes les pompes est diminué en fonction du rapport entre le [niveau de l'eau](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#le-niveau-de-leau) nécessaire aux pompes et le [niveau de l'eau](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#le-niveau-de-leau) disponible dans le point d'eau.

Si la production d'eau est inférieure à la consommation et que l'espace de [stockage](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village/#stockageeau) est vide , un [enclos d'élevage](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#enclos) est désactivé jusqu'à ce qu'il n'y ait plus de d'[enclos d'élevage](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#enclos) à désactiver ou que la production soit supérieure ou égale à la consommation. Si ce n'est pas suffisant, un [champs](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#champs) est désactivé jusqu'à ce que la production soit supérieure ou égale à la consommation.

### La consommation de nourriture
La nourriture peut se décomposer en deux ressources; les [céréales](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#céréales) et la [viande](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources). Les [céréales](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#céréales) sont produites par les [champs](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#champs) et consommées par les [enclos d'élevage](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#enclos) afin de créer de la [viande](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources).

Les [humains](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village/#humains) consomment en priorité la [viande](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources) mais si c'est insuffisant, ils consomment des [céréales](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#céréales). 

Si la production de [céréales](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#céréales) est inférieure à la consommation et que l'espace de [stockage](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village/#stockage) est vide, un [enclos d'élevage](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#enclos) est désactivé toutes les **10 secondes** jusqu'à ce qu'il n'y ait plus d'[enclos d'élevage](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#enclos) à désactiver ou que la production soit supérieure ou égale à la consommation.

## <a name="réseau"></a>Le réseau
Le réseau est une zone de **300 unités** autour du [centre de contrôle](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents). Il peut être étendu par certains [bâtiments](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents).

Tant qu'il se trouve dans le réseau, la [batterie du robot](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#batterie) se recharge au rythme de **30** unités/s.

Pour fonctionner et être alimenté en ressources, tous les [bâtiments](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents) doivent être dans le réseau. 

### Fonctionnement des générateurs hors réseau
- Les [générateurs à bois](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#les-g%C3%A9n%C3%A9rateurs-%C3%A0-bois) ne sont plus alimentés en bois. Ils ne produisent donc aucune énergie ni aucune pollution.
- Les [centrales géothermiques](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#les-centrales-g%C3%A9othermiques) ne produisent plus d'énergie mais ont toujours leur effet sur la température
- Les [centrales nucléaires](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#les-centrales-nucl%C3%A9aires) ne produisent plus d'énergie mais la zone radioactive est toujours présente
- Le [barrage](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#le-barrage) ne produit plus d'énergie mais la zone reste inondée
- Les [panneaux solaires](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#les-panneaux-solaires) ne produisent plus d'énergie


