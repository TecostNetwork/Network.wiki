## Export de documents

Lorsqu'il faut exporter des documents : 

*   La méthode d'export qui fabrique le fichier doit se trouver dans un service.
*   Elle prend en paramètre un OutputStream.
*   L'appelant (au niveau contrôleur ou helper) doit ouvrir le stream via un try-with-resource. Cela permet de fermer le stream quoiqu'il arrive, même en cas d'exception.
*   L'appelant doit mettre un catch Exception, afficher un message générique et générer un rapport d'erreur. Cela permet de ne pas bloquer l'utilisateur, de lui mettre un message compréhensible, et de récupérer un rapport d'erreur chez nous quand-même.

![](https://user-images.githubusercontent.com/74962829/124466988-87053e00-dd97-11eb-9a67-4fe1c4768044.png)

## Formatage des dates

Pour formater des dates en Java, utiliser le `DateUtils.dateFormat().format(maDate)`.

*   Il existe plusieurs méthodes du même genre pour le formatage : 
    *   `DateUtils.dateFormat().format(maDate);` Date seule sans les heures (le plus courant lorsqu'on a des dates et que les heures ne nous intéressent pas).
    *   `DateUtils.dateTimeFormat().format(maDate);` Date et heure avec les minutes et secondes (quasi jamais utilisé).
    *   `DateUtils.dateTimeMinFormat().format(maDate);` Date et heure avec les minutes (le plus courant si on a besoin des heures).
*   Ne pas utiliser SimpleDateFormat ou d'autres techniques qui nécessitent de définir à chaque fois un pattern. L'idée est que les patterns qu'on utilise sont standards et qu'on ne veut pas devoir les adapter partout le jour où on change (même si c'est peu probable). En plus, c'est plus simple à faire avec DateUtils.

Ci-dessous : à gauche c'est bon, à droite c'est pas bon : 

![](https://user-images.githubusercontent.com/74962829/124467721-84efaf00-dd98-11eb-803f-df29325a9ebc.jpeg)