Objectifs
* Manipuler Maven
* Convertir un projet existant en Maven
* Gérer les dépendances Maven 

### Introduction à Maven
Maven est un outil de construction automatisée et de gestion de dépendances.
Maven peut être utilisé à la ligne de commande. Lorsqu'on manipule un projet Maven dans NetBeans, ce dernier nous fait abstraction des commandes Maven. Nous allons utiliser NetBeans pour commencer.

Maven fonctionne avec des _Goals_. Les goals sont des sortes de commandes qui sont exécutées par Maven. Il y a une panoplie de _Goals_ et l'on peu même en créer nous-même. Ceux qui nous intéresseront le plus sont les suivants :
* clean
* validate
* compile
* package
* test

Lorsque vous utilisez un projet maven dans NetBeans, NetBeans appelle les _goals_ Maven lorsqu'on exécute des tâches de base sur un projet (build, clean, clean and build, run, test, ...)
    
### Exercice 1 : Créer un exemple de projet Maven
Pour débuter, nous allons créer un exemple de projet Maven. Ceci nous permettra de voir la structure d'un projet Maven et de comprendre comment travailler avec un projet Maven.

* File -> New Project...
* Selectionez dans la catégorie __Maven__ le type __Java Application__
* Spécifiez un nom de projet (par exemple, _labomaven_)
* Spécifiez un Group Id (par exemple, _ca.uqam.inf2015_

Lors de la création du projet, vous verrez que NetBeans appelle des goals maven pour générer la création du projet.
La hiérarchie de votre application devrait ressembler à ceci : 

    labomaven
    |-- pom.xml
    `-- src
        |-- main
        |   `-- java
        |       `-- ca
        |           `-- uqam
        |               `-- inf2015
        |                   `--labomaven
        |                       `-- App.java
        `-- test
            `-- java
                `-- ca
                    `-- uqam
                        `-- inf2015
                            `--labomaven
                                `-- App.java

    
### Convertir un projet NetBeans existant en Maven
Pour votre projet de session, vous devez utiliser netbeans. Nous verrons alors comment convertir un projet existant en projet Maven.

1. Faire un _clean_ du projet
Les dossiers générés par NetBeans lorsqu'on build ne seront plus utiles lorsque l'on aura converti notre projet en un projet Maven.

2. Supprimer ou déplacer les fichiers de configuration NetBeans
Vous pouvez mettre les fichiers et dossiers suivants dans un dossier de backup(par exemple, dans un dossier nommé "backup") :
    * nbproject/
    * build.xml
    * manifest.mf

3. Création du fichier pom.xml
À la racine de votre projet, créez un fichier __pom.xml__. Vous pouvez aussi copier un fichier pom existant (par exemple, celui du projet Maven que nous avons créé ci-haut). Votre fichier pom.xml doit avoir au moins cette structure : 

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.macompagnie.application</groupId>
  <artifactId>mon-application</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>
  <name>Mon nom d'application</name>
  <url>http://maven.apache.org</url>
</project>
```
    * N'oubliez-pas de changer les valeurs du pom.xml pour ceux qui correspondent à votre projet, notamment les attributs groupId, artifact et name.

4. Spécifier à Maven le répertoire source et le répertoire de tests
2 options s'offrent à vous : 
    * Option 1: Garder votre hiérarchie actuelle de fichiers et spécifier explicitement les deux répertoires dans le pom.xml
        Vous devez ajouter les lignes suivantes dans le pom.xml : 
        ```xml
        <build>
          <sourceDirectory>src</sourceDirectory>
          <testSourceDirectory>test</testSourceDirectory>
        </build>
        ```
        * Je vous conseille moins d'y aller de cette façon car la structure recommandée d'un projet Maven ne sera probablement pas respecté.
        
    * Option 2: Utiliser la hiérarchie maven par défaut
    Si votre groupId est com.macompagnie.application, vos répertoires devront être organisés de cette façon : 
    
    ```
    <DOSSIER RACINE DU PROJET>
    |-- pom.xml
    `-- src
        |-- main
        |   `-- java
        |       `-- com
        |           `-- macompagnie
        |               `-- application
        |                   `-- App.java
        `-- test
            `-- java
                `-- com
                    `-- macompagnie
                        `-- application
                            `-- App.java
    ```

      * Vous allez devoir également changer dans vos classes le package dans lequel la classe se trouve.
        * Ex: `package exercices;` deviendra `package com.macompagnie.application.exercices;`
  

### Ajouter une dépendance : junit 4
  
Comme vous utilisez junit pour effectuer vos tests, vous devez ajouter cette dépendance au __pom.xml__
Il est facile d'ajouter des dépendances Maven dans NetBeans car celui-ci nous permet de chercher une dépendance à travers le répertoire local(sur votre poste) et le repertoire central de Maven.

1. Ouvrez le fichier _pom.xml_
2. Cliquez-droit -> Insert Code... -> Dependecy
3. Dans le champs query, cherchez la dépendance junit
4. Éclatez le résultat "junit : junit" et sélectionnez la version 4
5. Changer la valeur de __Scope__ pour __test__

Essayez de rouler vos tests pour vérifier que ça fonctionne bien.

### Ajouter une dépendance : json-lib

Si vous utilisez la librairie __json-lib__ pour la manipulation des objets JSON, sachez que ce projet existe en tant que dépendance sur Maven!

* Allez-y de la même façon que pour junit,  mais ne changer pas le scope.
* Sélectionnez la version 2.4 (jdk15)
* Assurez-vous que le champs __Classifier__ contient __jdk15__.
* Compilez et vérifiez que vous avez accès aux classes contenu dans json-lib
