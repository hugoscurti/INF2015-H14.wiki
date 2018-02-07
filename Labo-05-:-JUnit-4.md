Objectifs
* Découvrir les tests unitaires
* Voir les principales fonctionnalités de JUnit 4

Dans ce laboratoire, nous créerons plusieurs tests unitaires à l'aide du framework JUnit 4.

#### Quelques rappels sur les tests unitaires

##### Un test unitaire : 

* est un petit test qui  vérifie au plus une fonctionnalité de la classe;
* ne doit pas nécessiter un environnement de test;
* doit être assez rapide pour pouvoir s'exécuter en tout temps;
* ne doit pas dépendre d'un autre test unitaire.


##### Type d'assertions

* assertEquals
* assertTrue
* assertFalse
* assertNull
* ...


##### Annotations JUnit4

* @Test
* @Ignore
* @Before
* @After
* @Test(Timeout = ...)

- - -
Tout d'abord, récupérez le projet [INF2015-UnitTesting](https://github.com/hugoscurti/INF2015-UnitTesting).

### Exercice 1 : Tests unitaires de base
Créez des tests unitaires pour la classe **Montant**.

Notamment, créez au moins un test unitaire pour chaque fonction suivante :

* **additionnerMontant**(Montant autre)
* **multiplierFacteur**(int facteur)
* **appliquerRabais**(int pourcentage)
* **valeurMontant**()

### Exercice 2 : D'autres tests unitaires
Créez des tests unitaires pour la classe **Article**.

Notamment, créez au moins un test unitaire pour chaque fonction suivante : 

* **modifierDescription**()
* **modifierPrix**()
* **compareTo**(Article autre)

### Exercice 3 : @Before, @After et Timeout
Créez des tests unitaires pour la classe **Commande**.

* Comme on doit créer une instance de la classe _Commande_ pour chaque test, on peut mettre cette tâche dans la fonction annotée @Before. On peut aussi, dans la fonction annotée @After, "détruire" la variable(dans ce cas-ci, la mettre à _null_).
* Créez un test unitaire pour la fonction _calculerPrixCommande()_ qui s'assure que celle-ci ne prenne pas plus de 10 millisecondes.
* Créez des tests unitaires pour les fonctions _ajouterArticles_, _retirerArticles_ et _ajouterRabais_


### Exercices Supplémentaires

* Tester les fonctions de la classe **NombreBinaire**
* Tester le lancement d'exceptions dans la fonction **modifierPrix** de la classe **Article**
* Tester le lancement d'exceptions dans le constructeur de la classe **NombreBinaire** 

Pour tester le lancement d'une exception dans un test, utiliser l'annotation **@Test(expected=_TypeException_.class)**
   