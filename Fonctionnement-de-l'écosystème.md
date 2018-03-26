## <a name="biomes"></a>Les biomes
Les biomes sont des surfaces habitables par certaines espèces. Le terrain change d'apparence en fonction de la [température](https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#température) et de [l'humidité](https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#humidité). 
[Vidéo des changements climatiques en fonction de la fermeture du dome](https://youtu.be/dDnZvc9V6fY)
#### Désert glacial
- Température minimale: Aucune
- Température maximale: **-5°C** 
- Apparence du terrain: **terre craquelée (type désert de sel)**
#### <a name="taiga"></a>Taïga
- Température minimale: **-5°C**
- Température maximale: entre **5°C** et **15°C** en fonction de [l'humidité](https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#humidité)
- Apparence du terrain: **recouvert de neige**

[Video de l'environnement glacial](https://youtu.be/Ld7ZQQhswCc)
#### <a name="tempéré"></a>Tempéré
- Température minimale: entre **5°C** et **15°C** en fonction de [l'humidité](https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#humidité)
- Température maximale: entre **25°C** et **40°C** en fonction de [l'humidité](https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#humidité)
- Apparence du terrain: **terrain vert herbeux**

[Video d'un climat tempéré](https://youtu.be/Q_ADxADVdco)
#### <a name="savane"></a>Savane
- Température minimale: entre **25°C** et **40°C** en fonction de [l'humidité](https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#humidité)
- Température maximale: entre **45°C** et **60°C** en fonction de [l'humidité](https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#humidité)
- Apparence du terrain: **terrain jaune/orangé, herbe sèche**

[Video d'un climat savane](https://youtu.be/fWCNvXFnU7w)
#### Désert chaud
- Température minimale: entre **45°C** et **60°C** en fonction de [l'humidité](https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#humidité)
- Température maximale: 100°C
- Apparence du terrain: **terrain sableux**
#### Terre brûlée
**/!\ Irréversible (radioactivité)**
- Température minimale: 100°C
- Température maximale: aucune
- Apparence du terrain: **terrain noir, mort**

## Les points d'eau
Tous les points d'eau de la carte sont déterminés à l'avance. Ils ne sont actifs que si leur niveau est assez élevé.
###  <a name="niveaueau"></a>Le niveau de l'eau
Le niveau de l'eau maximum d'un point d'eau varie en fonction du point d'eau. Son niveau d'eau actuel varie en fonction de la [température](https://github.com/MaevaL/EcoSystem/wiki/Les-variables-du-d%C3%B4me#température) locale.
- A basse température, le niveau de l'eau est moyen ==> **Priorité 2** la surface est gelée (niveau visuel plus haut que le niveau réel, le joueur peut marcher sur l’eau gelée)
- A température moyenne, le niveau de l'eau est haut (fonte des glaces)
- A haute température, le niveau de l'eau est bas (évaporation de l'eau)
### Les puits
Chaque point d'eau possède un ou plusieurs [puits](https://github.com/MaevaL/EcoSystem/wiki/Points-D'inter%C3%AAt#puits), en fonction de son niveau d'eau maximum. Des [pompes](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#les-pompes) peuvent être placées sur ces [puits](https://github.com/MaevaL/EcoSystem/wiki/Points-D'inter%C3%AAt#puits) afin de [produire de l'eau](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village#la-consommation-deau).
/!\ Chaque [pompe](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#les-pompes) fait baisser le niveau de l'eau d'une valeur fixe.
### L'irrigation 
Chaque point d'eau dispose d'une valeur d'irrigation déterminé par le [niveau de l'eau](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#le-niveau-de-leau). Chaque bosquet actif lié au point d'eau utilise un pourcentage de l'irrigation totale du point d'eau.

## La chaîne alimentaire
La chaîne alimentaire est constituée de 3 grands maillons; les végétaux, les herbivores et les carnivores. Ils interagissent entre eux en fonction de l’évolution de la surface des [biomes](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l%27%C3%A9cosyst%C3%A8me#biomes) et des actions du joueur.

### Les bosquets d'arbres
Chaque bosquet est composé d'un centre et de plusieurs points de spawn. Les [arbres](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#arbres) peuvent apparaître sur les points de sapwn en fonction de l'humidité du bosquet.
#### Humidité du bosquet
L'humidité du bosquet est calculée en fonction du taux d'humidité au centre du bosquet. Plus un bosquet est humide, plus sa concentration en [arbres](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#arbres) augmente.
#### Nature des bosquets
La nature du bosquet dépend du [biome] sur lequel est situé son centre. Elle détermine le type de [végétaux](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#végétaux) ainsi que la concentration maximale du bosquet.

Lorsqu'un bosquet change de nature, les [végétaux](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#les-v%C3%A9g%C3%A9taux) qui le constituaient meurent progressivement pendant que les [végétaux](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#les-v%C3%A9g%C3%A9taux) correspondant à sa nouvelle nature apparaissent.
#### Nourriture disponible
La nourriture disponible dans un bosquet est déterminée par son nombre d'[arbres](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#arbres). Elle se matérialise sous forme de [pousses de céréales](https://github.com/MaevaL/EcoSystem/wiki/Exploration#pousses-de-c%C3%A9r%C3%A9ales) qui tendent vers une population proportionnelle à la population d’[arbres](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#arbres)du bosquet. Lorsqu'elle est consommée par les [herbivores](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#herbivores), elle se régénère progressivement.

### Les troupeaux d'herbivores
Les points de spawn et la taille des premiers troupeaux sont  fixés à l'avance.

Chaque troupeau regroupe un certain nombre d'[herbivores](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#herbivores). Chaque troupeau évolue selon certaines règles.
#### Comportement des troupeaux
Chaque troupeau consomme la nourriture présente dans les bosquets jusqu'à ce qu'elle ne soit plus suffisante pour nourrir. Il se déplace alors juqu'au bosquet le plus intéressant (meilleur ratio nourriture/distance) dans son [biome](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l%27%C3%A9cosyst%C3%A8me#biomes).
/!\ Les [champs](https://github.com/MaevaL/EcoSystem/wiki/Les-b%C3%A2timents#les-champs) humains sont considérés comme des bosquets à très faible priorité. Ils peuvent donc être pris pour cible par un troupeau s'il ne trouve aucun bosquet plus intéressant.
#### Evolution de la taille du troupeau
- Lorsqu'il se nourrit, le troupeau produit **un nouvel individu par minute**
- Lorsqu'il se déplace, le troupeau perd **un individu par minute**
- Si le troupeau dépasse **un certain nombre d'individus**, il se divise en deux troupeaux de même taille
- Si le troupeau compte moins de **3 individus**, il ne peut plus créer de nouveaux individus. 
- **FACULTATIF** Si un troupeau ne peut plus produire d'individus, il va chercher à fusionner avec le troupeau le plus proche

### Les meutes de carnivores
Les points de spawn et la taille des premières meutes sont  fixés à l'avance.

Chaque meute regroupe un certain nombre de [carnivores](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#carnivores). Chaque meute évolue selon certaines règles.
#### Comportement des meutes
Chaque meute se fixe à une tanière et acquiert le territoire de chasse lié à celle-ci. Les tanières sont placées à l'avance sur la carte.

Lorsque la meute a faim, elle se déplace vers le troupeau le plus intéressant (ratio distance/nourriture) et tue autant d'individus que nécessaire. Une fois rassasiée, elle retourne dans sa tanière jusqu'à ce qu'elle ait à nouveau faim. La quantité de nourriture que la meute doit chasser dépend du nombre d'individus qu'elle comprend.

Si la meute n'a pas assez d'[herbivores](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#herbivores) dans son territoire de chasse, elle migre vers la tanière la plus intéressante (ratio distance/nourriture) présente dans son [biome](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l%27%C3%A9cosyst%C3%A8me#biomes).

/!\ Les humains sont considérés comme des troupeaux à faible priorité. Les meutes peuvent donc les considérer comme des sources de nourriture si elles n'ont presque rien d'autre à manger

#### Evolution de la taille de la meute
- Lorsqu'elle est rassasiée et se repose dans sa tanière, la meute produit **un nouvel individu**
- Lorsqu'elle a faim, la meute perd **un individu par minute**
- Si la meute dépasse **un certain nombre d'individus**, elle se divise en deux meutes de même taille
- Si la meute compte moins de **3 individus**, elle ne peut plus créer de nouveaux individus. 
- **FACULTATIF** Si une meute ne peut plus produire d'individus, elle va chercher à fusionner avec la meute la plus proche
- **FACULTATIF** Une meute peut chasser hors de son biome de vie si son territoire ne comprend pas assez d'[herbivores](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#herbivores) de son [biome](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l%27%C3%A9cosyst%C3%A8me#biomes) mais assez d'un autre.