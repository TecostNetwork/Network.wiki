Le composant `<sipres:trace>` permet d'afficher les informations relatives à la dernière modification apporté sur une entité implémentant `ITraceModification` (date de modification, utilisateur ayant effectué la modification, institution). Par défaut le composant affiche une icone de trace avec un tooltip contenant toutes les informations relatives à la dernière modification.

### Attributs

<table><tbody><tr><td>id</td><td>&nbsp;</td><td>obligatoire</td></tr><tr><td>modification</td><td>Lien vers le DataModification de l'entité</td><td>obligatoire</td></tr><tr><td>displayDate</td><td>Affichage de la date de modification</td><td>défaut : false</td></tr><tr><td>displayOrganization</td><td>Affichage de l'institution de l'utilisateur</td><td>défaut : false</td></tr><tr><td>displayUserName</td><td>Affichage du nom complet de l'utilisateur</td><td>défaut : false</td></tr></tbody></table>

Il suffit qu'un des attribut (displayDate , displayOrganization, displayUserName) soit à true pour que l'icone ne soit plus affichée et que le texte s'affiche à la place. Dans tous les cas, un tooltip contentant toutes les informations est toujours affiché.

### Exemple

```html
<sipres:trace id="creation" displayDate="true" displayOrganization="true" displayUserName="true" modification="#{evaluation.modification}" />
```