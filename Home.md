# Introduction

Ce projet s'inscrit dans le cadre du cours de compilateur. Durant ce projet, on a réalisé un interpréteur en Python.
Cet interpréteur interprète du pseudo-code français vers du langage Python. Ce pseudo-code a été inventé pour l'occasion (le langage est expliqué plus en détails dans les chapitres suivant).
L'interpréteur reçoit comme entrée un fichier texte contenant du pseudo-code et comme sortie toutes valeurs à afficher lors de l'interprétation du code.
L'interpréteur doit également générer un fichier contenant le code sous forme de lexème et un deuxième fichier contenant un arbre syntaxique.

## Objectifs initiaux

Initialement, l'interpréteur doit être capable d'interpréter le pseudo-code d'entrée contenant les éléments suivants :

* Des fonctions
  * Appelle d'une fonction dans une autre fonction
* Affectation de variable (valeur entière)
* Affichage d'une valeur
* Condition (if)
* Boucle (while)
* Comparaison
* Incrémentation

## Contraintes

Pour la réalisation de ce projet, quelques contraintes ont été données :

* Langage de programmation : Python.
* Analyseurs lexical et syntaxique basés sur PLY.
* Construction d'un arbre syntaxique.
* Etapes intermédiaires du traitement (lexèmes, AST, éventuellement couture, ...) facilement accessibles.