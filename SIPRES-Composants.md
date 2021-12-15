# sipres:applicantLink

Le composant `<sipres:applicantLink>` permet d'afficher les informations d'un bénéficiaire ainsi qu'un lien pour l'ouverture de son contexte. Par défaut, le composant affiche l'icône d'ouverture du bénéficiaire ainsi que : nom prénom (date de naissance municipalité actuelle), sur une même ligne.

### Attributs

<table><tbody><tr><td>id</td><td>&nbsp;</td><td>obligatoire</td></tr><tr><td>applicant</td><td>Bénéficiaire dont on souhaite afficher les informations</td><td>obligatoire</td></tr><tr><td>displayBirthDate</td><td>Affichage de la date de naissance du bénéficiaire</td><td>défaut : true</td></tr><tr><td>displayDetails</td><td>Affichage d'informations supplémentaire sur une colonne du bénéficiaire comme :&nbsp;<br>nom, prénom, avs, date de naissance et municipalité actuelle</td><td>défaut : false</td></tr></tbody></table>

# sipres:requestLink

Le composant `<sipres:requestLink>` permet d'afficher les informations d'une demande ainsi qu'un lien pour l'ouverture de son contexte. Par défaut, le bouton ouvre simplement le contexte de la demande sans redirection ou contrôleur de retour.

### Attributs

<table><tbody><tr><td>id</td><td>&nbsp;</td><td>obligatoire</td></tr><tr><td>request</td><td>La demande dont on souhaite afficher les informations</td><td>obligatoire</td></tr><tr><td>openContext</td><td>Lien vers la méthode d'ouverture du contexte</td><td>défaut : loadContext(request)</td></tr></tbody></table>

# sipres:documentsDownloader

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

# sipres:documentsUploader

Le composant `<sipres:documentsUploader>` permet d'afficher, d'ajouter et de supprimer les documents liés à une entité, par exemple depuis la popup d'édition de celle-ci. Il affiche sous forme de tableau pour chaque document : 

*   Type de document (si celui-ci n'est pas défini)
*   Nom du document
*   Bouton de téléchargement (avec icône du type de fichier)
*   Bouton de suppression

![](https://user-images.githubusercontent.com/74962829/103000804-09c95880-452c-11eb-8313-5c8073817e30.png)

### Attributs

<table><tbody><tr><td>id</td><td>&nbsp;</td><td>obligatoire</td></tr><tr><td>documents</td><td>Liste des documents à gérer, bindé au contrôleur (List&lt;GeneralDocumentDto&gt;)</td><td>obligatoire</td></tr><tr><td>styleClass</td><td>Définit le style pour le composant</td><td>&nbsp;</td></tr><tr><td>rendered</td><td>Affichage d'informations supplémentaire sur une colonne du bénéficiaire comme :&nbsp;<br>nom, prénom, avs, date de naissance et municipalité actuelle</td><td>défaut : true</td></tr><tr><td>applicant</td><td>Bénéficiaire lié&nbsp;aux documents&nbsp;que l'on souhaite modifier</td><td>défaut : null</td></tr><tr><td>definedDocumentType</td><td><p>Définit le type de document à utiliser (données de soins, procurations...), parmi les types prédéfinis.</p><ul><li>S'il n'est pas défini, l'utilisateur aura le choix du type de document. Le composant affiche également le type de document pour chacun d'eux.</li><li>S'il est défini (via une valeur de l'enum GeneralDocumentPredefinedType), l'utilisateur n'a pas le choix du type de document et les types ne sont pas affichés par le composant (vu que tous les mêmes). A écrire comme un String normal (ex : definedDocumentType="CARE_DATA")</li></ul></td><td>défaut : null</td></tr><tr><td>documentType</td><td>Définit le type de document à utiliser, parmi les types configurables (ou prédéfinis, mais lorsque ceux-ci ne sont pas connus à l'avance). La logique est la même que pour l'attribut précédent.</td><td>défaut : null</td></tr></tbody></table>

Dans le cas où les attributs **definedDocumentType** et **documentType** sont les deux définis à la fois, l'attribut **documentType** sera utilisé et l'attribut **definedDocumentType** sera ignoré.

### Exemple

Dans le xhtml : 

```html
<sipres:documentsUploader id="documents" documents="#{editTherapy.documentsDto}" 
    definedDocumentType="CARE_DATA"
 applicant="#{editTherapy.therapy.applicant}" />
```

Dans le contrôleur .java : 

```java
private List<GeneralDocumentDto> documentsDto = new ArrayList<>();

public List<GeneralDocumentDto> getDocumentsDto() {
    return documentsDto;
}

public void setDocumentsDto(List<GeneralDocumentDto> documentsDto) {
    this.documentsDto = documentsDto;
}

public void enter() {
    documentsDto = GeneralDocumentDto.parseToDto(therapyVersion.getDocuments());
}

public void save(ActionEvent e) {
    therapyVersion.setDocuments(GeneralDocumentService.mergeDto(documentsDto));
    TherapyService.merge(therapy, therapyVersion);
}
```

# sipres:trace

Le composant `<sipres:trace>` permet d'afficher les informations relatives à la dernière modification apporté sur une entité implémentant `ITraceModification` (date de modification, utilisateur ayant effectué la modification, institution). Par défaut le composant affiche une icone de trace avec un tooltip contenant toutes les informations relatives à la dernière modification.

### Attributs

<table><tbody><tr><td>id</td><td>&nbsp;</td><td>obligatoire</td></tr><tr><td>modification</td><td>Lien vers le DataModification de l'entité</td><td>obligatoire</td></tr><tr><td>displayDate</td><td>Affichage de la date de modification</td><td>défaut : false</td></tr><tr><td>displayOrganization</td><td>Affichage de l'institution de l'utilisateur</td><td>défaut : false</td></tr><tr><td>displayUserName</td><td>Affichage du nom complet de l'utilisateur</td><td>défaut : false</td></tr></tbody></table>

Il suffit qu'un des attribut (displayDate , displayOrganization, displayUserName) soit à true pour que l'icone ne soit plus affichée et que le texte s'affiche à la place. Dans tous les cas, un tooltip contentant toutes les informations est toujours affiché.

### Exemple

```html
<sipres:trace id="creation" displayDate="true" displayOrganization="true" displayUserName="true" modification="#{evaluation.modification}" />
```

# p:accordionPanel

Composant PrimeFaces : [https://primefaces.github.io/primefaces/8_0/#/components/accordionpanel](https://primefaces.github.io/primefaces/8_0/#/components/accordionpanel)

### Ajout de boutons dans les headers des tabs

![](https://user-images.githubusercontent.com/74962829/103001397-35007780-452d-11eb-9374-1e969a9305ce.png)

Le accordion ne gère pas les `<f:facet name="actions">`. Pour produire un résultat similaire on utilise un `<f:facet name="title">` avec comme contenu le texte et un `<span class="ui-t-accordion-actions">`. Attention, on ne peut plus utiliser l'attribut title du `<p:tab>` si on utilise le facet title.

```
<p:tab id="tabX">   
   <f:facet name="title">
      <t:out value="#{​​​to.my.title}​​​​​​​​​​"/>
      <span class="ui-t-accordion-actions">
         <p:commandButton id="btnXxx" />
      </span>
   </f:facet>
   ..... contenu du panel .....
</p:tab>
```

