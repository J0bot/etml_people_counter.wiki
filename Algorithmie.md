# Algorithmie

## Noyau principal

Le code qui nous permet de compter le nombre de personnes entrant ou sortant se
trouve dans la fonction "checkLasers()". Cette fonction fait au début appel à
"getState()", qui nous permet de touver l'état des lasers (allumés, bloqués...).
Les états que peut retourner cette fonction sont les suivants:
```
LR : Les deux lasers ne sont pas bloqués
L  : Le laser de gauche n'est pas bloqué
R  : Le laser de droite n'est pas bloqué
0  : Les deux lasers sont bloqués
```
`LR`, `L` et `R` sont des macros.

À chaque exécution de la fonction, le programme compare la valeur reçue et la
stocke dans un tableau `states[]` de 4 cases si elle rempli certains critères.
À chaque fois qu'une nouvelle valeur arrive, le programme vérifie si celle-ci
"fait sens". Si ce n'est pas le cas, la variable contenant l'index du tableau
est remise à zéro et les valeurs précédentes ne sont pas prises en compte.

### Fonctionnement

L'algorithme a été créé avec ces suppositions:

1. Si la valeur `LR` se trouve dans la 4eme case du tableau `states[3]`, alors une
   est rentrée ou sortie.
2. Si cette même valeur se trouve dans n'importe quelle autre case, le tableau est
   considéré comme invalide est on recommence depuis le début.