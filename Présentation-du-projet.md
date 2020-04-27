# Le projet 

Le projet était de créer un IDE pour python, flexible et adaptable avec des options de sécurités. Il devait être créé rapidement (2,5 jours).

## Utilisation

### Fichier

Ouvrez l'IDE et commencez à écrire votre code (dans un premier temps il est préférable d'écrire du python), vous devriez avoir une coloration syntaxique prévue pour python. Vous pouvez maintenant aller dans le menu "Fichier->Sauvegarder" ou "Fichier->Sauvegarder sous...", il est aussi possible d'utiliser les raccourcis clavier : "Ctrl-s" ou "Ctrl-Maj-s".

![Menu "fichier"](https://raw.githubusercontent.com/mauricelambert/SecurityEditor/master/Capture/MenuFichier.png)

Si vous tentez de fermer votre fichier sans l'enregistrer vous ne serez pas embêté par une fenêtre vous prévenant que vous n'avez pas enregistré votre fichier. Votre fichier sera sauvegardé automatiquement dans : _/chemin/de/SecurityEditor/files/Untitle"&lt;nombre&gt;".py_.

### Thèmes

Vous pouvez changer de thème si les couleurs ne vous conviennent pas en utilisant le menu "Themes".

![Thème clair](https://raw.githubusercontent.com/mauricelambert/SecurityEditor/master/Capture/ThemeClair.jpg)

### Encodings

Je vous laisse découvrir le menu "Encoding" où vous trouverez un lecteur hexadécimal en plus de la liste des encodings. 

### Compression

Utilisez le menu "Compression" pour : 
* Compresser votre fichier en format zip
* Décompresser un fichier zip ou tar (avec ou sans mot de passe) (les algorithmes de compressions supportés sont : gzip, bz2 et lzma)

### Cryptage

Si vous souhaitez crypter votre fichier il est fortement recommandé d'utiliser le menu : "Cryptage->Cryptage : fort" qui nécessite une clé de cryptage. Le cryptage faible est réservé aux documents non critiques que vous voudriez protéger rapidement mais faiblement (en effet sans SecurityEditor il est possible de décrypter les fichiers en quelques heures). Je rappelle que plus votre mot de passe sera fort plus le cryptage tiendra contre une attaque dite de "bruteforce".

### Checksums

Pour voir les checksums (empreintes de votre fichier) cliquez sur le menu "Checksums->Voir les checksums", ils s'afficheront dans la console. Vous remarquerez que vous pouvez sélectionner une zone puis cliquer sur ce même menu pour avoir les checksums de cette zone seulement (cf image ci-dessous). La partie "SELECT" correspond aux checksums de la partie du fichier sélectionnée (si vous avez sélectionné une partie du fichier seulement) et la partie "FILE" qui correspond aux checksums du fichier en entier (toujours présente).
Si vous souhaitez partager votre fichier vous pouvez générer le fichier d'empreinte, ce fichier sera créé dans le dossier _/dossier/de/votre/projet/"&lt;nom de votre projet&gt;"."&lt;extension&gt;".hash_.

![Checksums](https://raw.githubusercontent.com/mauricelambert/SecurityEditor/master/Capture/checksums.JPG)

### Script python

Si votre fichier a une extension en ".py" (donc un fichier python), vous pourrez compiler votre code afin de permettre une exécution plus rapide de votre script. Une fois compilé l’interpréteur ne re-compile pas votre projet et ne vérifie pas les erreurs de syntaxe (donc le script se lance plus rapidement), par contre votre script ne sera pas lisible facilement donc il sera plus compliqué de le modifier. Pour cette opération cliquez dans le menu : "Script Python->Compilation du fichier", si votre erreur comporte des erreurs de syntaxe vous les verrez apparaître dans la console.

![Compilation et erreurs](https://raw.githubusercontent.com/mauricelambert/SecurityEditor/master/Capture/Compilation.JPG)

Vous pourrez aussi créer des scripts en 1 ligne, cette fonctionnalité permet de lancer un script complet en une ligne de commande (par exemple lorsque vous n'avez pas les droits de créer un fichier sur un serveur linux vous pourrez lancer la ligne de commande suivante : **python3 -c """&lt;la ligne créée par l'application&gt;"""**). Vous trouverez cette ligne dans */dossier/de/votre/projet/"&lt;nom de votre projet&gt;"*_*oneline.py*.

### Execute

Vous pourrez exécuter vos script en appuyant sur F5 ou sur le menu "Execute". Il est important de bien configurer votre SecurityEditor pour utiliser cette fonctionnalité ([cf page de configuration](https://github.com/mauricelambert/SecurityEditor/wiki/Configuration)). Il est important de noter que votre sortie standard, entrée standard et sortie d'erreur ne peuvent pas être modifié (donc votre programme interagira avec vous depuis la console habituelle et non la console de SecurityEditor !).