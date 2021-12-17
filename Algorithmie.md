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
`LR`, `L` et `R` sont des [macros](https://github.com/J0bot/etml_people_counter/blob/main/main_stuff/src/main.cpp#L36-L38).

À chaque exécution de la fonction, le programme compare la valeur reçue et la
stocke dans un tableau `states[]` de 4 cases si elle rempli certains critères.
À chaque fois qu'une nouvelle valeur arrive, le programme vérifie si celle-ci
"fait sens". Si ce n'est pas le cas, la variable contenant l'index du tableau
est remise à zéro et les valeurs précédentes ne sont pas prises en compte.

### Fonctionnement

Pour (essayer de) comprendre comment le code marche, il est préférable d'aller [lire les
commentaires](https://github.com/J0bot/etml_people_counter/blob/main/main_stuff/src/main.cpp#L142) dans celui-ci. Attention: le code a été écrit hâtivement et certains
[`if`](https://github.com/J0bot/etml_people_counter/blob/main/main_stuff/src/main.cpp#L188)s
ne sont jamais atteints.

Certains checks que le code entreprend:

1. Si la valeur `LR` se trouve dans la 4eme case du tableau `states[3]`, alors une
   personne est rentrée ou sortie.
2. Si cette même valeur se trouve dans n'importe quelle autre case, le tableau est
   considéré comme invalide est on recommence depuis le début.
3. Pour savoir si c'est une entrée ou une sortie, on compare la 3eme case du tableau:
   si c'est un `L`, c'est une entrée. `R`, c'est une sortie. Sinon, c'est invalide.

<!--
Le programme reçoit une nouvelle valeur:

* Si l'index du tableau est zéro et que la valeur reçue n'est pas `LR`, l'ajouter
  au tableau et quitte.
* Si la valeur est la même que la valeur précédemment entrée dans le tableau, quitte.
* Si la valeur est `LR` et que nous sommes à la dernière case du tableau, quelqu'un
  est rentré ou sorti:
  * Si la 3eme case du tableau contient `L`, c'est une entrée, si c'est `R`, c'est une
    sortie. sinon, ce n'est aucun des deux, et le résultat n'est pas pris en compte.
    dans les deux cas, on recommence à remplire le tableau depuis le début.
-->

