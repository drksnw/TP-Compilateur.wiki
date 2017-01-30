# Description du langage d'entrée

Le langage d'entrée est un genre de pseudo-code en français inventé pour ce projet. Celui-ci est composé d'au moins une fonction principale nommée _main_. Cette dernière peut être déclarée à n'importe quel endroit du fichier. La seule contrainte est que la 1ère ligne du fichier ne soit pas vide, il faut donc déclarer une fonction (la principale ou une autre) en début de fichier. La fonction _main_ est exécutée d'office (pas besoin de l'appeler).

De plus, ce langage permet de déclarer et d'appeler d'autres fonctions. Il permet également d'assigner des valeurs à une variable, d'effectuer des opérations arithmétiques et des comparaisons. Avec ce langage, on peut également effectuer des tests et des boucles.


> __Remarque__ : Les sauts de ligne sont importants et doivent être respectés.

## Fonctions

La déclaration d'une fonction se fait avec les mots-clés ```fonction```, ```debut``` et ```fin``` de la manière suivante :

```
fonction foo()
debut
  ...
fin
```

### Appelle d'une fonction

Pour appeler une fonction, on utilise le mot-clé ```appelle```. Dans l'état actuel, les fonctions ne peut-être appelées que depuis la fonction principale.

#### Sans Argument

Pour appeler une fonction sans argument, on utilise le mot-clé ```appelle``` suivi du nom de la fonction et de parenthèses vides.

```
appelle foo()
```

#### Avec arguments

Pour appeler une fonction sans argument, il suffit d'indiquer les arguments entre les parenthèses.

```
appelle foo(arg1, arg2, ...)
```

### Retour d'une valeur

Pour retourner une valeur (__stockée dans une variable__) depuis une fonction, on utilise le mot-clé ```retourne```. Voici un exemple :

```
function foo()
debut
  ...
  retourne <variable>
fin
```

Afin de récupérer la valeur, on appelle la fonction retournant la valeur de la manière suivante :

```
appelle foo() donne <variable>
```

Le mot-clé ```donne``` permet de récupérer la valeur de retour de la fonction et de l'assigner à une variable.

## Assignation de variable

L'assignation se fait grâce au signe __=__, on peut assigner à une variable le type de valeurs suivantes :

* Valeur entière
* Chaîne de caractère
  * Délimitée par des guillemets (__"..."__)

Exemple :

```
i = 10
s = "Hello"
```

## Opérations mathématiques

Voici la liste des opérations mathématiques qu'il est possible d'effectuer. Ces opérations peuvent être effectuées entre avec deux variables, deux valeurs ou une variable et une valeur.

* Addition (__+__)
* Soustraction (__-__)
* Multiplication (__*__)
* Division (__/__)

> Valable uniquement avec des valeurs entières.

## Comparaisons

Voici la liste des comparaisons. Ces comparaisons peuvent être effectuées entre deux variables, deux valeurs ou une variable et une valeur.

* Plus grand (__>__)
* Plus petit (__<__)
* Egal (__==__)

> Seules les valeurs entières peuvent être comparées.

## Boucle _while_

Pour effectuer une boucle, on utilise les mots-clés ```tant```, ```que```, ```faire``` et ```fintantque```. Le code contenu dans la boucle est effectué tant que la condition d'arrêt est vraie. La condition d'arrêt est une simple comparaison.

```
tant que <comparaison> faire
  ...
fintantque
```

## Condition

Pour tester si une condition est respectée, on utilise les mots-clés ```si```, ```alors```, ```sinon``` et ```finsi```. Le mot clé ```sinon``` est facultatif et permet d'indiquer un bout de code à effectuer si la condition est fausse. La condition est une simple comparaison.

```
si <comparaison> alors
  ...
sinon
  ...
finsi
```

## Affichage d'une valeur

Pour afficher une valeur ou la valeur d'une variable, on utilise le mot-clé ```affiche``` suivi de la valeur/variable.

```
affiche <variable | valeur>
```

La concaténation entre une chaîne de caractères et un nombre est possible. La seule contrainte est que le premier élément doit d'être une chaîne de caractères.

Exemple :

```
affiche "John a " + 5 + "ans."
```

Le résultat sera :

```
John a 5.0 ans.
```

Par contre le code suivant générera une erreur :

```
affiche 5 + " kg. de pommes."
```

Pour remédier à ce problème, on peut faire comme en Java :

```
affiche "" + 5 + " kg. de pommes."
```

Le résultat sera alors :

```
5.0 kg. de pommes.
```

## Entrée d'une valeur

Afin de récupérer une valeur rentrée par l'utilisateur depuis le terminal, on utilise le mot-clé ```lire``` suivi de la variable qui stockera la valeur entrée.

```
lire <variable>
```

## Nombre aléatoire

Pour tirer un nombre aléatoire et le stocker dans une variable, on utilise le mot-clé ```naleat``` suivi de la variable.

```
naleat <variable>
```

> Le nombre est tiré aléatoirement entre 0 et 10'000.
