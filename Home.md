# Welcome to the auto-formation-java_janvier2026 wiki!

## Héritage, composition et implementation
* **extends** : 1 classe peut étendre (hériter) que d’une seule classe
* **implements** : 1 classe peut implémenter plusieurs interfaces
* 1 interface peut hériter de plusieurs interfaces

## Commandes Git
* git add .
* git commit -m "init"
* git clone url
* git checkout -b branchName
* git push

## Java Record : 
* A utiliser pour des objets en lecture seule (une fois le record instancié, on ne peut plus le modifier)
* A utiliser au maximum (le + possible)

## List vs Set : 
* List : 
> * ordre = ordre d’arrivée dans la liste 
> * doublons possibles
* Set : 
> * ordre = aléatoire => ne pas se fier à l’ordre initial
> * pas de doublons si redéfinie la méthode hashcode() et equals()) pour permettre au HashSet d'identifier les doublons au niveau de l'égalité des attributs.

## Raccourcis IntelliJ
Nettoyer les imports : ctrl + maj + O
Reformat code : ctrl + alt + L
Reformat file : ctrl + alt + maj + L
Delete line : ctrl + L
Settings IntelliJ : ctrl + alt + S
Renommage des variables : (fn) + maj + F6

