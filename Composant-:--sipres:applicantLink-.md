**Composant Lien vers un bénéficiaire**

Le composant `<sipres:applicantLink>` permet d'afficher les informations d'un bénéficiaire ainsi qu'un lien pour l'ouverture de son contexte. Par défaut, le composant affiche l'icône d'ouverture du bénéficiaire ainsi que : nom prénom (date de naissance municipalité actuelle), sur une même ligne.

En fonction des besoins il existe plusieurs attributs :

*   **id** : obligatoire
*   **applicant** : Bénéficiaire dont l'on souhaite afficher les informations
*   **displayBirthDate** : Affichage de la date de naissance du bénéficiaire (défaut : true)
*   **displayDetails** : Affichage d'informations supplémentaire sur une colonne du bénéficiaire comme : nom, prénom, avs, date de naissance et municipalité actuelle.    (défaut : false)