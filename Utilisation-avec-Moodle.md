## Utilisation avec Moodle grâce à l'activité Devoir

### Mise en place de l'activité
1. Créer une activité Devoir
1. Glisser votre sujet odt dans la section `Fichiers supplémentaires`
1. Configurer l'activité ainsi :
   - `Type de remise` Remise de fichier
   - `Nombre maximum de fichiers à remettre` 1
   - `Types de fichiers acceptés`  .odt

### Récupération des fichiers
1. Cliquer sur le bouton `Consulter tous les travaux remis`
1. Vérifier que la case `Télécharger les travaux remis dans des dossiers` soit décochée dans la section Options.
1. Dans le menu déroulant `Action d'évaluation`, choisir `Télécharger tous les travaux remis`

### Utilisation de Fodte
1. Glisser déposer le fichier zip obtenu sur Fodte<br>
   _Remarque : si votre fichier zip est trop lourd, il peut être utile de d'abord le décompresser, puis de glisser-déposer les fichiers odt obtenus_
1. Télécharger le fichier tableur obtenu

## Intégration de l'application comme bloc HTML

Pour plus de simplicité, vous pouvez intégrer Fodte dans moodle sous la forme d'un bloc html :

1. Sur la page de votre cours, activez le mode édition
1. Appuyez sur le bouton `Ajouter un bloc` et choisissez HTML
1. Appuyez sur l'engrenage a côté du bloc apparu et choisissez `Configurer le bloc`
1. Activez le mode HTML dans la zone de texte `Contenu` (généralement il faut appuyer sur le bouton `↴` puis sur le bouton `</>`.
1. Copiez/collez le code ci-dessous : 
   ```html
   <iframe src="https://degrangem.github.io/Fodte/" width="100%"></iframe>
   ```
1. Enregistrez, puis cliquez à nouveau sur l'engrenage et choissez `Permissions`
1. Réglez la permission voir le bloc de sorte que seuls les enseignants puissent voir le bloc, puis sauvegardez et désactivez le mode édition.

L'application Fodte est désormais disponible directement sur votre cours moodle !

<img src="https://user-images.githubusercontent.com/53106394/114239236-1a3ffa80-9986-11eb-95c9-44a75e374b98.png" width="500" />


