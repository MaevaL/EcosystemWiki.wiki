## <a name="végétaux"></a>Les végétaux

### Arbres

#### Épicéa
- Biome: [Taïga](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#taiga)
- Durée de croissance: **2 minutes**
- Drop: **2 [bois](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#bois)**
#### Chêne
- Biome: [Tempéré](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#tempéré)
- Durée de croissance: **1 minute 30**
- Drop: **3 [bois](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#bois)**
#### Acacia
- Biome: [Savane](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#savane)
- Durée de croissance: **2 minutes**
- Drop: **2 [bois](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#bois)**

### Buissons
#### Buisson de la taïga
- Biome: [Taïga](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#taiga)
- Durée de croissance: **2 minutes**
- Drop: **3 [céréales](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#c%C3%A9r%C3%A9ales)**
#### Buisson tempéré
- Biome: [Tempéré](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#tempéré)
- Durée de croissance: **1 minute 30**
- Drop: **3 [céréales](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#c%C3%A9r%C3%A9ales)**
#### Buisson de la savane
- Biome: [Savane](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#savane)
- Durée de croissance: **2 minutes**
- Drop: **3 [céréales](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#c%C3%A9r%C3%A9ales)**

## <a name="herbivores"></a>Les herbivores

### Élan
- Biome: [Taïga](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#taiga)
- Durée de croissance: **2 minutes**
- Drop: **4 [viandes](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#viande)**
### Cerf
- Biome: [Tempéré](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#tempéré)
- Durée de croissance: **1 minute 30**
- Drop: **3 [viandes](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#viande)**
### Antilope
- Biome: [Savane](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#savane)
- Durée de croissance: **2 minutes**
- Drop: **2 [viandes](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#viande)**

## <a name="carnivores"></a>Les carnivores

### Loup blanc
- Biome: [Taïga](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#taiga)
- Durée de croissance: **2 minutes**
- Drop: **2 [viandes](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#viande)**
### Loup
- Biome: [Tempéré](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#tempéré)
- Durée de croissance: **1 minute 30**
- Drop: **1 [viandes](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#viande)**
### Coyote
- Biome: [Savane](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'écosystème#savane)
- Durée de croissance: **2 minutes**
- Drop: **1 [viandes](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#viande)**
### Comportement des carnivores
Les carnivores ne sont présents dans le jeu que si le joueur est à moins de **50 unités** de leur [meute]( https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#les-meutes-de-carnivores). Ils ont alors un comportement qui suit certaines règles.
#### Meute au repos
-	Les carnivores se déplacent à proximité de la tanière
-	Lorsque l’un d’eux détecte un herbivore, il prévient le reste des carnivores de sa [meute]( https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#les-meutes-de-carnivores) et attaque (lentement) si la [meute]( https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#les-meutes-de-carnivores) a faim
-	Lorsque l’un d’entre eux détecte le joueur, il prévient le reste des carnivores de sa [meute]( https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#les-meutes-de-carnivores) et commence à lui tourner autour en attendant ses camarades
-	Une fois qu’un certain nombre de carnivores tournent autour du joueur, ils attaquent
-	Si les carnivores s’éloignent à plus de **30 unités** de leur point de [meute]( https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#les-meutes-de-carnivores), ils laissent partir leur proie et retourne près de leur meute
#### Meute en chasse
-	Les carnivores se déplacent autour du point de [meute]( https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#les-meutes-de-carnivores) qui se dirige vers le troupeau le plus intéressant
-	Lorsque l’un d’eux détecte un herbivore, il prévient le reste des carnivores de sa [meute]( https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#les-meutes-de-carnivores) et attaque
-	Lorsqu’un herbivore est tué, un nouvelle appel aux carnivores de la [meute]( https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#les-meutes-de-carnivores) est lancé pour qu’ils se repaissent de son cadavre
-	Lorsque l’un d’entre eux détecte le joueur, il prévient le reste des carnivores de sa [meute]( https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#les-meutes-de-carnivores) et commence à lui tourner autour en attendant ses camarades
-	Une fois qu’un certain nombre de carnivores tournent autour du joueur, ils attaquent
-	Si les carnivores s’éloignent à plus de **30 unités** de leur point de [meute]( https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#les-meutes-de-carnivores), ils laissent partir leur proie et retourne près de leur meute