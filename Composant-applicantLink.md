### **Composant Lien vers un bénéficiaire**

Le composant `<sipres:applicantLink>` permet d'afficher les informations d'un bénéficiaire ainsi qu'un lien pour l'ouverture de son contexte. Par défaut, le composant affiche l'icône d'ouverture du bénéficiaire ainsi que : nom prénom (date de naissance municipalité actuelle), sur une même ligne.

### Attributs

<table><tbody><tr><td>id</td><td>&nbsp;</td><td>obligatoire</td></tr><tr><td>applicant</td><td>Bénéficiaire dont on souhaite afficher les informations</td><td>obligatoire</td></tr><tr><td>displayBirthDate</td><td>Affichage de la date de naissance du bénéficiaire</td><td>défaut : true</td></tr><tr><td>displayDetails</td><td>Affichage d'informations supplémentaire sur une colonne du bénéficiaire comme :&nbsp;<br>nom, prénom, avs, date de naissance et municipalité actuelle</td><td>défaut : false</td></tr></tbody></table>