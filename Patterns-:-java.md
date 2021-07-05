## Export de documents

Lorsqu'il faut exporter des documents : 

*   La méthode d'export qui fabrique le fichier doit se trouver dans un service.
*   Elle prend en paramètre un OutputStream.
*   L'appelant (au niveau contrôleur ou helper) doit ouvrir le stream via un try-with-resource. Cela permet de fermer le stream quoiqu'il arrive, même en cas d'exception.
*   L'appelant doit mettre un catch Exception, afficher un message générique et générer un rapport d'erreur. Cela permet de ne pas bloquer l'utilisateur, de lui mettre un message compréhensible, et de récupérer un rapport d'erreur chez nous quand-même.

![](https://user-images.githubusercontent.com/74962829/124466988-87053e00-dd97-11eb-9a67-4fe1c4768044.png)