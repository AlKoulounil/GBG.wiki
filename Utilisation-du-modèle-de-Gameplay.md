# A. Description
Le système de Gameplay a pour but de permettre la manipulation d'une bonne part des règles du jeu directement dans l'éditeur Unity sans avoir à chaque fois à modifier du code.

# B. Création dans l'éditeur Unity
Chacun des types d'objets précédemment cités est un script, que l'on trouve dans l'éditeur Unity quand on click sur le "Add Component" d'un Game object. Ils sont tous dans le dossier Script, suivi du nom du sous-dossier (qui correspond au namespace dans le code). Par exemple, Character est dans Script->Beings->Character.
Typiquement, le game designer va construire des hiérarchies de GameObjects (en cliquant droit quelque part dans la hiérarchie et faisant auxquels il associera 0, 1, ou plusieurs components

# C. Positionnement dans la hiérarchie des objets du jeu
_(chapitre à copier dans la page "Bonnes pratiques")_
## Positionnnement dans le reste de la hiérarchie
* Les VarType sont à déclarer Rules -> VarTypes.
* Les scripts Beings s'attachent directement comme composant de l'objet du jeu qu'ils concernent.
* Dans Rules -> Prefab (à renommer), il y a la définition des types d'objets standard du jeu. C'est ici qu'on répond à la question : qu'est-ce qui caractérise un personnage ou un groupe de personnage. C'est là qu'on doit agir s'il on veut créer une nouvelle caractéristique sur un objet du jeu.
 * Quand on a fini de modifier un Prefab, il faut cliquer sur "Apply" en haut à droite de l'inspector pour appliquer ses modifications à tous les instances concernées du jeu (tous les personnages, tous les groupes de personnages, etc.)
 * ATTENTION : C'est le seul endroit où on doit s'autoriser à cliquer sur Apply, pour ne pas tout casser.
 * Si on veut annuler ses dernières modifications, on peut cliquer sur Revert.
 * NB : Ne pas hésiter à créer des sous-folder de Rules -> Prefab (en créant des game objects vide qui servent de dossier), si on commence à en avoir beaucoup.
* Dans Rules -> Generables, il y a des instances de prefab, ce sont des copies des Prefabs qui sont sensées être utilisées par les Generator, c'est ici qu'on est sensé assigner les valeurs par défaut
 * ATTENTION : ne **JAMAIS** utiliser Apply ici, sous peine d'appliquer tout ce qui est spécifique à ce Generable à tous les autres objet liés au même Prefab.
* Les Generators sont placés dans Rules->Generator. On doit créer un GameObject par Generator.

## Organisation des objets de Gameplay les uns par rapport aux autres
* Ne pas hésiter à créer des sous-folder en créant des game objects vide qui servent de dossier, si on commence à avoir beaucoup de Game Object fils pour un Game object donné. Dans tout le reste de cette page, quand on parle des fils d'un Game object, cela inclu égalemetn tout ses petit-fils, arrière petit-fils, etc.
* Les _Group_ doivent avoir un objet fils vide "GroupComposition" qui sert de dossier pour ranger tous les Characters du groupe.
* Chaque _Container_ est à créer comme composant d'un game object fils du Being auquel il est attaché.
 * NB: Ne pas oublier d'attacher le container à son Being père
 * NB: Donner des noms bien clairs à chaque container
* Chaque _Value_ (_Variable_ ou _Statistic_) est à créer comme composant d'un game object fils du _Container_ à laquelle elle est attachée.
 * En principe, on essaiera de créer une seule value par game object.
 * NB: Les noms des value sont directement utilisées dans les formules : leur donner au maximum des noms clairs, concis et sans espace
 * NB : Comme on y accède sous la forme [being].[value] , les noms des value doivent être unique pour un même Being. Un message d'erreur est lancé au démarrage sinon.
* Les _Trigger_, _Condition_ et _Effect_ sont à placer comme composant d'un même Game Object, fils d'un Container.
 * Il est possible d'en placer autant qu'on veut de chaque.
 * Chaque _Effect_ sera executé à chaque fois que l'un des _Trigger_ s'active, et uniquement si l'ensemble des _Condition_ renvoie vrai


# D. Explication de chaque objet manipulés
Ceci est la liste des objets utilisables, rangés par type.
## 1. Beings
Les _Beings_ sont les objets qui existent "physiquement", typiquement ceux qui sont susceptibles d'apparaitre sur la carte du jeu.
### 1a. Character
Ce sont les personnages du jeu.
### 1b. Group
Ce sont des groupes de personnages dans le jeu. Chaque groupe contient de 1 à plusieurs personnage, et ce sont les groupes de personnages que l'on affiche sur la carte du jeu.
## 2. Containers
Chaque _Being_ peut avoir plusieurs _Container_, ce sont les différentes catégories de choses qui le caractérisent ou qu'il possèdent. Exemple de _Container_: Inventaire, fiche de caracs, système de traits, Ensemble des désirs, etc.
## 3. Values
Chaque _Container_ sert à contenir des _Value_. Ce sont l'ensemble des objets qui ont un nom utilisable dans les _Formula_.
### 3a. Variables
Les objets "Variables"
### 3b. Statistics
## 4. Triggers
### 4a. Daily
### 4b. Click
## 5. Effects
### 5a. Transformation
### 5b. Die
### 5c. Log
### 5d. Popup
### 5d. RunGenerator
## 6. Conditions 
### 6a. Comparator
### 6b. Random
## 7. Generators

* 

# E. Formules
