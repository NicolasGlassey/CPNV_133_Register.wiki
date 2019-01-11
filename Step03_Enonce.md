# Register - Step 03
## Objectif
Dans cette étape de réalisation nous travaillons l'architecture de notre application.

## Préparation de l'environnement
Nous continuons sur les mêmes fichiers que précédemment.

## Un peu de théorie
En fonction de type d'application que l'on réalise en tant que développeurs, on tente à chaque fois de s'inspirer des bonnes pratiques. Dans le métier de développement, il est coutume de suivre les patrons de conception (design patterns).

### Le patron de conception MVC
Le MVC est un patron de conception de type architecture. Il régit les interactions entre l'interface utilisateur (UI) et la couche applicative. Il utilise une couche intermédiaire, le contrôleur, afin de gérer le flux entre la vue et le modèle.

Le modèle quant à lui rassemble la logique métier (business logic) et les mécanismes d'accès aux données applicatives.

![mvcIntro](./img/mvcIntro.PNG)

### MVC et notre projet
Il vous est demandé de créer l'arborescence suivante:

![projectTree](./img/mvcInProject.PNG)

Etudions ce code html (il sera l'index de notre application web):
```php

```require 'controler/controler.php';```

if (isset($_GET['action'])) {
    //TODO
    switch ($action) {
        case 'register' :
            //TODO
            break;
        default :
            //TODO
    }
} else {
    //TODO
}
```

* Dans le MVC proposé ici, l'index n'est qu'un "dispatcheur" qui s'adapte en fonction de l'action qui a été passée en paramètre (via GET). C'est la raison pour laquelle ```require 'controler/controler.php';``` doit disposer de la référence au contrôleur.

* la logique a implémenter est la suivante (diagramme de flux)
  
![indexFlowDiagram](./img/indexFlowDiagram.PNG)

## Livrables à réaliser
1) adaptez l'architecture de votre projet en fonction du MVC présenté ci-dessus,

2) intégrez le prototype du fichier ```index.php``` et compléter la logique présentée sous forme de diagramme de flux,

3) créez et intégrez le ```controleur.php```. Pour l'instant il ne doit implémenter qu'une seule fonction qui reçoit en paramètre tous les champs du formulaire.

4) créez et intégrer le ```dataRegister.php```. Pour l'instant ce fichier n'implémente aucun code autre que son entête.

4) veillez à ne pas avoir de regression dans votre projet (ne pas déstabiliser ce qui fonctionnait précédemment).