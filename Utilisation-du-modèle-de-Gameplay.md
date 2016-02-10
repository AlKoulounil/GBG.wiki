# A. Description
Le système de Gameplay a pour but de permettre la manipulation d'une bonne part des règles du jeu directement dans l'éditeur Unity sans avoir à chaque fois à modifier du code.

# B. Objets manipulés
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
### 3a. Variables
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

# C. Création dans l'éditeur Unity
Chacun des types d'objets précédemment cités est un script, que l'on trouve dans l'éditeur Unity quand on click sur le "Add Component" d'un Game object. Ils sont tous dans le dossier Script, suivi du nom du sous-dossier (qui correspond au namespace dans le code). Par exemple, Character est dans Script->Beings->Character.


# D. Positionnement dans la hiérarchie des objets du jeu

# E. Formules
