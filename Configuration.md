# Configuration de SecurityEditor

Vous pouvez configurer votre application pour avoir des couleurs personnalisées, pour exécuter vos scripts correctement (bonne version du logiciel, bon argument etc...), pour changer les polices et la taille de l'écriture et pour avoir une coloration syntaxique personnalisée. Le fichier de configuration se trouve dans : _/chemin/de/SecurityEditor/config/config.json_ et vous noterez qu'il y a un fichier : _/chemin/de/SecurityEditor/config/config.json~_ (une sauvegarde) qui vous permettra de toujours avoir une configuration qui fonctionne (dans le cas où vous auriez mal configuré votre premier fichier de configuration et que votre SecurityEditor crash vous n'aurez qu'à copier puis renommer votre config.json~).

## Exécution

Je commence par l'exécution des scripts car cela est nécessaire pour le bon fonctionnement de SecurityEditor. Ouvrez votre fichier _/chemin/de/SecurityEditor/config/config.json_, à la ligne 22 (si vous n'avez pas modifié votre fichier) vous trouverez un objet "execution", vous pouvez écrire votre extension de fichier à exécuter pour configurer l'exécution de tous les fichiers pourtant cette même extension. La valeur que prendra cet élément sera une liste d'argument (le premier argument étant le logiciel qui lira votre script, la suite sera des éventuelles options). Par exemple : vous souhaitez exécuter votre fichier html avec Chrome sans options vous pourriez avoir une ligne comme celle-ci : `".html" : ["/chemin/de/chrome.exe"]`. Vous noterez qu'il est possible d'utiliser l'ouverture par défaut des fichiers (sous Windows) avec une liste ne contenant qu'une chaîne vide, vous pourrez faire de même sous linux en insérant le chemin de votre logiciel à la première ligne de votre script (`#!/usr/bin/env python`), cela donnerait une ligne dans le fichier de configuration comme celle-ci : `".html" : [""]`. Pensez à ajouter une virgule sur la ligne du dessus (ou sur cette ligne si vous ne l'avez pas insérée à la fin).

![Configuration d'exécution](https://raw.githubusercontent.com/mauricelambert/SecurityEditor/master/Capture/ConfigExecution.JPG)

## Thèmes

Il est possible de changer de thème, par défaut vous aurez un thème sombre mais il est possible d'activer le thème clair temporairement ([cf utilisation de SecurityEditor](https://github.com/mauricelambert/SecurityEditor/wiki/Pr%C3%A9sentation-du-projet)) ou grâce au fichier de configuration de l'activer par défaut. Pour cela il vous faudra modifier la ligne 3 de config.json (remplacez "Sombre" par "Clair"). Si vous souhaitez utiliser un thème personnel modifier la ligne 4 (remplacer `true` par `false`, attention ne mettez pas de guillemet à cet emplacement).

## Créer un thème

Je ne vais pas détailler chaque élément, vous pourrez tester vos configurations pour voir les résultats. Pour créer votre thème utilisez l'objet "color" de la ligne 15 à 20.

## Couleur de syntaxe

L'objet "syntax" de la ligne 28 à 143 vous permettra de modifier toute la syntaxe de vos fichiers mais dans un premier temps nous allons nous intéresser aux couleurs uniquement. L'objet "syntax" contient lui même plusieurs objets, le premier : "default", sera utilisé dans tous les fichiers donc les couleurs spécifiées dans les champs "COLOR" de chaque objet seront présents dans tous vos fichiers. Modifiez les noms de couleurs pour obtenir les couleurs souhaitées, voici la liste des couleurs ayant un nom : ![Couleurs Tkinter](https://raw.githubusercontent.com/mauricelambert/SecurityEditor/master/Capture/tkinter_color.png)

Il est aussi possible de créer des couleurs comme en HTML/CSS : `#RRGGBB` (par exemple `#FF0000` étant du rouge et `#FFFFFF` étant du blanc).

## Police, taille et style du texte

Vous pouvez changer la taille, la police et le style du texte de la même manière que pour la couleur seulement l'élément à modifier est une liste nommée "FONT". Par exemple si vous souhaitez une écriture en Candara de taille 12 et en gras utilisez : `"FONT" : ["Candara", 12, "bold"]`. La liste des polices disponibles est accessible avec le code suivant :
[Fonts de tkinter](https://github.com/mauricelambert/SecurityEditor/blob/master/Capture/fontTkinter1.py)

## Mot de syntaxe

Vous pouvez vous créer votre propre coloration syntaxique en utilisant l'objet "syntax" (vu au paragraphe précédent) mais cette fois vous devrez créer votre objet de toute pièce (ou modifier un objet existant si l'extension de votre fichier existe déjà) et pour cela nous allons faire un exemple : nous allons coloriser certains mots de politesse dans un fichier texte (".txt"). Commençons par créer un objet qui sera utilisé dans tous les fichiers avec l'extension ".txt" : ligne 142 ajouter une virgule après l'accolade ("}") ensuite sautez une ligne (c'est plus lisible mais pas obligatoire) et copiez/collez ce code : `".txt" : {
            "POLITESSE" : {
                "VALUES" : [
                    "bonjour", "merci"
                ],
                "COLOR" : "red",
                "FONT" : ["Candara", 12, "bold"]
            }
        }`, à chaque fois que vous écrirez "bonjour" ou "merci" dans un fichier texte il apparaîtra en rouge. Pour les personnes souhaitant une utilisation plus avancée de cette fonctionnalité il est important de préciser que chaque élément de la liste "VALUES" est une Expression Régulière (le module utilisé est le module "re" qui fait partie du package de python de base).

![Exemple](https://raw.githubusercontent.com/mauricelambert/SecurityEditor/master/Capture/syntax.JPG)