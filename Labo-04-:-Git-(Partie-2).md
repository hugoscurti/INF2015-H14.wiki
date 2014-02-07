Objectifs
* Manipuler les commandes principales de Git à la console
* Manipuler un dépôt distant sur GitHub

Ressources utiles
* [Commandes de bases dans Git Bash](http://www.codeproject.com/Articles/457305/Basic-Git-Command-Line-Reference-for-Windows-Users)

Ce laboratoire est une introduction à l'utilisation de git à la console. Nous effectuerons semblablement les mêmes manipulations qu'au laboratoire précédent, mais à l'aide de _git-bash_.

### Préalables

Normalement, vu que c'est une nécéssité pour le projet de session, 
vous devriez avoir un compte sur GitHub. Si ce n'est toujours pas le cas, créez-vous en un tout de suite!

### Configuration de git sur votre ordinateur

Si ce n'est pas déjà fait, vous devez entrer les informations de configuration nécessaires pour git.

* Ouvrez le programme _git-bash_
* Entrez les commandes suivantes : 
```bash
$ git config --global user.name "Votre Nom"
$ git config --global user.email "votreadresse@courriel.com"
```

Par la suite, vous pouvez afficher vos configurations à l'aide de la commande `git config --list`.


### Utilisation d'une console bash

Pour ceux qui n'ont jamais utilisé une console bash, voici quelques informations utiles en ce qui concerne la navigation à travers une console bash : 
* `cd <repertoire>` : se déplacer dans le répertoire sélectionné
    * Ex: `cd ..` : se déplacer vers le dossier parent
* `ls` : lister les fichiers et dossiers du répertoire courant
    * `ls -l` : lister avec détails les fichiers et dossiers du répertoire courant
    * on peut spécifier un dossier dans lequel on veut lister les fichiers et dossiers après les options
      ex: `ls -l <repertoire>`
* `touch <nom fichier>` : créer un fichier vide avec le nom spécifié
* `mkdir <nom répertoire>` : créer un répertoire vide
* `rm <nom fichier>` : supprimer un fichier
* `rmdir <nom répertoire>` : supprimer un répertoire
* lorsque vous entrez un chemin, vous pouvez autocomplété la partie de chemin que vous rentrez avec _tab_.


***
### Exercice 1 : Initialiser un dépôt local
Tout d'abord, nous allons initialiser un dépôt Git local.

* Dans git bash, placez-vous sur le répertoire de votre projet
* Entrez la commande `git init`
    * Le message "Initialized empty Git repository in C:/votre/repertoire/.git/" apparaîtra.
* Encore une fois, on voudrait exclure au moins certain dossiers et fichiers avant de faire un commit sur le dépôt.
    * Pour créer un fichier .gitignore à la racine de votre projet, entrez la commande `touch .gitignore`
    * Ensuite, vous pouvez modifiez à la main le fichier .gitignore pour y ajouter les dossiers et fichiers à ignorer.
    * Voici un exemple de lignes à mettre dans le .gitignore:
        * build/
        * dist/
        * nbproject/private/
        * nbproject/build-impl.xml
        * nbproject/genfiles.properties
    * Nous commiterons le fichier _.gitignore_, pour que tous les collaborateurs qui travailleront sur le dépôt ignorent également par défaut les mêmes fichiers.
    
### Exercice 2 : Ajouter des fichiers à l'index.
Lorsqu'on travaille avec _git-bash_, il faut ajouter à l'index les fichiers que l'on veut "commiter" avant de pouvoir faire un commit.
    
* Tout d'abord, `git status` vous permet de visualiser les fichiers modifiés depuis le dernier commit, les fichiers ignorés et les fichiers ajoutés à l'index.
* `git add <nom fichier>` ou `git add <nom répertoire>` pour ajouter des fichiers à l'index.
* Quelques exemples :
    * `git add HelloWorld.java` ajoutera le fichier HelloWorld.java à l'index;
    * `git add *.java` ajoutera tous les fichiers terminants par .java à l'index;
    * `git add src` ajoutera tous les fichiers du répertoire 'src'.

### Exercice 3 : Désindexer ("Unstager") un fichier ajouté à l'index
Il se peut que l'on veuille enlever un ou plusieurs fichiers de l'index pour ne pas les inclure dans le prochain commit.
    
* Créez quelques fichiers et ajoutez-les à l'index
```bash
$ touch fichier1.txt
$ touch fichier2.txt
$ git add *.txt
```
* On peut vérifier que les fichiers sont ajoutés à l'index avec `git status`

* Ensuite, on enlève ces fichiers de l'index
    * `git reset HEAD fichier1.txt fichier2.txt`
    * On pourrait aussi faire `git reset HEAD *.txt`
   
### Exercice 4 : Commiter des changements
Ayant ajouté des fichiers à l'index, il nous reste donc à commiter ces fichiers.

* `commit -m "Un message significatif pour ce commit"`
    * L'option -m permet  d'ajouter le message à même la ligne de commande.
* `git log -1` pour vérifier que votre commit a bel et bien été effectué.
        
### Exercice 5 : Modifier le dernier commit
Si nous avons fait une erreur sur notre dernier commit, nous pouvons toujours le modifier en corrigeant l'erreur. Par exemple, je veux modifier l'affichage de "Hello Git" pour "Hello GitHub!".

* On effectue le changement sur le fichier
* `git add monfichier.java`
* `git commit --amend`
* La commande vous enverra sur l'édition du message de commit avec _Vim_.
    * **:q** pour quitter sans rien modifier
    * **i** pour entrez en "mode insertion" et modifier le message
    * **_Esc_** pour sortir du "mode insertion"
    * **:x** pour sauvegarder et quitter


### Exercice 6 : Annuler des modifications
Lorsqu'on modifie un fichier sur notre _Working tree_, on peut vouloir revenir à la dernière version que nous avons mise sur le dépôt.

* Tout d'abord, faites des modifications sur un fichier
* Annuler ces modifications avec `git checkout -- monfichier.java`
* Cela remettra la version de ce fichier qui se trouvait sur le dernier commit.

***
## Travailler avec un dépôt distant

### Exercice 7 : Créer un dépot public sur GitHub

Comme nous l'avons fait au laboratoire passé, nous nous créerons un dépôt public pour cette démonstration.
* Encore une fois, assurez-vous de **ne pas cocher** la case _Initialize this repository with a README_.
  Si l'on coche cette case, nous ne pouvons initialiser le dépôt localement.
* Prenez en note l'url (version _HTTPS_) de votre dépôt distant.


### Exercice 8 : Faire un push sur GitHub

Poussez vos commits sur le dépôt distant. 

* Tout d'abord, il faut spécifier un dépôt distant sur lequel nous allons effectuer les _push_ et les _pull_.
    * `git remote add origin https://github.com/nom_utilisateur/nom_depot.git`
        * _origin_ est le nom que l'on utilisera pour référencé au dépôt distant
        * Par défaut, on utilise _origin_, mais vous pouvez spécifiez n'importe quel autre nom.

* Ensuite, on effectue un push sur le dépôt
    * `git push <depot_distant> <branche>`
        * depot_distant : l'alias que vous utilisez pour référencer le dépôt distant.
            * vous pouvez voir les dépôts distants que vous avez configuré sur le répertoire courant avec la commande `git remote`
        * branche : si vous avez une seule branche, normalement, c'est _master_.
            * Vous pouvez voir les branches grâce à la commande `git branch`
    * Si, par exemple, le nom que vous avez spécifié pour le remote est _origin_, la commande sera `git push origin master`.

***
## Manipulations d'un dépôt par plusieurs personnes

Nous allons effectuez cette partie du laboratoire en équipe de deux (ou trois).
Il faut tout d'abord ajouter votre coéquipier dans la liste des collaborateurs

* Sur la page du dépôt sur GitHub, cliquez sur l'option _Settings_.
* Dans l'onglet _Collaborators_, ajouter votre coéquipier comme collaborateur.

Le principe de **répertoires décentralisés** de GitHub fait en sorte que chaque collaborateur a un dépôt local sur son poste, en plus d'être lié au dépôt distant.

### Exercice 9 : Clôner un dépôt
On veux, à priori, clôner le dépôt de notre coéquipier sur notre poste pour ensuite travailler sur ce dépôt.
```bash
$ cd mon/repertoire/de_travail/
$ git clone "https://github.com/nom_utilisateur/nom_depot.git" repertoire_depot
```
Si l'on ne spécifie pas un répertoire pour le dépôt à la fin de la commande _git clone_, celle-ci clônera le dépôt dans un sous-dossier de notre répertoire courant.

### Exercice 10 : Modifier des fichiers de ce dépôt et faire un commit

En tant que collaborateur, on veut maintenant apporter des changements au projet.

* Modifiez un ou plusieurs fichiers du projet, ou ajoutez des fichiers, et faites un commit.
* Appliquez ces changements au dépôt distant à l'aide d'un push.

```bash
$ git add fichiermodifie.java
$ git commit -m "Modification d'une ligne de code dans le fichier fichiermodifie.java"

$ git add librairie.json
$ git commit -m "ajout d'une librairie"
```

N'oubliez pas d'envoyer vos modifications sur le dépôt distant!
```bash
$ git push origin master
```

### Exercice 11 : Obtenir la dernière version du dépôt distant (faire un pull)

Une fois que votre partenaire aura envoyé ses changements sur le dépôt distant, faites un pull pour obtenir ces changements sur votre poste.
```bash
$ git pull origin master
```

### Voir l'historique des commits

* Vous pouvez voir à la ligne de commande les derniers commit de votre dépôt local avec la commande `git log -n` ou n est le nombre de commit affiché.
    * ex : `git log -3` affichera les 3 derniers commits
    
* Vous pouvez également voir de façon plus visuelle l'historique des commits à l'aide de gitk
    * simplement entrez la commande `gitk` dans git-bash


***
## Exercices supplémentaires

### Annuler le dernier commit

Il se peut que vous voulez tout simplement annuler votre dernier commit.

* `git reset --soft 'HEAD^'`
    * --soft fait en sorte que le commit est déplacé vers l'index sans modifier votre _Working Tree_.
