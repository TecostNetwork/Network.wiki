Pour ajouter une nouvelle liste dans l'écran des listes configurables : 

*   Créer une nouvelle entité qui possède un champs sortkey et implémente l' interface IConfigurableItem.  Si c'est une liste hiérarchisée, implémenter aussi les interfaces IHasParent (pour l'entité enfant) et IHasChildren (pour l'entité parent).
*   Ajouter l'entité à l’énumération ConfigurableListType en utilisant le constructeur adéquat suivant le type de liste (simple ou hiérarchisée).