## Démarrer un développement

*   Choisir un développement dans la colonne TODO du board
*   Créer un développement dans l'ERP
    *   Indiquer le projet "Network"
    *   Indiquer la fonctionnalité si connue
    *   Indiquer le nom du développement (même titre que dans le board)
    *   Indiquer le nombre d'heure planifiées selon estimation personnelle (1 jour = 8 heures)
    *   Indiquer le développeur
    *   Indiquer le statut "En cours" (pour qu'il apparaisse dans les activités)
*   Noter le no de développement (ex DEV\_39328)
*   Dans le board
    *   S'attribuer le développement
    *   Le déplacer dans "En cours"
    *   Le tagger avec le no de dev
*   Si indiqué sur la carte, créer une branche

## Pendant un développement

*   Noter les heures sur le développement de l'ERP

## Vers la fin du développement

*   S'assurer que la DOD est respectée
*   S'assurer que les règles de qualité sont respectées
*   S'assurer que les critères d'acceptation du développements sont respectés
*   Déplacer le développement dans "En review"
*   Demander à un collègue d'effectuer une review du code
    *   Si la review est OK : déplacer dans "Fait"
    *   Si la review n'est pas OK : déplacer dans "En cours", corriger puis refaire une review
*   Pendant la review, commencer un nouveau développement sur une autre branche

## Une fois le développement terminé

*   Le chef de projet
    *   Valide le développement
    *   Merge la branche vers le HEAD
    *   Ferme le développement dans le board
*   Le développeur
    *   Change le statut du développement sur "Traité" dans l'ERP
    *   Choisit un autre développement ou continue celui qu'il a commencé