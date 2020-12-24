Avant de commencer, il faut savoir que les icônes ont un sens et une forme. Lorsqu'on utilise une icône, il ne faut pas juste prendre celle qui a la bonne image, mais également le bon nom. Un logiciel évolue au fil du temps et nous devrons tôt ou tard changer les icônes. Il est donc important qu'elles soient nommées correctement. Si une image correspond à votre besoin mais que le nom n'a rien à voir, il est préférable de créer une nouvelle icône avec la même image par exemple (voir la section "Ajouter une icône" plus bas.

Pour l'usage et la création d'icônes, on devrait toujours pouvoir : 

*   Changer une image sans devoir renommer l'icône.
*   Changer une image sans devoir vérifier partout où elle s'affiche si on veut bien ce changement.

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

Bons exemples : :+1:

Les 4 premières icônes ont toutes la même image, mais ont des sens différents. La dernière a un sens et une image différentes : 

<table><tbody><tr><td>Icons.disabled</td><td>Utilisée pour signifier qu'un élément est inactif</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096118-2edcca80-4603-11eb-9700-1853c62829bd.png"></figure></td></tr><tr><td>Icons.disable</td><td>Utilisée pour l'action de désactiver un élément</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096122-31d7bb00-4603-11eb-9007-d8064c0ff0ed.png"></figure></td></tr><tr><td>Icons.dataInvalid</td><td>Utilisée pour indiquer qu'une donnée est incorrecte</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096124-3308e800-4603-11eb-9df9-ccf91b0e74c1.png"></figure></td></tr><tr><td>Icons.dataIncomplete</td><td>Utilisée pour indiquer qu'une donnée n'est pas complète</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096125-33a17e80-4603-11eb-8d7e-dbfbe4850179.png"></figure></td></tr><tr><td>Icons.warning</td><td>Utilisée pour indiquer à l'utilisateur qu'il doit faire attention à quelque chose</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096362-f689bc00-4603-11eb-8c37-39f435bfc3a7.png"></figure></td></tr></tbody></table>

Si plus tard on a besoin de changer les images de certaines icônes, on peut le faire sans problème. Les images changent mais le sens reste le même : 

<table><tbody><tr><td>Icons.disabled</td><td>Utilisée pour signifier qu'un élément est inactif</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096118-2edcca80-4603-11eb-9700-1853c62829bd.png"></figure></td></tr><tr><td>Icons.disable</td><td>Utilisée pour l'action de désactiver un élément</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096122-31d7bb00-4603-11eb-9007-d8064c0ff0ed.png"></figure></td></tr><tr><td>Icons.dataInvalid</td><td>Utilisée pour indiquer qu'une donnée est incorrecte</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096289-c17d6980-4603-11eb-88d0-332906c19da5.png"></figure></td></tr><tr><td>Icons.dataIncomplete</td><td>Utilisée pour indiquer qu'une donnée n'est pas complète</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096315-e1149200-4603-11eb-9224-63886bb44e57.png"></figure></td></tr><tr><td>Icons.warning</td><td>Utilisée pour indiquer à l'utilisateur qu'il doit faire attention à quelque chose</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096362-f689bc00-4603-11eb-8c37-39f435bfc3a7.png"></figure></td></tr></tbody></table>

Mauvais exemples : :-1:

<table><tbody><tr><td>Icons.warning</td><td>Utilisée pour indiquer qu'une donnée n'est pas complète. En effet warning est un terme trop générique, ce qui laisserait quelqu'un d'autre l'utiliser dans un autre contexte. Quand on voudra changer cette icône, on risque d'avoir des surprises.</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096315-e1149200-4603-11eb-9224-63886bb44e57.png"></figure></td></tr><tr><td>Icons.crossCircle</td><td>Utilisée on ne sait pas trop pourquoi... ici l'icône ne donne aucune information sur son sens, mais uniquement sur sa forme. On devrait normalement pouvoir changer l'image sans changer le nom, ce qui n'est clairement pas le cas ici. Dans le cas où il s'agit de dire qu'une donnée est invalide, il est préférable d'utiliser un nom tel que "dataInvalid".&nbsp;</td><td><figure class="image"><img src="https://user-images.githubusercontent.com/74962829/103096122-31d7bb00-4603-11eb-9007-d8064c0ff0ed.png"></figure></td></tr></tbody></table>

## Ajouter une icône FontAwesome

Les icônes proviennent en principe de FontAwesome. 

*   Chercher une image qui convient sur [https://fontawesome.com/icons?d=gallery](https://fontawesome.com/icons?d=gallery)
*   Noter le nom, ex : "fa-pencil"
*   Dans Icons.java, ajouter une nouvelle constante IconDeclaration avec le nom de l'icône.
    *   on indique également le groupe auquel elle fait partie, ce qui permet de les grouper dans la liste des icônes.
    *   on indique également le style (light, solid...) mais il convient d'utiliser toujours le même pour plus d'homogénéité. On peut varier le style si une icône représente par exemple un disque plein en solid et un cercle vide en light.
    *   on peut indiquer une couleur, par contre il ne faut le faire "parce qu'on trouve plus joli", et il faut savoir que les icônes sont colorées automatiquement lorsqu'elles se trouvent dans un bouton. On peut colorer une icône si elle représente un statut et que la couleur apporte du sens (ex : rouge pour erreur, orange pour warning, rouge pour refusé, orange pour accepté...)

```java
public final static IconDeclaration edit = new IconDeclaration(GENERIC, FA_LIGHT, "fa-edit");
public final static IconDeclaration enable = new IconDeclaration(GENERIC, FA_LIGHT, "fa-check-circle");
```

## Ajouter une icône Non-FontAwesome

Lorsque aucune icône ne convient sur FontAwesome (mais vraiment vraiment), il est possible de builder un fichier de fonts similaire à ceux de FontAwesome à partir d'images SVG.

*   Se rendre sur IcoMoon et se connecter avec le compte commun : [https://icomoon.io/app/](https://icomoon.io/app/)
*   Importer des SVG dans l'un des Set.
    *   Attention à ne pas supprimer ou désélectionner des icônes existantes !
    *   Attention à ne pas changer les glyphes (codes) des icônes existantes !
    *   Le SVG doit être en noir et blanc et ne comporter qu'un seul path. Il ne doit donc pas être trop sophistiqué, mais c'est ce qu'on veut pour une icône.
    *   Il faut aussi respecter le style graphique de l'application.
*   Générer le font, ce qui donnera un fichier ZIP.
*   Depuis ce ZIP : 
    *   Copier les fichiers fonts (icomoon.eot/ttf/woff/svg) dans `/ch.tecost.sipres.web/src/META-INF/resources/font`
    *   Ouvrir le fichier style.css et récupérer toutes les lignes à partir de la première déclaration d'icône (première règle .fa-quelquechose)
    *   Coller les lignes dans le fichier `/ch.tecost.sipres.web/WebContent/resources/sass/custom-theme/_fontawesome_custom_icons.scss` juste après la mention `//Add icon glyphs here`. Il est préférable d'écraser les icônes déjà déclarées car normalement elles sont présentes dans ce que vous allez coller.
    *   Lancer la compilation SCSS.
    *   Ajouter les déclarations dans Icons.java en utilisant le style `FA_CUSTOM` et en référençant les icônes par leur nom comme pour fontAwesome.