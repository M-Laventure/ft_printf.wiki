# Update 13/03

**Parcourir la premiere chaine d'input** :
- Le % declenche les actions a effectuer. Tant qu'on ne le trouve pas, la fonction continue de parcourir la chaine et d'imprimer "betement" les caracteres. Des qu'elle en trouve un, elle doit scaner tous les elements de la chaine de caractere jusqu'a tomber sur un **type** OU sur un **caractere/chiffre qui n'est pas une option**.
- On utilise stdarg pour passer d'un argument a l'autre a chaque fois qu'on passe par un %

**Remplir la structure ** : 
1. On recupere toutes les options et on les met dans la structure s_options via la fonction get_options
2. On affiche au fur et a mesure les caracteres en s'assurant de respecter l'ordre de priorite de chaque option via la fonction print_format

**return**
On renvoie le nombre de caracteres.

Elements pour optimiser la fonction
- creer une variable binaire sur 32 bits (explication? @M-Laventure)

**Questions & Remarques :**
- Pas besoin de traiter les autres conversions de reels differentes de "f"
- le '*' wildcards est un bonus, ca peut etre cool de le faire par la suite
- lancer le checker des que possible pour voir les cas particuliers de printf
- checker ce que fait printf sur #0-0 
_____________________________________________________________________________________________
_**Premiere version**_
_* **Parcourir la premiere chaine input** :_
_Le % declenche les actions a effectuer. Tant qu'on ne le trouve pas, la fonction continue de parcourir la chaine et d'imprimer "betement" les caracteres. Des qu'elle en trouve un, elle doit stocker tous les elements de la chaine de caractere jusqu'a tomber sur un **type** OU sur un **caractere/chiffre qui n'est pas une option**._

_Une fois les caracteres stockes :_

_* **Cree et remplit notre chaine de caractere (celle qui sera affichee a la fin)** : _
_1. On identifie et stock le dernier caractere/chiffre ou le type a part. Par exemple si c'est un "d", on recupere la variable qui correspond que l'on traite comme un int. _
_2. S'il existe un h, l, L qui precede directement (a verifier) le type, on traite la variable/valeur de la facon appropriee._
_3. On reprend la chaine de caractere stockee du debut et on commence par appeler les fonctions d'options qui vont nous permettre de malloc et remplir d'espaces et de zeros en fonction des options (et aussi des informations recuperees en 1 et 2 pour la taille du malloc)._
_4. On gere la largeur : on retrecit et agrandit en fonction de ce qui est specifie _
_5. On change la precision de l'input (si c'est un char ca ne fait rien)_

_* **Affichage et return**_
_Une fois qu'on a fait tous ces traitements sur notre chaine de caractere, on affiche la chaine et on renvoie le nombre de caracteres._

_**Questions & Remarques :**_
_- Pas besoin de traiter les autres conversions de reels differentes de "f"_
_- On n'est pas forces de malloc, on peut faire tous les traitements et afficher directement _
_- le '*' wildcards est un bonus, ca peut etre cool de le faire par la suite_
_- lancer le checker des que possible pour voir les cas particuliers de printf_
_- checker ce que fait printf sur #0-0 _
_- on n'est pas obliges de faire un tableau de pointeurs sur fonction. On peut aussi faire une structure qui contient toutes les fonctions, et ensuite imbriquer cette structure dans une autre structure qui est celle de printf_
