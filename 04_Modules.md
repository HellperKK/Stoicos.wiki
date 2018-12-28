
# De la limite des variables
Si la variables permettent de contenir des valeurs, cela peut devenir delicat quand il y a de nombreuses valeurs à gérer. Par exemple plus d'une cinquantaine de valeur (principalement des fonctions) sont définies par défauts dans leur propre variables. De plus, certaines fonction pourraient avoir des noms en conflit quand leur fonction est similaire, comme la fonction length pour compter soit les caractères d'une chaine de caractères soit les éléments d'un tableau.

Pour corriger ceci, les modules offrent une solution à la fois simple et efficace.

# Définition
Un module est une valeur spécial contenant plusieurs valeurs nommée. Et qui une fois stocké dans une variable permet l'accès d'une valeur nommé par la syntaxe `variable.nom` . Pour reprendre l'exemple des fonction length, celle pour les chaines des caractère se trouve dans le module `String` et est accessible via `String.length` et celle sur les tableaux l'est via `Array.length`.

En outre, voici la liste des modules présents par défaut :

* Array pour les tableaux
* String pour les chaines de caractères
* Struct pour les modules
* File pour les fichiers
* Games pour la création de jeux
* Math pour les fonction mathématiques
* Map pour les dictionnaires

# Convention de nom
On nottera d'ailleur que chaque module voit sont nom commencer par une majucule et que son nom représente soit le type de donnée qu'il manipule, soit sa fonction.
Ce n'est pas obligatoire mais fortement encouragé, en tant que convention de nommage.
