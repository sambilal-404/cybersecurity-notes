# rate limitin 
## principe :
bloquer les requettes ip des utilisateurs si on depasse certain limite , mais comment compter ? `ici intervient les algorithme`

## algorithme :
### fixed window :
`limage` : le temps est decouper en tranche dune minutes chaque tranche a un conteur . dont on pose notre regle:

1. lavantage :
tres simple a implementer il suffit de diviser le temps en fenetre fix ,poser un conteur pour chaque client , incrementer pour chaque requette , et bloquer si on depasse la limite jusqu'a la nouvelle fenetre 

2. le probleme :
`lattaque par fenetre` : par exemple si la regle est **100 requette pendant une minute** lattaquant peux envoyer 100 requette dans la derniere seconde de la premiere minute , et 100 requette pendent la premiere seconde la deuxieme minutes ,donc 200 requette pendant 2seconde 

### 
