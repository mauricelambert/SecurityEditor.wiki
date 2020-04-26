# Le projet 

Le projet était de créer un IDE pour python, flexible et adaptable avec des options de sécurités. Il devait être créé rapidement (2,5 jours).

## Utilisation

### Fichier

Ouvrez l'IDE et commencez à écrire votre code (dans un premier temps il est préférable d'écrire du python), vous devriez avoir une coloration syntaxique prévue pour python. Vous pouvez maintenant aller dans le menu "Fichier->Sauvegarder" ou "Fichier->Sauvegarder sous...", il est aussi possible d'utiliser les raccourcis clavier : "Ctrl-s" ou "Ctrl-Maj-s".

![Menu "fichier"](https://raw.githubusercontent.com/mauricelambert/SecurityEditor/master/Capture/MenuFichier.png)

### Thèmes

Si vous tentez de fermer votre fichier sans l'enregistrer vous ne serez pas embêté par une fenêtre vous prévenant que vous n'avez pas enregistré votre fichier. Votre fichier sera sauvegardé automatiquement dans : /chemin/de/SecurityEditor/files/Untitle<nombre>.py. Vous pouvez changer de thème si les couleurs ne vous conviennent pas en utilisant le menu "Themes".

![Thème clair](https://raw.githubusercontent.com/mauricelambert/SecurityEditor/master/Capture/ThemeClair.jpg)

### Encodings

Je vous laisse découvrir le menu "Encoding" où vous trouverez un lecteur hexadécimal en plus de la liste des encodings. 

### Compression

Utilisez le menu "Compression" pour : 
* Compresser votre fichier en format zip
* Décompresser un fichier zip ou tar (avec ou sans mot de passe) (les algorithmes de compressions supportés sont : gzip, bz2 et lzma)

### Cryptage

Si vous souhaitez crypter votre fichier il est fortement recommandé d'utiliser le menu : "Cryptage->Cryptage : fort" qui nécessite une clés de cryptage. Le cryptage faible et réservé aux documents non critique que vous voudriez protéger rapidement mais faiblement (en effet sans SecurityEditor il est possible de décrypter les fichiers en quelques heures). Je rappel que plus votre mot de passe sera fort plus le cryptage tiendra contre une attaque dite de "bruteforce".

### Checksums

![Checksums](https://raw.githubusercontent.com/mauricelambert/SecurityEditor/master/Capture/checksums.JPG)

