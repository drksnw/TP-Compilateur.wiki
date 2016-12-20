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

### Retour d'une valeur

Pour retourner une valeur (stockée dans une variable) depuis une fonction, on utilise le mot clé ```retourne```. Voici un exemple :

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

## Boucle _while_

```
tant que <comparaison> faire
  ...
fintantque
```

## Opérations mathématiques

Liste des opération mathématiques

* Addition (__+__)
* Soustraction (__-__)
* Multiplication (__*__)
* Division (__/__)

> L'addition et la multiplication sont également valable pour les chaînes de caractères

Exemple :

## Assignation de variable

L'assignation se fait grâce au signe __=__, on peut assigner à une variable le type de valeurs suivantes :

* Valeur entière
* Chaîne de caractère
  * Délimitée par des guillemets (__"..."__)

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

## Comparaisons

Liste des comparaisons

* Plus grand (__>__)
* Plus petit (__<__)
* Egal (__==__)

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
