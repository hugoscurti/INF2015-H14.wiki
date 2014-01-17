### Objectifs
* Apprendre le fonctionnement de NetBeans
* Ajouter un .jar dans un projet Java

Nous allons utiliser NetBeans 7.1 au courant de la session. Cette séance vous permettra de vous familiariser avec NetBeans.

### Exercice 1 : Créer un projet Java
Nous créerons un simple projet "Hello World" avec NetBeans

* Tout d'abord, créez un nouveau projet Java nommé **HelloWorld**. 
* Assurez-vous de cocher l'option qui génère automatiquement le _Main_ (L'option **Create Main Class**).
* Modifiez le code généré pour que celui-ci affiche "Hello World!" à la console
    * Compilez et exécuter l'application.
    * Vérifiez que l'application affiche bien "Hello World!" à la sortie.

### Exercice 2 : Ouvrir un projet Java existant
Lorsqu'on a plusieurs projets NetBeans, on ne veut pas nécessairement qu'ils soient tous ouverts simultanément.
* Tout d'abord, fermez le projet _HelloWorld_.
* Ensuite, réouvrez le projet que l'on vient de fermer.

### Exercice 3 : Ajouter une Classe au projet
* Ajoutez une classe _Fonctions_ à votre projet. Assurez-vous que la classe soit dans le même package que la classe _HelloWorld_.
* Ajoutez-y une fonction _afficherHelloWorld_ qui affichera un "Hello World!" à la sortie.
* Modifiez votre Main pour que celui-ci instancie un objet _Fonctions_ et appelle _afficherHelloWorld_.
* Compilez et testez que votre programme affiche toujours "Hello World!".

### Exercice 4 : Ajouter un JAR au projet
Tout au long de la session, vous allez devoir utiliser des librairies externes dans votre projet de session.
* Tout d'abord, assurez-vous que votre projet utilise la plateforme java **JDK 1.7**
    * Clique-droit sur votre projet -> _Properties_
    * Dans l'onglet _Libraries_, vérifiez que le champ **Java Platform** est défini à **JDK 1.7**
* Ensuite, récupérez le fichier JAR suivant : [Utilitaire.jar](http://accueil.labunix.uqam.ca/~ch891311/pages/INF2015/Utilitaire.jar)
* Ajoutez le fichier JAR aux librairies de votre programme.
    * Clique-droit sur le Dossier _Libraries_ -> _Add JAR/Folder..._
    * Ajoutez le fichier JAR téléchargé
* Modifiez votre code pour instancier un objet _Utilitaire_ et appeler la fonction _afficherQuelqueChose_.

### Exercice 5 : Passer des arguments au programme
* Modifiez votre projet pour lui passer des arguments en paramètre et les afficher à l'exécution.
    * Clique-droit sur le projet -> _Properties_
    * Dans l'onglet _Run_, entrez les arguments dans le champ _Arguments_
    * Pour ajouter plusieurs arguments, simplement les séparer d'un espace.
* Vérifiez que votre programme affiche bel et bien les arguments lors de l'exécution.
    * Les arguments sont stockés dans le tableau **args** passé en paramètre de la fonction _Main_

### Exercice 6 : Exécuter votre programme à la ligne de commande
Lorsque vous développez une projet Java, il est important d'être capable d'exécuter à la console le fichier JAR généré du projet.

Tout d'abord, assurez-vous que le JAR est généré lors de la compilation
* Cliquez droit sur votre projet -> Properties
* Dans la section "Build", cliquez sur la sous-section "Packaging"
* L'option "Build JAR after compiling" doit être cochée
* Il est préférable que l'option "Copy Dependent Librairies" soit également cochée. Cette option fait en sorte que NetBeans copie les libraires externes utilisées par votre projet dans un dossier **lib** au même emplacement du JAR qui est généré

Ensuite, compilez votre projet et lancez-le à la console
* Cliquez sur le bouton **Build Project** ou le bouton **Clean and Build Project**
* Dans la fenêtre **Output**, on peut voir que NetBeans a construit le JAR dans le dossier dist à la racine du projet
    * Building jar: ...\HelloWorld\dist\HelloWorld.jar
* Ouvrez une fenêtre console et exécuter l'application à l'aide de la commande java -jar "...\dist\HelloWorld.jar"
* Vous pouvez ajouter des arguments à la console en les ajoutant à la suite de la commande, séparé d'un espace.
* Ex: java -jar HelloWorld.jar premierArgument deuxiemeArgument

### Informations Supplémentaires
* Autres types de fichiers
* Debugging