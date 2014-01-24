Objectifs
* Écrire un document JSON
* Valider un document JSON
* Utiliser json-lib dans un projet java
* Lire du JSON avec json-lib
* Générer du JSON avec json-lib

Nous manipulerons du JSON en Java à l'aide de la librairie json-lib.

###Ressources utiles

* [Site officiel du format JSON](http://json.org/)
* Validateur de documents JSON [json-lint](http://jsonlint.com/)
* Documentation de la librarie [json-lib](http://json-lib.sourceforge.net/apidocs/jdk15/index.html)

## Retour sur JSON

### Modéliser un document en JSON
Modélisez le modèle ci-dessous en un document JSON valide.

    noCommande: 10432
    date: 2014-01-23
    total: 63.98
    articles: 
        id: 125
        nom: Breaking Bad
        type: tele-serie
        prix: 35.99
        quantite: 0
        
        id: 127
        nom: Sherlock
        type: film
        prix: 27.99
        quantite: 1
    
Vous pouvez valider votre document à l'aide de [json-lint](http://jsonlint.com/).


## Manipulation de documents JSON en java

La librairie que nous utiliserons est la suivante : 

* [json-lib 2.4 (JDK 1.5)](http://sourceforge.net/projects/json-lib/files/json-lib/json-lib-2.4/)

Cette librarie dépend des librairies suivantes que nous devons également ajouter à notre projet :

* [commons-beanutils 1.8.0](http://commons.apache.org/proper/commons-beanutils/download_beanutils.cgi)
* [commons-collections 3.2.1](http://commons.apache.org/proper/commons-collections/download_collections.cgi)
* [commons-lang 2.5](http://commons.apache.org/proper/commons-lang/download_lang.cgi)
* [commons-logging 1.1.1](http://commons.apache.org/proper/commons-logging/download_logging.cgi)
* [ezmorph 1.0.6](http://sourceforge.net/projects/ezmorph/files/)

Pour vous faciliter la tâche, je vous ai mis les librairies dépendantes de json-lib dans [ce fichier zip](http://accueil.labunix.uqam.ca/~ch891311/pages/INF2015/lib.zip)

Téléchargez json-lib et ses librairies dépendantes et placez-les de préférence dans un dossier "lib" situé à la racine de votre projet.
Ensuite, ajoutez ces librairies à votre projet (Clique-droit sur Libraries -> Add JAR/Folder...).

### Exercice 1 : Lire un fichier JSON
* Téléchargez le document JSON [suivant](http://accueil.labunix.uqam.ca/~ch891311/pages/INF2015/collection.json)
* Dans un projet Java, effectuez la lecture du fichier vers un string.
* Vous pouvez utiliser le fichier [FileReader.java](https://github.com/jacquesberger/JSONParsingExample/blob/master/src/main/java/org/jberger/jsonparsingexample/json/FileReader.java) fourni par Jacques pour lire un fichier vers un string.
    * Si vous utilisez ce fichier, vous aurez besoin d'ajouter la librairie [commons-io 2.4](http://commons.apache.org/proper/commons-io/download_io.cgi) à votre projet
* Convertissez la chaîne de caractères en un objet JSONArray
    * Conseil : [JSONSerializer.toJSON](http://json-lib.sourceforge.net/apidocs/jdk15/net/sf/json/JSONSerializer.html#toJSON\(java.lang.Object\))
    ou [JSONArray.fromObject](http://json-lib.sourceforge.net/apidocs/jdk15/net/sf/json/JSONArray.html#fromObject\(java.lang.Object\))
* En manipulant l'objet généré, afficher le nombre d'éléments dans la collection
    * Conseil : [JSONArray.size](http://json-lib.sourceforge.net/apidocs/jdk15/net/sf/json/JSONArray.html#size\(\))
    
Résultat attendu: 
        
    Nombre d'article(s): 7
    
    
### Exercice 2 : Manipuler un fichier JSON
    
On veut itérer sur les objets de la collection pour afficher le nom de tous les articles de type "film".
Le résultat devrait ressembler à ceci : 
    
    Nom des articles de type film :
    -Robocop
    -Captain Phillips
    -Lone Ranger
        
* Conseil : [JSONArray.getJSONObject](http://json-lib.sourceforge.net/apidocs/jdk15/net/sf/json/JSONArray.html#getJSONObject\(int\))
    
### Exercice 3 : Manipuler un fichier JSON (Suite)
On veut afficher le prix des articles qui sont encore disponible en stock.
Le résultat devrait ressembler à ceci :
    
    Prix des articles en stock :
    -Tomb Raider: 29.99
    -Robocop: 9.99
    -Sherlock: 29.99
    -Lone Ranger: 20.99
        

### Exercice 4 : Créer un objet JSON à l'aide de json-lib
Créez l'objet JSON suivant à l'aide de la librarie json-lib
    
    {
        "noCommande": 10432,
        "date": "2014-01-23",
        "total": 35.99,
        "articles": [
            {
                "id": 125,
                "nom": "Breaking Bad"
            }
        ]
    }
        
* Conseil : [JSONObject.accumulate](http://json-lib.sourceforge.net/apidocs/jdk15/net/sf/json/JSONObject.html#accumulate\(java.lang.String, boolean\)) ou [JSONObject.element](http://json-lib.sourceforge.net/apidocs/jdk15/net/sf/json/JSONObject.html#element\(java.lang.String, boolean\))
        
Affichez-le à la sortie à l'aide de la fonction [JSON.toString](http://json-lib.sourceforge.net/apidocs/jdk15/net/sf/json/JSON.html#toString\(int\))
    

### Exercice 5 : Créer un document JSON avec les données d'un autre document JSON
Cette fois, créez une commande en y ajoutant un item de chaque article dont le prix est inférieur à 28.00$.
Ajuster le total en fonction du prix de chaque article
    
Le résultat devrait ressembler à ceci :

    {
        "noCommande": 10432,
        "date": "2014-01-23",
        "total": 58.97,
        "articles": [
            {
                "id": 124,
                "nom": "Robocop",
                "type": "film",
                "prix": 9.99,
                "quantite": 1
            },
            {
                "id": 126,
                "nom": "Captain Phillips",
                "type": "film",
                "prix": 27.99,
                "quantite": 1
            },
            {
                "id": 129,
                "nom": "Lone Ranger",
                "type": "film",
                "prix": 20.99,
                "quantite": 1
            }
        ]
    }
        
* Valider le document à l'aide de [json-lint](http://jsonlint.com/)

### Solution
La solution de ce laboratoire se trouve dans ce dépot suivant : [INF2015-H14-JSON](https://github.com/hugoscurti/INF2015-H14-JSON)
