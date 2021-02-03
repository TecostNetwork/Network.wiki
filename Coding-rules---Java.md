## Comparaison d'enums

Les enums doivent être comparées via == et non via equals() car c'est type-safe, null-safe, en cas d'erreur c'est détecté à la compilation et c'est plus pratique à écrire et à lire.

![](https://user-images.githubusercontent.com/74962829/106718060-ce2cae80-6600-11eb-861a-f2fa74e02649.png)

## If-else et accolades

De manière générale, on préfère avoir trop d'accolades que pas assez.

Les accolades rendent le code plus lisible et facilitent la maintenance. Il est arrivé d'ajouter une ligne dans un if sans accolades et de ne pas se rendre compte que cette ligne ne fait donc pas partie du if. L'effet n'est pas toujours vu immédiatement, en l'occurence ici c'était en production.

Si un if a une accolade, il faut mettre une accolade au else également. ça évitera les erreurs dues à la lisibilité.

![](https://user-images.githubusercontent.com/74962829/105326088-a2a3d000-5bcd-11eb-9261-ff9af1dcb378.png)

Idem pour les if-else imbriqués, lorsqu'un if contient un seul bloc mais qu'il est composé de plusieurs lignes (une boucle ou un autre if) il vaut mieux mettre les accolades. La ligne rouge ci-desous indique là où les accolades manquent : 

![](https://user-images.githubusercontent.com/74962829/105326637-3fff0400-5bce-11eb-8486-f2d9071b23c6.png)