# Register - Step 04
## Objectif
Cette étape de réalisation il nous reste à sauvegarder les données que l'on a récupéré précédemment.

## Préparation de l'environnement
Nous continuons sur les mêmes fichiers que précédemment.

## Un peu de théorie
Une base donnée reste, dans la majeure partie des cas, une excellente option pour garantir la persistence de données. Pour notre projet, nous allons nous contenter de sauvegarder notre nouvel arrivant sur le site dans un fichier plat. Le format JSON va être utilisé.

### JSON dans notre projet
Voici le résultat que nous devons obtennir à la fin de cette étape.

```json
[  
   "pseudo",
   "userName",
   "firstname@domain.ch",
   "+412189767676",
   "on"
]
```

Note : Un répetoire supplémentaire est appelé a être créé dans notre projet afin de pouvoir créer le fichier suivant : [Projet]\data\register.json.

### Ecriture du fichier
Nous avons utilisé dès le projet "logger" des fonctions permettant d'intéragir avec un fichier plat.

Ces fonctions vont pouvoir être réutilisées tel quel. Nénanmoins pour formater notre contenu à écrire en JSON il va falloir "encoder" nos données avant de les écrire dans le fichier.

Etudions ce code Php:

```php
    $encodedRegister = json_encode($registerToWrite);
```

Vous remarquer que nous faisons appel à une fonction existante dans le frameword Php, ```json_encode``` qui prend en paramètre un tableau de ```string```.

Comment obtenir ce tableau contenu la saisie de l'utilisateur récupéré via le formulaire ?

Etudions ce code Php (qui provient du modèle):
```php
function extractRegister($arrayInputUserForm)
{
    $pseudo = $arrayInputUserForm['inputPseudo'];//How we can extract a value from an array usind its name

    $newRegisterTemp = array($pseudo);//TODO add other text fields
    return $newRegisterTemp;
}
```


## Livrables à réaliser
1) coder au niveau du modèle la ou les méthodes qui nous permettront d'extraire les valeurs du tableau contenant la saisie de l'utilisateur

2) intégrer les fonctions de manipulation de fichier en ajoutant l'encodage en json présenté ci-dessus

3) corriger les référencements entre les différents composants du MVC