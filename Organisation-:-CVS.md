## Créer une branche

*   Ouvrir un workspace sur le HEAD
*   S'assurer que le code est bien synchronisé et qu'il n'y a rien à commiter.
*   Sélectionner tous les projets > click droit > Team > Branch.
*   Nommer la branche comme tel : sipres/dev/DEV\_XXXXX\_config\_partners

## Merge branche -> HEAD

Lorsqu'en fin de développement, on veut reporter le code d'une branche DEV vers le HEAD : 

*   Ouvrir un workspace sur la branche de destination (le HEAD).
*   S'assurer que le code est bien synchronisé et qu'il n'y a rien à commiter.
*   Sélectionner tous les projets > click droit > Team > Merge.

## Merge HEAD -> branche

Sert à mettre à jour une branche de développement pour que le code soit à jour, avec les dernières fonctionnalités / corrections du HEAD.

*   Ouvrir un workspace avec la branche de destination (branche de dev).
*   Commiter les changements qui ne le sont pas encore. Si on ne le fait pas, ils ne seront pas écrasés, mais ils seront mélangés au code provenant du HEAD.
*   Sélectionner tous les projets > click droit > Team > Merge.

![](https://user-images.githubusercontent.com/74962829/103629132-3c1d8180-4f40-11eb-8fd0-2bcebf091380.png)

Dans la popup de merge : 

*   Pour le "end tag", choisir la branche HEAD.
*   Pour le "start tag", indiquer le tag au moment de la création de la branche. En principe c'est "Root\_nomDeLaBranche". Ce tag ne peut pas être trouvé via Browse, il faut malheureusement l'indiquer à la main. Par contre Eclipse indique si le tag est inconnu, donc pas d'erreur possible.
*   S'assurer que le radio "Preview the merge in the sychronize view" est coché.
*   Cliquer sur Finish.

![](https://user-images.githubusercontent.com/74962829/103629376-81da4a00-4f40-11eb-936c-986a8fada618.png)

À partir de ce moment, la vue synchronize s'ouvre et il faut : 

*   Merger les changements du HEAD vers le workspace local, via les opérations merge, overwrite, mark as merged...

Une fois que le code est rapatrié sur le workspace et que les conflits ont été résolu : 

*   Synchroniser le workspace avec la branche (voir image ci-dessous).
*   Commiter vers la branche.

![](https://user-images.githubusercontent.com/74962829/103630846-8ef83880-4f42-11eb-91b5-d4cc6530014d.png)