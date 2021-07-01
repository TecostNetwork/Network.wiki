## Routine journalière

Il faut chaque jour aller vérifier s'il y a des tickets ou des rapports d'erreurs.

## Tickets

Les tickets sont écrits par nos clients lorsqu'ils rencontrent des bugs de comportement ou d'affichage inadéquats. Ils se trouvent dans l'ERP sous Produits > Gestion des tickets.

![](https://user-images.githubusercontent.com/74962829/124122376-4eebbb80-da76-11eb-94a3-6fa2a13c6dfb.png)

Si un ticket vous concerne : attribuez-le à vous et réglez-le dans un délai de 4 jours. Si vous n'arrivez pas à régler le ticket car vous êtes pris par d'autres trucs urgents, on en parle et on trouve quelqu'un d'autre.

Si la "plainte" du client semble injustifiée : 

*   Le client aimerait une amélioration : refuser le ticket en indiquant "Ceci concerne une amélioration, merci de voir avec Alexandre"
*   Le client n'a pas configuré ou utilisé la fonctionnalité correctement : refuser le ticket en indiquant comment il peut arriver à ses fins.
*   Le client n'a pas donné de détails suffisants pour comprendre le problème et le situer : mettre le ticket au statut "En attente du client"

Pour résoudre un ticket : 

*   S'attribuer le ticket et le mettre au statut "En cours".
*   Reproduire le bug chez soi (si nécessaire aller chercher un dump).
*   Régler le problème.
*   Faire un test anti-régressif si applicable (dans la plupart des cas).
*   Commiter les corrections.
*   Passer au statut "Terminé" en indiquant la prochaine version (la dernière).

Dans tous les cas : 

*   Notez le temps passé sur le ticket dans votre feuille horaire (en faisant référence au ticket).