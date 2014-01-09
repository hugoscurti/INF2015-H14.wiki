Objectifs
* Apprendre le fonctionnement de NetBeans
* Ajouter un .jar dans un projet Java

Nous allons utiliser NetBeans 7.3 au courant de la session. Cette séance vous permettra de vous familiariser avec NetBeans.

### Exercice 1 : Créer un projet Java
Nous créerons un simple "Hello World" avec NetBeans

* Tout d'abord, créez un nouveau projet avec NetBeans
    * "File" -> "New Project..."
    * Sélectionnez "Java Application", puis cliquez sur "Next"
    * Assurez-vous que la case "Create Main Class" soit sélectionné
    * Cliquez sur "Finish"
* Modifiez le code généré pour que celui-ci affiche "Hello World!" à la console
    * Testez votre code

### Exercice 2 : Ouvrir un projet Java existant
Lorsqu'on a plusieurs projets NetBeans, on ne veut pas nécessairement qu'ils soient tous ouverts simultanément.
* Tout d'abord, fermez le projet en cours ("File" -> "Close Project (NomProjet)")
* "File" -> "Open Project...
* le projet que l'on vient de fermer

### Exercice 3 : Ajouter une classe au projet
* "File" -> "New File..."
* Sélectionnez le type "Java Class"
* Vous pouvez le mettre dans le même package que la classe précédente. Cependant, il peut être utile de séparer votre projet en plusieurs package. Dans le cas échéant, il suffit d'entrer le nom du package désiré dans le champ "Package". Le package sera créé s'il n'existe pas déjà.


### Exercice 4 : Ajouter un JAR au projet
Tout d'abord, récupérez le fichier Jar suivant : [Utilitaire.jar](http://accueil.labunix.uqam.ca/~ch891311/pages/INF2015/Utilitaire.jar)

### Exercice 5 : Manipuler un projet NetBeans

### Exercice 6 : Passer des arguments au programme
* "File" -> "Project Properties(NomProjet)..." (ou clique-droit sur le projet -> "Properties")
* Dans la section "Run" , On met les arguments dans le champ "Arguments". On sépare les arguments d'un espace.
* Les arguments se trouvent à l'exécution dans le tableau Args passé en paramètre de la fonction "Main".

### Informations Supplémentaires
* Clean
* Build
* Exécuter un jar à la console
* Quelques raccourcis