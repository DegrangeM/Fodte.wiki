Voici un petit tutoriel pour vous guider dans la réalisation pas à pas d'un document libreoffice contenant un formulaire. Vous trouverez des tutoriels plus complets sur internet mais ce tutoriel contient quelques spécificités liées à Fodte.

1. Créez un nouveau document libreoffice writer
1. Dans le menu `Formulaire`, sélectionnez `Zone de texte`.<br>
   _Remarque : si cet élément est grisé, activez le mode conception dans ce même menu._
1. Créez la zone de texte sur votre document. Il vous faudra pour cela maintenir le clic gauche, déplacer la souris, puis relâcher le clic gauche afin de créer un rectangle qui correspondra à la zone de votre champ.
1. Faites clic droit sur votre zone de texte, et choisissez `Propriété du contrôle`.
1. Dans la propriété `Nom`, indiquez ce sur quoi porte votre champs, par exemple `Ville de naissance` ou `Quelle est votre ville de naissance ?`. C'est ce texte qui servira de nom de colonne dans votre fichier tableur exporté.
1. Vous pouvez si vous le souhaitez modifier l'option `Type de texte` en `Multi-ligne` si vous souhaitez que l'on puisse saisir plusieurs lignes de texte.
1. Pour tester votre formulaire, vous devrez désactiver le mode conception en passant par le menu `Formulaire`.
1. Réactivez le mode conception, puis ajouter une `Zone de liste` via le menu `Formulaire`.<br>
   _Remarque : si une fenêtre s'ouvre juste après la création de la zone de liste, vous pouvez appuyer sur le bouton annuler_
1. Faites clic droit sur votre zone de liste, et choisissez `Propriété du contrôle`.
1. Remplissez la propriété `Nom`, par exemple `Classe`.
1. Chercher la propriété `Entrées de liste` et cliquer sur le bouton à droite avec un triangle noir pointé vers le bas.
1. Dans la zone de texte qui s'ouvre, indiquez ligne par ligne les valeurs sélectionnables
   ```
   201
   202
   203
   204
   ```
1. Validez avec le bouton Ok.
1. Vous pouvez si vous le souhaitez mettre l'option `Liste déroulante` à `Oui` ou bien activer l'option `Sélection multiple`.

### Liste des champs supportés

Voici la liste des champs supportés. La colonne titre correspond au contenu qui sera utilisé comme nom de colonne dans votre fichier tableur.

| Type&nbsp;de&nbsp;champ | Titre | Valeur | Remarque |
|-|-|-|-|
|Zone de texte|Propriété `Nom`|Valeur saisie par l'utilisateur||
|Case à cocher|Propriété `Étiquette` ou à défaut propriété `Nom`|`[x]` si cochée<br>`[_]` sinon|Si le statut triple est activé, la valeur `[?]` sera utilisée pour le statut non défini|
|Bouton radio|Propriété `Nom` ou à défaut propriété `Nom du groupe`|Propriété `Étiquette` de l'élément selectionné ou à défaut propriété `Nom`|Si `Valeur référentielle (activée)` (dans l'onglet Données) est rempli cette valeur sera utilisée à la place|
|Zone de liste|Propriété `Nom`|Valeur sélectionnée par l'utilisateur parmi `Entrées de liste`|Si `Contenu de liste` (dans l'onglet Données) est rempli, les valeurs associées seront utilisées à la place|

