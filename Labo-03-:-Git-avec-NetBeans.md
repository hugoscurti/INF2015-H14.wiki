Objectifs
* Manipuler les commandes principales de Git avec NetBeans
* Manipuler un dépôt distant sur GitHub

Ressources utiles
* [Support de Git avec NetBeans](https://netbeans.org/kb/docs/ide/git.html)

### Préalables

Normalement, vu que c'est une nécéssité pour le projet de session, 
vous devriez avoir un compte sur GitHub. Si ce n'est pas le cas, créez-vous en un tout de suite!


### Configuration de git sur votre ordinateur

Avant d'utiliser Git sur votre machine, il est important d'y entrer les informations nécessaires
qui sont associées à l'utilisateur courant de la machine. Ces informations seront associées à chaque "commit" que vous ferez sur ce poste.

* Ouvrez le programme "Git Bash"
* Entrez les commandes suivantes : 
    * git config --global user.name "Votre Nom"
    * git config --global user.email votreadresse@courriel.com

Par la suite, vous pouvez afficher vos configurations à l'aide de la commande `git config --list`.

***
### Exercice 1 : Initialiser un dépôt local
Tout d'abord, nous allons initialiser un dépôt Git local pour ce laboratoire.

* Dans NetBeans, créez un projet java (_Java Application_)
* Cliquez-droit sur le projet -> _Versionning_ -> _Initialize git repository_
* Cliquez sur "Ok" dans la boîte de dialogue

Par la suite, vous verrez des icônes s'ajouter à votre projet. C'est signe que votre projet
est bel et bien initialisé dans un dépôt Git.

* Ensuite, il est important d'exclure au moins les dossiers et fichiers suivants avant de faire un commit sur le dépôt.
* Cliquez droit -> _Git_ -> _Ignore_ sur les fichiers et dossiers suivants:
    * build/
    * dist/
    * nbproject/private/
    * nbproject/build-impl.xml
    * nbproject/genfiles.properties
* Nous commiterons le fichier _.gitignore_, pour que tout les collaborateurs qui travailleront sur le dépôt
  ignorent par défaut les mêmes fichiers.

NetBeans excluera par défaut build, dist, et nbproject/private, mais en utilisant le fichier _.gitignore_, ça nous permet d'avoir une trace explicite des fichiers et répertoires que l'on ignore et ça permet également à tous les collaborateurs d'ignorer les mêmes répertoires.
    
* Commitez votre projet : Clique droit sur le projet -> _Git_ -> _Commit..._
    * Ajouter un message significatif au commit. (Ex: "Commit initial de l'application").
    * Valider les fichiers qui seront ajoutés au commit.
        * Vous pouvez exclure des fichiers du commit en les décochant.
    * Cliquez sur le bouton _Commit_.

    
### Exercice 2 : Modifier des fichiers et faire des commits

Modifiez un ou plusieurs fichiers, ou ajoutez des fichiers au projet, puis faites un autre commit.

Remarquerez la surbrillance des fichiers dans NetBeans :
* Fichier en bleu : ce fichier contient des modifications
* Fichier en vert : c'est un nouveau fichier
* Fichier en gris : c'est un fichier supprimé du dépôt (il se peut qu'il soit simplement ignoré)


### Exercice 3 : Créer un dépot public sur GitHub

Tout d'abord, nous allons créer un dépot public associé à notre compte GitHub.
* Assurez-vous de **ne pas cocher** la case _Initialize this repository with a README_.
  Si l'on coche cette case, nous ne pouvons initialiser le dépôt localement.
* Prenez en note l'url (version _HTTPS_) de votre dépôt distant.


### Exercice 4 : Faire un push sur GitHub

Poussez vos commits sur le dépôt distant.

* Cliquez-droit sur votre projet -> _Git_ -> _Remote_ -> _Push_
* Dans le champ _Repository URL_, entrez l'url de votre dépôt distant
* Entrez vos informations d'identification GitHub, puis cliquez sur _Next_
* Cochez la branche _master_, puis cliquez sur _Finish_
* Vérifiez sur GitHub que vos commits ont bel et bien été poussé sur le dépôt.


## Manipulations d'un dépôt par plusieurs personnes

Nous allons effectuez cette partie du laboratoire en équipe de deux.
Il faut tout d'abord ajouter votre coéquipier dans la liste des collaborateurs

* Sur la page du dépôt sur GitHub, cliquez sur l'option _Settings_.
* Dans l'onglet _Collaborators_, ajouter votre coéquipier comme collaborateur.

Le principe de **répertoires décentralisés** de GitHub fait en sorte que chaque collaborateur a un dépôt local sur son poste, en plus d'être lié au dépôt distant.


### Exercice 5 : Clôner un dépôt distant avec NetBeans
Clônez le dépôt de votre coéquipier à l'aide de NetBeans.

* Menu _Team_ -> _Git_ -> _Clone..._
* Entrez l'URL du dépôt, puis vos informations d'identifications.
* Sélectionnez la branche _master_, puis cliquez sur _next_.
* Choisissez un répertoire local pour le dépôt local, un nom du clône(le nom que le projet NetBeans aura), puis cliquez sur _Finish_.


### Exercice 6 : Modifier des fichiers de ce dépôt et faire un commit

En tant que collaborateur, on veut maintenant apporter des changements au projets.

* Modifiez un ou plusieurs fichiers du projet, ou ajouter un fichier, et faites un commit.
* Appliquez ces changements au dépôt distant à l'aide d'un push.


### Exercice 7 : Obtenir la dernière version du dépôt distant (faire un pull)

Il se peut que vos collaborateurs aient fait des modifications sur votre dépôt distant. Il est donc important d'obtenir ces modifications sur votre dépôt local.

* Clique droit sur le projet -> Git -> Remote -> Pull...
* Le dépôt distant devrait apparaître automatiquement. Si ce n'est pas le cas, entrez à nouveau les informations du dépôt ainsi que vos informations de connexion GitHub.
* Sélectionnez la branche **origin/master**, et cliquez sur _Finish_.
* Vérifiez que les modifications de votre collaborateur sont présentes dans votre projet local.

### Voir les différences entre la copie de travail et le dépôt local

Un outil de netbeans permet de voir de façon très visuelle les les différences d'un fichier
entre la version sur laquelle vous travaillez et celle qui est stocké sur le dépôt local.

* Effectuez des modifications sur un fichier.
    * Vous remarquerez que le fichier deviendra bleu.
* Clique droit sur le fichier -> Git > Diff
    * À gauche, vous avez la version qui se trouvant sur votre dépôt local
    * À droite, vous avez la version que vous être entrain de modifier
* Vous pouvez naviguer à travers les différences avec les flèches en haut de la fenêtre



### Exercice 8 : Annuler une modification

* Faites des changements sur un fichier.
* Cliquez-droit sur le fichier -> Git -> Revert -> Revert Modifications
    * Sélectionnez l'option _"Revert Uncommitted Changes Both in Working Tree and Index"_
    * Cliquez sur le bouton _"Revert"_

***
## Exercices supplémentaires

### Faire un 'reset'

Il se peut que vous avez fait un commit mais que, par la suite, vous voulez le modifier ou simplement l'annuler.

* Menu _Team_ -> _Git_ -> _Reset_
* Selectionnez le commit en question à l'aide du bouton _Select_
    * Dans la boîte de dialogues _Select Commit_, les commits les plus hauts dans la liste 
      sont les plus récents

Les commits plus récents que celui que vous avez sélectionné s'effaceront du dépôt local.
Donc, plus personne ne verra les erreurs que vous avez commitées ;)


### 'Revert' un commit du dépôt distant

Admettons que vous avez poussé des fonctionnalités sur le dépôt distant, mais que vous vous rendez compte que ceux-ci ne sont pas bonnes.
Vous pouvez annuler un commit à l'aide de la fonction "Revert":
    * Git -> Revert -> Revert Commit...
    * Sélectionnez le commit qui doit être annulé
    * De préférence, cochez la case "Commit Revert Changes", pour mieux garder trace de la suppression du commit.
    * Par la suite, n'oubliez-pas de faire un push sur le dépôt distant pour que les modifications soient effectives.

### Résoudre des conflits de merge

Lorsque plusieurs personnes travaillent sur les mêmes fichiers, il arrive souvent que des conflits se produisent lorsqu'on pull la dernière version du dépôt distant.
Lorsque ça arrive, simplement cliquer sur le bouton _Resolve conflicts_. Vous devez regarder cas par cas chaque conflit.
Si vous avez manqué le bouton _Resolve Conflicts_, vous pouvez cliquer droit sur les fichiers à problèmes (ils seront en rouge) -> _Git_ -> _Resolve Conflicts_.
