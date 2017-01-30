# Analyse lexicale

L'analyse lexicale permet d'obtenir un fichier contenant du code sous forme de lexème.

## Tokens

Les tokens de ce projet sont l'ensemble des mots-clé réservés et des données que le programme peut traiter.

### Mots-clés réservés

* fonction
* debut
* retourne
* fin
* appelle
* donne
* lire
* affiche
* si
* alors
* sinon
* finsi
* tant
* que
* faire
* fintantque
* naleat
* inc
* dec

### Données traitables

| Nom        | Donnée                           |
| ---------- | -------------------------------- |
| NUMBER     | Valeur entière                   |
| ADD_OP     | Addition/Soustraction            |
| MUL_OP     | Multiplication/Division          |
| CMP_OP     | Comparaison (__<__, __>__)       |
| EQ_OP      | Egalité (__==__)                 |
| NEQ_OP     | Inégalité (__!=__)               |
| IDENTIFIER | Nom de variable                  |
| STRING     | Chaîne de caractères (__"..."__) |
| newline    | Saut de ligne                    |
