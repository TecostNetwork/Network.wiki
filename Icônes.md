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

```java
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

## Ajouter une icône

Bonnes pratiques

Avant d'ajouter une icône, regarder s'il y en a une qui ne pourrait pas déjà convenir. Si une icône existe mais n'a pas un nom qui correspond à notre cas, on peut créer une nouvelle icône basée sur la même image. On distingue les icônes (image ayant une signification) de leur forme (ou image). Pour ceci, il est tout à fait convenable de créer des "alias" d'icônes. Par exemple, les icônes "left", "previous" sont deux icônes avec une signification différente, mais peuvent être représentées par la même image d'une flèche gauche. il faut raisonner de la manière suivante : 

*   Si on trouve une icône avec le même sens que ce dont on a besoin : utiliser celle-ci.
*   Sinon si on trouve une icône avec la même image mais un sens différent : faire une nouvelle déclaration avec la même image.
*   Sinon si on ne trouve rien : on peut ajouter une nouvelle icône.

Lorsqu'on ajoute une icône ou qu'on crée un alias, il faut faire attention au contexte.

*   Si l'icône est générique (ex : "edit", "left", "send", "error"...) on peut lui mettre le même nom.
*   Si l'icône est destinée à un objet spécifique (par exemple les status des demandes de prestations), il est préférable de les nommer selon ce contexte (ex : "healthRequestPending", "healthRequestAccepted"...).

Un bon exemple :+1:

Les 4 icônes suivantes ont toutes la même image, mais ont des sens différents.

<table><tbody><tr><td>Icons.disabled</td><td>Utilisée pour signifier qu'un élément est inactif</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096118-2edcca80-4603-11eb-9700-1853c62829bd.png"></figure></td></tr><tr><td>Icons.disable</td><td>Utilisée pour l'action de désactiver un élément</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096122-31d7bb00-4603-11eb-9007-d8064c0ff0ed.png"></figure></td></tr><tr><td>Icons.dataInvalid</td><td>Utilisée pour indiquer qu'une donnée est incorrecte</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096124-3308e800-4603-11eb-9df9-ccf91b0e74c1.png"></figure></td></tr><tr><td>Icons.dataIncomplete</td><td>Utilisée pour indiquer qu'une donnée n'est pas complète</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096125-33a17e80-4603-11eb-8d7e-dbfbe4850179.png"></figure></td></tr></tbody></table>

Une icône de croix "X" 

## Ajouter une icône FontAwesome

Les icônes proviennent en principe de FontAwesome. Pour ajouter une icône il suffit d'ajouter une nouvelle constante IconDeclaration dans Icons.java.