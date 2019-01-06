# Register - Analyse et mise en place du projet
## Objectif
Dans cette étape de réalisation nous allons récéptionner du code existant. Il s'agira de l'étudier et de faire une analyse de la situation actuelle. Nous allons également expérimenter la librairie graphique ```Bootstrap```.

## Préparation de l'environnement
Vous trouverez ci-dessous les sources à récupérer pour débuter le travail d'analyse.

* un fichier ```form_register.php```. Il s'agit du prototype de formulaire à étudier.
* une archive compressée, ```bootstrap.zip```. Il s'agit d'une librairie graphique qui nous aidera à améliorer le rendu visuel de notre application.

Placez les deux sources dans un même projet Php de votre IDE. En ouvrant le formulaire dans votre navigateur web, vous obtenez le résultat suivant:

![Step01_Form_Empty](./img/Step01_formEmpty.PNG)

## Un peu de théorie
### Bootstrap - généralités
Bootstrap est composé d'éléments ```css``` et ```javascript``` permettant un gain de temps important lors de réalisation d'IHM pour le web.

De nombreux classes y ont été intégrées. Elles permettent, simplement en les référençant, d'améliorer la qualité des composants graphiques html.

Voici la structure de ```Bootstrap``` après l'avoir téléchargée depuis le site du fournisseur:

![Boostrap_Structure](./img/bootstrapStructure.PNG)

Pour notre projet "Register" un seul fichier ```css``` est nécessaire. La librairie est donc partiellement implémentée.

### Référencement des fichiers de styles
La couche ```html``` va pouvoir s'appuyer sur des styles existants. Pour cela le fichier ```html``` a besoin de référencer correctement les fichiers ```css``` de ```Bootstrap```. Pour cela, il suffit d'ajouter la ligne suivante dans le ```header``` de la page ```html```, comme nous le ferions pour tout autre fichier ```css```.

Voici un exemple:

    <head>
        <title>Page Title</title>
        <link rel="stylesheet" href="[path to css file]">
    </head>

### Déclaration des classes de styles
Ensuite il faut déclarer les différentes classes de styles que l'on désire activer pour les composants grahiques de notre IHM.

Voici un exemple avec le "checkBox" pour la newsletter:
```html
    <div class="form-check">
      <input type="checkbox" class="form-check-input" id="checkNewsLetter">
      <label class="form-check-label" for="checkNewsLetter">Newsletter</label>
    </div>
```

Dans notre projet, les classes suivantes vont être utilisées ainsi en fonction des différents composants graphiques:

<table border=1px align=center>
    <tr><th>IHM Component</th><th>Bootstrap class</th></tr>
    <tr><td>div</td><td>form-group</td></tr>
    <tr><td>input/td><td>form-control</td></tr>
    <tr><td>small</td><td>form-text text-muted</td></tr>
    <tr><td>div (checkbox)</td><td>form-check</td></tr>
    <tr><td>input (checkbox)</td><td>form-check-input</td></tr>
    <tr><td>label (checkbox)</td><td>form-check-label</td></tr>
    <tr><td>button</td><td>btn btn-primary</td></tr>
</table>

## Livrables à réaliser
1) En partant du fichier ```form_register.php``` réalisez son DOM, de manière graphique,
2) identifiez les champs qui sont obligatoires et facultatifs,
3) observez les types de champs utilisés,
4) mettez en évidence les éventuelles erreurs du formulaires et proposez des solutions pour y remédier
5) référencez ```Bootstrap``` afin que les classes ```css``` mentionnées dans le formulaire soient correctement exploitées par l'IHM.
 
## Résultat à obtenir
Exemple de DOM

![DOMSample](./img/domSample.PNG)

Le formulaire à obtenir

![ResultExpected](./img/resultExpected.PNG)
