Le composant `<sipres:documentsDownloader>` permet d'afficher les documents joints d'une entité et les télécharger. Par défaut le composant affiche un document par ligne : un bouton de téléchargement illustré par l’icône du docType suivi par le libellé du document.

*   Le composant installe automatiquement ExportUtils.installExportInfo() donc il n'y a pas à s'en soucier.
*   Le composant insère un log d'action "download" lors d'un téléchargement.

![](https://user-images.githubusercontent.com/74962829/102999902-35e3da00-452a-11eb-9a99-6f22e1a61104.png)

### Attributs

<table><tbody><tr><td>id</td><td>&nbsp;</td><td>obligatoire</td></tr><tr><td>documents</td><td>Liste des documents à afficher (List&lt;GeneralDocument&gt;)</td><td>obligatoire</td></tr><tr><td>styleClass</td><td>&nbsp;Class appliquée à chaque élément représentant un document. Le composant utilise un "p-grid", ce qui permet de définir le nombre de documents à afficher par ligne en utilisant un "p-col-12" ou autre.</td><td>défaut : p-col-12</td></tr><tr><td>rendered</td><td>&nbsp;</td><td>défaut : true</td></tr><tr><td>downloadActionBtnState</td><td>ControlState permettant de définir l'état du bouton de téléchargement de chaque document. Si non spécifié : title = le nom du fichier et disabled = false.</td><td>défaut : null</td></tr></tbody></table>

### Exemple

```
<sipres:documentsDownloader id="documentsDownload" documents="#{exam.currentVersion.documents}" />
```