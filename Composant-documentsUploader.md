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