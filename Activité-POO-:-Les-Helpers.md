# Objectif 

Comme vous avez pu le voir, nous pouvons intégrer du PHP dans du HTML. ça devient très vite difficile à lire avec les ouvertures et fermetures successifs des balises PHP et l'alternance entre PHPet HTML.

Nous allons minimiser autant que possible cette alternance en créant des classes PHP qui vont générer de l'HTML.

Vous allez comprendre par exemple. Imaginez un formulaire d'une page de modification. 

```php
<form action="<?php echo $action; ?>" method="POST">
    <input name="nom" value="<?php echo $nom ?>" />
    <input name="prenom" value="<?php echo $prenom ?>" />
    <input type="submit" value="Modifier" />
</form>
```
Les variables ```$action```, ```$nom``` et ```$prenom``` possèdes des valeurs directement récupérées de la base de données.

Comme vous pouvez le voir, l'HTML et le PHP sont mêlés. 

En créant une classe ```Form``` qui gère la génération du formulaire on aura un code plus lisible.
```php
echo $form = new Form();
echo $form->create($action); // créer le début du formulaire
echo $form->text('nom',$nom); // créer un input de type texte avec comme valeur par défaut $nom
echo $form->text('prenom',$prenom); // créer un input de type texte avec comme valeur par défaut $prenom
echo $form->submit('Modifier'); //Créer un bouton pour soumettre le formulaire se nommant Modifier
echo $form->end(); //fermer le formulaire
```
Nous jonglons moins avec l'ouverture et les fermetures de formulaires.

Il y a bien d'autres avantages d'utiliser du PHP pour générer de l'HTML.

# Activité 

Créer une classe ```Form``` qui s'occupera de gérer les différents éléments du formulaires. Cette classe devra des méthodes et des propriétés afin de pouvoir générer :
* le début d'un formulaire
* Un input text
* Un select
* Un bouton submit
* Un textarea
* Un radio button
* Une checkbox

Créer une class ```Html``` qui va générer différents éléments html : 
* Lier des Fichiers CSS
* Créer des Balises meta
* Lier des Images
* Créer des Liens
* Lier des Fichiers Javascript

Vous devez créer ces classes en pensant qu'elles devront être utilisées par un autre développeur. Utiliser des noms de propriétés et de méthodes qui ont du sens, restez simple et commentez votre code. 

Pour la classe ```Form``` Vous n'êtes pas obligé de vous baser sur l'exemple plus haut.

# Pour aller plus loin

Créer une classe ```Validator``` qui va servir à valider les données envoyer par le formulaire.

# Ressources

[Autoloading](https://www.grafikart.fr/formations/programmation-objet-php/autoload) de classes php