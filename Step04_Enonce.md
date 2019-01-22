# Register - Step 04
## Objectif
Pour cette dernière et ultime étape de réalisation, il nous reste à sauvegarder les données que l'on a récupérées précédemment.

## Préparation de l'environnement
Nous continuons sur les mêmes fichiers qu'à la fin de l'étape 3.

## Un peu de théorie
Une base de donnée reste, dans la majeure partie des cas, une excellente option pour garantir la persistence de données. Dans notre cas, la manipulation de base de données ne fait -encore- partie de nos compétence.

Nous allons opter pour sauvegarder notre nouvel arrivant sur le site dans un fichier plat. Le format JSON va être utilisé.

### JSON dans notre projet
Voici le résultat que nous devons obtenir à la fin de cette étape.

```json
[  
   "pseudo",
   "userName",
   "firstname@domain.ch",
   "+412189767676",
   "on"
]
```

Note : Un répetoire supplémentaire est appelé a être créé dans notre projet afin de pouvoir utiliser le chemin suivant : [Projet]\data\register.json.

### Ecriture du fichier
Nous avons utilisé dès le projet "logger" des fonctions permettant d'intéragir avec un fichier plat.

Ces fonctions vont pouvoir être réutilisées tel quel. Néanmoins pour formater notre contenu à écrire en JSON il va falloir "encoder" nos données avant de les écrire dans le fichier.

Etudions ce code Php:

```php
    $encodedRegister = json_encode($registerToWrite);
```

Vous remarquer que nous faisons appel à une fonction existante dans le framework Php, ```json_encode``` qui prend en paramètre un tableau de ```string```.

Comment obtenir ce tableau contenant la saisie de l'utilisateur récupéré via le formulaire ?

Etudions ce code Php (qui provient du modèle):
```php
function extractRegister($arrayInputUserForm)
{
    $pseudo = $arrayInputUserForm['inputPseudo'];//How we can extract a value from an array using its name (refer to the form name given)

    $newRegisterTemp = array($pseudo);//TODO add missing register text field
    return $newRegisterTemp;
}
```

## Livrables à réaliser
1) coder au niveau du modèle la ou les méthodes qui nous permettront d'extraire les valeurs du tableau contenant la saisie de l'utilisateur

2) intégrer les fonctions de manipulation de fichier en ajoutant l'encodage en json présenté ci-dessus

3) corriger les référencements entre les différents composants du MVC