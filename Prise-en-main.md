# Prise en main

Notre interpréteur est composé de quatre fichiers qui doivent se trouver au même emplacement :

| Fichier         | Fonction                            |
| :-------------- | :---------------------------------- |
| parser.py       | Analyseur syntaxique                |
| interpreter.py  | Analyseur sémantique                |
| lex.py          | Analyseur lexical                   |
| AST.py          | Construction de l'arbre syntaxique  |

Un dossier _generated_ doit également être présent à l'emplacement des fichiers.

## Lancement de l'interpréteur

Le lancement de l'interpréteur se fait de la manière suivante :

```bash
python interpreter.py <file>
```

> __Remarque :__ Le fichier ```<file>``` doit contenir au minimum la fonction _main_ et la première ligne ne peut pas être vide.

### _Hello World_

Voici le code pour afficher le fameux _Hello World !_ :

```
fonction main ()
debut
 affiche "Hello world !"
fin
```

Le résultat du code ci-dessus est :

```bash
Hello world !
```

> __Remarque :__ Les points importants sont d'avoir la déclaration de la fonction principale en début de fichier et que celle-ci ne soit pas vide.
