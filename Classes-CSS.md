## Taille des icônes

`<t:icon icon="#{​​​icons.generic.edit}​​​​​​​​​​" styleClass="fa-10x"/>` fait une icône taille x10

Les règles possibles sont :

*   `fa-lg` (large)
*   `fa-sm` (small)
*   `fa-xs` (extra-small)
*   `fa-2x`  jusqu'à  `fa-10x`  (pour le facteur de taille)

à utiliser avec parcimonie par contre car on veut des icônes de taille standard dans la plupart des cas. On ne devrait appliquer ces règles que dans des cas très spéciaux comme une landing page ou page d'accueil avec de grosses icônes.

## Marges

Pour mettre des marges à un élément, on peut utiliser les classes : 

*   `p-mt` (margin top)
*   `p-mr` (margin right)
*   `p-mb` (margin bottom)
*   `p-ml` (margin left)

Cela met une marge de 1rem qui convient dans la plupart des cas. ça permet de remplacer les `style="margin-top: 20px"` et cie. Il est également possible de spécifier la taille de la marge via `p-mt-1` `p-mt-2`... mais il convient d'utiliser la version sans nombre par défaut afin d'avoir des marges similaires dans la plupart des cas.