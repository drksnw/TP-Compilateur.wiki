# Description du langage

Le langage d'entrée est un pseudo-code en français. Celui-ci est composé d'au moins une fonction. Cette fonction doit être déclarée en tout premier (1ère ligne du fichier), il s'agit de la fonction principale.

## Fonctions

```
fonction foo()
debut
  ...
fin
```

### Appelle d'une fonction

#### Sans Argument

```
appelle foo()
```

#### Avec arguments

```
appelle foo(arg1, arg2, ...)
```

### Retourner une valeur

Pour retourner une valeur depuis une fonction, on utilise le mot clé ```retourne```. Voici un exemple :

```
function foo()
debut
  ...
  retourne <variable | valeur>
fin
```

Afin de récupérer la valeur, on appelle la fonction retournant la valeur de la manière suivante :

```
appelle foo() donne <variable>
```

## Boucles _while_

```
tant que <comparaison> faire
  ...
fintantque
```

## Opérations mathématiques

Liste des opération mathématiques

* Addition (+)
* Soustraction (-)
* Multiplication (*)
* Division (/)

> L'addition et la multiplication sont également valable pour les chaînes de caractères

Exemple :

## Assignation de variable

L'assignation se fait grâce au simbole (__=__), on peut assigner à une variable le type de valeurs suivantes :

* Valeur entière
* Chaîne de caractère
  * Délimitée par des guillemets ("...")

Exemple

```
i = 10
s = "Hello"
```

## Condition

```
si <comparaison> alors
  ...
sinon
  ...
finsi
```

La condition est une simple comparaison.

## Comparaisons

Liste des comparaisons

* Plus grand (>)
* Plus petit (<)
* Egal (==)

## Affichage d'une valeur

```
affiche <variable | valeur>
```

## Entrée d'une valeur

```
lire <variable>
```

## Nombre aléatoire

```
naleat <variable>
```
