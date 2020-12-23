## Pour les enums

Les Enums doivent implémenter l'interface `IRootTranslationOnly`. 

Ceci permet de générer une clé de traduction "root" avec la valeur d'enum, commune à toutes les pages où les valeurs seraient traduites. Par exemple `RequestStatusType.PENDING` génère la clé `"/RequestStatusType.PENDING"`. Si on ne l'utilise pas, on obtient des clés préfixées par le nom de la page où l'enum est utilisée, et il faut traduire à chaque fois pour toutes les pages possibles (et futures).

Dans un code java on peut utiliser : 

```java
Translator.$(myEnumValue)
Translator.$(RequestStatusType.PENDING)
myEnumValue.getTranslation()
RequestStatusType.PENDING.getTranslation()
```

Dans un code xhtml on peut utiliser : 

```html
<t:out value="#{request.status.translation}"/>
```

Dans un test unitaire, il faut utiliser les valeurs traduites lorsqu'on veut faire des comparaisons ou assertions. Il ne faut JAMAIS comparer une valeur d'enum avec un texte fabriqué. La raison est simple : le texte produit sur la page html est la valeur traduite de l'enum, qu'elle ait été traduite ou non en anglais (langue des tests). Il est donc beaucoup plus sûr et moins casse-tête de comparer la valeur traduite de l'enum avec le texte produit à l'écran.

```java
//Bons exemples
Assert.assertEquals(Translator.$(myExpectedEnumValue), getText("id:to:enum:text"));
Assert.assertEquals(myExpectedEnumValue.getTranslation(), getText("id:to:enum:text"));

//Mauvais exemples
Assert.assertEquals("RequestStatusType.PENDING", getText("id:to:enum:text"));
Assert.assertEquals("PENDING", getText("id:to:enum:text"));
Assert.assertEquals("En traitement", getText("id:to:enum:text"));
```