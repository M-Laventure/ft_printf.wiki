* **Parcourir la premiere chaine input** :
Le % declenche les actions a effectuer. Tant qu'on ne le trouve pas, la fonction continue de parcourir la chaine et d'imprimer "betement" les caracteres. Des qu'elle en trouve un, elle doit stocker tous les elements de la chaine de caractere jusqu'a tomber sur un **type** OU sur un **caractere/chiffre qui n'est pas une option**.

Une fois les caracteres stockes :

* **Cree et remplit notre chaine de caractere (celle qui sera affichee a la fin)** : 
1. On identifie et stock le dernier caractere/chiffre ou le type a part. Par exemple si c'est un "d", on recupere la variable qui correspond que l'on traite comme un int. 
2. S'il existe un h, l, L qui precede directement (a verifier) le type, on traite la variable/valeur de la facon appropriee.
3. On reprend la chaine de caractere stockee du debut et on commence par appeler les fonctions d'options qui vont nous permettre de malloc et remplir d'espaces et de zeros en fonction des options (et aussi des informations recuperees en 1 et 2 pour la taille du malloc).
4. On gere la largeur : on retrecit et agrandit en fonction de ce qui est specifie 
5. On change la precision de l'input (si c'est un char ca ne fait rien)

* **Affichage et return**
Une fois qu'on a fait tous ces traitements sur notre chaine de caractere, on affiche la chaine et on renvoie le nombre de caracteres.

**Questions & Remarques : **
- Pas besoin de traiter les autres conversions de reels differentes de "f"
- On n'est pas forces de malloc, on peut faire tous les traitements et afficher directement 
- le '*' wildcards est un bonus, ca peut etre cool de le faire par la suite
- lancer le checker des que possible pour voir les cas particuliers de printf
- checker ce que fait printf sur #0-0 
- on n'est pas obliges de faire un tableau de pointeurs sur fonction. On peut aussi faire une structure qui contient toutes les fonctions, et ensuite imbriquer cette structure dans une autre structure qui est celle de printf
