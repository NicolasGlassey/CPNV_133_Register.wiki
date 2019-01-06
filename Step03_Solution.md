# Register - Step 03
## Objectif
Cette étape de réalisation nous travailler l'architecture de notre application.

## Préparation de l'environnement
Nous continuons sur les mêmes fichiers que précédemment.

## Un peu de théorie
En fonction de type d'application que l'on réalise en tant que développeurs, on tente à chaque fois de s'inspirer des bonnes pratiques. Dans le métier de développement, il est coutume de suivre les patrons de conception (design pattern).

### Le patron de conception MVC
Le MVC est un patron de conception de type architecture. Il régit les interactions entre l'interface utilisateur (UI) et la couche applicative. Il utilise une couche intermédiaire, le contrôleur, afin de gérer le flux entre la vue et le modèle.

Le modèle quant à lui rassemble la logique métier (buisness logic) et les mécanismes d'accès aux données applicatives.

![mvcIntro](./img/mvcIntro.PNG)

## GET et POST dans notre projet
Tout d'abord nous avons notre formulaire à traiter. Les données saisies par l'utilisateur ont clairement un caractère personnel et ne doivent pas pouvoir être interceptées ni transmises en claire. Nous pourrions mettre en place une connexion sécurisé (HTTPS) entre le client et le serveur, mais qu'en est-il du cash du navigateur qui va garder en mémoire les urls avec les paramètres transmis via la méthode GET ?

Nous allons donc opter pour transmettre les données à l'aide de POST.

Etudions ce code html:
```html
<form action='saveForm.php' method='post'>
    Name:   <input type="text" name="name"> <br>
    E-mail: <input type="email" name="email"> <br>
    <input type="submit">
</form>
```
<form action='saveForm.php' method='post'>
    Name:   <input type="text" name="name"> <br>
    E-mail: <input type="email" name="email"> <br>
    <input type="submit">
</form>
<br>
* Le formulaire a besoin d'une action, ```action=”saveForm.php”```. Action qui sera celle réalisée pour récupérer le contenu du formulaire. L'action est en faite une référence, une destination vers laquelle le formulaire va être transmis pour post-traitement (traitement après envoi).

*   l'action est en lien avec une méthode de tranmission. Comme vu précédemment, nous allons opter pour transmettre les données via POST, ```method='post'```.

* le contenu du formulaire,  <br> ```html <input type="text" name="name"> <br>
    E-mail: <input type="text" name="email"> <br>```

*   pour finir, un bouton permettant de soumettre le formulaire au serveur PHP, 
    ```html <input type="submit">```.

Nous implémenterons, pour d'autres besoins, une transmission via GET, dans l'étape qui suivra.

## Livrables à réaliser
1) en partant du fichier ```form_register.php``` et de la théorie présentée ci-dessus, faites en sorte que le formulaire transmette le contenu des champs utilisés par l'utilisateur au server Php via ```POST```
2) créer le fichier php qui sera responsable du post-traitement (après envoi)

3) configurer votre environnement de développement pour pouvoir observer le contenu des variables globales 

[configPhpStormWebServer](https://www.youtube.com/watch?v=jYOzpMrKvqg)

4) configurer votre environnement de développement pour pouvoir automatiser la saisie du formulaire 

[configSELENUIMIDE](https://www.youtube.com/watch?v=G9i3TYRxnY4)