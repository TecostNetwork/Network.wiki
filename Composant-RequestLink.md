### **Composant Lien vers un bénéficiaire**

Le composant `<sipres:requestLink>` permet d'afficher les informations d'une demande ainsi qu'un lien pour l'ouverture de son contexte. Par défaut, le bouton ouvre simplement le contexte de la demande sans redirection ou contrôleur de retour.

### Attributs

<table><tbody><tr><td>id</td><td>&nbsp;</td><td>obligatoire</td></tr><tr><td>request</td><td>La demande dont on souhaite afficher les informations</td><td>obligatoire</td></tr><tr><td>openContext</td><td>Lien vers la méthode d'ouverture du contexte</td><td>défaut : loadContext(request)</td></tr></tbody></table>