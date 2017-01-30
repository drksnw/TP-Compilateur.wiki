# Exemples de code

## Plus petit, plus grand

Exemple de code du jeu "Plus petit, plus grand"

```
fonction main ()
debut
    found = 0
    naleat secret

    te = 0
    appelle testy() donne te
    affiche te

    affiche "Entrez votre nom"
    lire nom

    tant que found == 0 faire
        affiche "Entrez un nombre:"
        lire guess
        appelle teste_nombre(guess,secret) donne found
    fintantque

    affiche "Félicitations "+nom+12

fin

fonction teste_nombre(guess, secret)
debut
    val = 0
    si guess > secret alors
        affiche "Trop grand !"
    sinon
        si guess < secret alors
            affiche "Trop petit !"
        sinon
            affiche "Gagné !"
            val = 1
        finsi
    finsi
    retourne val
fin

fonction testy()
debut
  val = 10
  retourne val
fin
```