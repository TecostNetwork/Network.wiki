## Liste des icônes disponibles

La liste de toutes les icônes du système se trouve dans la fonctionnalité "**Liste des icônes**" (ViewAllIcons.xhtml) de la catégorie "Développeur".

On peut cliquer sur chaque icône pour ouvrir un détail montrant celle-ci dans différents usages (colorée, bouton, bouton désactivé, taille x4...)

![](https://user-images.githubusercontent.com/74962829/103093369-6abf6200-45fa-11eb-91c1-19af6b6dae3e.png)

Les icônes sont toutes déclarées dans le fichier `Icons.java` sous la forme de constantes du type `IconDeclaration`. Le nom de la constante définit le nom de l'icône.

```java
public final static IconDeclaration userinfoactionsBell = new IconDeclaration(GENERIC, FA_LIGHT, "fa-bell");
public final static IconDeclaration userinfoactionsHelp = new IconDeclaration(GENERIC, FA_LIGHT, "fa-question");
public final static IconDeclaration userinfoactionsKey = new IconDeclaration(GENERIC, FA_LIGHT, "fa-key");
public final static IconDeclaration userinfoactionsLogoutColor = new IconDeclaration(GENERIC, FA_LIGHT, "fa-sign-out");
```

## Dans les .xhtml

Pour accéder à une icône depuis une page xhtml, il y a plusieurs possibilités dépendant du cas : 

*   Si on souhaite accéder à une icône spécifique `${icons.myIconName}`
*   Si le contrôleur ou un bean nous fournit l'icône via un getter `${myEntity.status.icon}`

On utilise ces icônes sur les attributs icon des différents composants : 

```html
<t:icon id="myStaticIcon" icon="${icons.warning}"/>
<p:commandButton id="myButton" icon="${icons.edit}"/>
<t:icon id="myDynamicIcon" icon="${myEntity.status.icon}"/>
<t:icon id="myDynamicIcon" icon="${myController.myIcon}"/>
```

## Dans les .java

Les expressions vues ci-dessus référencent directement un `IconDeclaration`. La valeur produite par l'expression sera automatiquement récupérée via `IconDeclaration.toString()`. Les contrôleurs ou autres beans peuvent donc directement retourner l'icône.

```java
public class MyController extends Controller {
   public IconDeclaration getMyIcon() {
      if (somethingIsTrue) {
        return Icons.warning;
      } else {
        return Icons.error;
      }
   }
}
```

Pour une énumération ayant des icônes associées aux différentes valeurs, il faut implémenter l'interface `IHasImage` et renseigner les icônes de chaque valeur : 

```
public enum RequestStatusType implements IHasImage, IRootTranslationOnly {
   PENDING(Icons.requestStatusPending),
   ACCEPTED(Icons.requestStatusAccepted),
   REJECTED(Icons.requestStatusRejected);
   
   private IconDeclaration icon;
   
   private RequestStatusType(IconDeclaration icon) {
      this.icon = icon;
   }
   
   @Override
   public IconDeclaration getIcon() {
      return icon;
   }
}
```