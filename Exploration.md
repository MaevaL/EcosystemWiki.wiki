## <a name="Ruines"></a>Les ruines
Les ruines sont les vestiges de l'ancienne civilisation peuplant autrefois la terre. Elles sont disséminées dans le dôme et contiennent de nombreuses ressources rares et très utiles comme des [circuits imprimés](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#circuits-imprim%C3%A9s) ou des [blueprints](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#blueprints).

## Collecte de ressources
Dans son environnement, le joueur peut ramasser différentes ressources qui seront automatiquement transmises à l'[espace de stockage](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village#stockage):

### <a name="Arbres"></a>Arbres
Permet de récupérer du [bois](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#bois) en les détruisant.

### <a name="Herbivores"></a>[Les herbivores](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#les-herbivores)
Mangent la [végétation](https://github.com/MaevaL/EcoSystem/wiki/Fonctionnement-de-l'%C3%A9cosyst%C3%A8me#nourriture-disponible). Permet de récupérer de la [viande](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#viande) en les tuant.

### <a name="Pousses de cérales"></a>Pousses de céréales  
Permet de récupérer des [céréales](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#céréales) en les détruisant. Il s'agit également d'une des nourritures des [herbivores](https://github.com/MaevaL/EcoSystem/wiki/Exploration#herbivores)

### <a name="Débris métalliques"></a>Débris métalliques
Permet de récupérer du [métal](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#métal) en les détruisant.

### <a name="Matériel électrique"></a>Matériel électronique 
Permet de récupérer des [circuits imprimés](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#circuits) en les détruisant. Trouvé uniquement dans les [ruines](https://github.com/MaevaL/EcoSystem/wiki/Exploration#les-ruines).

## Les dangers
L'environnement est parsemé de dangers pouvant gêner le joueur dans son exploration

### L'eau
L'[eau](https://github.com/MaevaL/EcoSystem/wiki/Exploration#leau) constitue un obstacle pour le joueur. Si la camera passe sous l'eau, le [robot](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot) perd **immédiatement** l'intégralité de sa [batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#la-batterie). Une animation indique alors au joueur qu'[il n'a plus de batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#manque-de-batterie). De plus, le robot désactivé est téléporté sur le rivage en un point fixé au préalable pour chaque point d'eau (peut-être en rapport avec le puits). Le joueur peut ainsi le récupérer et le ramener sur le [réseau](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village#le-r%C3%A9seau) pour le réactiver.


### Les carnivores 
Les [carnivores](https://github.com/MaevaL/EcoSystem/wiki/Les-esp%C3%A8ces-vivantes#carnivores) attaquent le joueur lorsque celui-ci se trouve sur leur territoire. Leurs attaquent consomment de la jauge de [l'accumulateur](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#laccumulateur) du joueur.

### Le niveau de [batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#batterie)
En dehors de son [réseau](https://github.com/MaevaL/EcoSystem/wiki/Gestion-du-village#réseau), le niveau de [batterie](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#batterie) du joueur baisse en permanence. Son exploration est donc limités en temps.

## Les "landmarks"
**Les landmarks seront des ruines comme les autres si le temps nous manque pour faire des bâtiments intéressants visuellement**

Les landmarks sont des points d’intérêts ainsi que des repères visuels permettant au joueur de s'orienter. La plupart du temps, il s'agit de [ruines](https://github.com/MaevaL/EcoSystem/wiki/Exploration#les-ruines) contenant un [puzzle](https://github.com/MaevaL/EcoSystem/wiki/Exploration#les-puzzles).

### <a name="Puzzles"></a>Les puzzles
Afin de les résoudre, le joueur va devoir utiliser tous les outils à sa disposition ([rayon tracteur](https://github.com/MaevaL/EcoSystem/wiki/Modes-du-robot#rayon-tracteur), [rayon destructeur](https://github.com/MaevaL/EcoSystem/wiki/Modes-du-robot#rayon-destructeur), [mouvements](https://github.com/MaevaL/EcoSystem/wiki/Caract%C3%A9ristiques-du-robot#se-d%C3%A9placer)) afin d'obtenir un [blueprint](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#blueprints).

Chaque [blueprint](https://github.com/MaevaL/EcoSystem/wiki/Les-ressources#blueprints) est stocké dans une **[caisse spéciale](ref)** qui doivent être amenées à un **[point spécifique](ref)** dans la ruine (ordinateurs) pour l'ouvrir.
Ces **[caisses spéciales](ref)** ne peuvent pas sortir du bâtiment dans lequel elles se trouvent. 

==> Ceci doit être prévu dans le level design du bâtiment 
