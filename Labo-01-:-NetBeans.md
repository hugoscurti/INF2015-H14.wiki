Objectifs
* Apprendre le fonctionnement de NetBeans
* Ajouter un .jar dans un projet Java

Nous allons utiliser NetBeans 7.3 au courant de la session. Cette séance vous permettra de vous familiariser avec NetBeans.

### Exercice 1 : Créer un projet Java
Nous créerons un simple projet "Hello World" avec NetBeans

* Tout d'abord, créez un nouveau projet nommé "HelloWorld". Assurez-vous de cocher l'option qui génère automatiquement une classe contenant le Main.
* Modifiez le code généré pour que celui-ci affiche "Hello World!" à la console
    * Compilez votre code
    * Testez que votre application affiche bien "Hello World!" à la console

### Exercice 2 : Ouvrir un projet Java existant
Lorsqu'on a plusieurs projets NetBeans, on ne veut pas nécessairement qu'ils soient tous ouverts simultanément.
* Tout d'abord, fermez le projet en cours.
* Ensuite, réouvrez le projet que l'on vient de fermer

### Exercice 3 : Ajouter une Classe au projet
* Ajoutez une classe "Fonctions" à votre projet. Assurez-vous que la classe soit dans le même package que la classe "HelloWorld".
* Cette classe contiendra une fonction statique afficherHelloWorld qui affichera un "Hello World!" à la console.
* Modifiez votre Main pour que celui-ci fasse appel à la fonction afficherHelloWorld.
* Compilez et testez que votre programme affiche toujours "Hello World!".

### Exercice 4 : Ajouter un JAR au projet
* Tout d'abord, récupérez le fichier Jar suivant : [Utilitaire.jar](http://accueil.labunix.uqam.ca/~ch891311/pages/INF2015/Utilitaire.jar)
* Ajoutez le fichier Jar à la librairie de votre programme.
* Modifiez votre code pour appeler la fonction de la classe Utilitaire.

### Exercice 5 : Passer des arguments au programme
* Modifiez votre projet pour lui passer des arguments en paramètre.
* Vérifiez que votre programme reçoit bel et bien les paramètres lors de l'exécution.

### Exercice 6 : Manipuler un projet NetBeans
Par soucis de portabilité, il peut être pratique d'exporter un projet en dossier compressé et d'importer un projet dans NetBeans à partir d'un dossier compressé.

Dans l'ordre :
 
1. Exportez votre projet en format .zip
2. Supprimez votre projet et toutes ces sources (sauf le fichier zip, évidemment!)
3. Importez votre projet de nouveau à l'aide du fichier zip généré auparavant

### Informations Supplémentaires
* Autres types de fichiers
* Debugging
* Quelques raccourcis