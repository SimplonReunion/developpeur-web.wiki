# Qu'est ce que le MVC

Jusqu'à maintenant, vous écrivez tout dans la même page : connexion à la base de données, récupération/insertion des données, mise en forme des données avec l'HTML. C'est un peu le bazar pour s'y retrouver. 
 
Pour ranger un peu tout ça on va utiliser le MVC. 

Le MVC est ce qu'on appelle un *design pattern* autrement dit un modèle sur lequel on va se baser pour organiser nos fichiers et donc notre code.

# Comment ça marche

On va organiser notre application en 3 parties : **M**odels, **V**iews, **C**ontrollers.
* Le *Model* gère les données stockées (en base de données, dans un fichier, etc.) Si on veut récupérer ou insérer un élément en base de données, on passera par un *model*.
* La *View* se concentre uniquement sur l'affichage. Elle ne fait qu'afficher ce que le *controller* lui passe. Bien souvent, mais pas tout le temps, des *models*.
* Le *Controller* fait le lien entre le *Model* et la *View*. Il s'occupe à chercher les bonnes données en utilisant les bons *models* pour après le passer à la *view*. 

![Schéma MVC](http://www.cyblance.com/wp-content/uploads/2013/06/ash-mvc-architecture11.gif)*

# En pratique

On va mettre en place une mini architecture MVC pour voir le principe. On va rester le plus simple possible en se concentrant sur la séparation des concepts.

## Architecture de base 

Comme nous allons séparer nos *views*,*models* et *controllers* on va tout de suite leur dossier : 
```
|-controllers/
|-models/
|-views/
|-index.php
```

Maintenant qu'on a les dossiers il faut déterminer nos fichiers. L'activité randonnée étant plutôt simple on se retrouve avec :
* 1 *controller* qu'on appellera HikingController
* 1 *model* qu'on appellera Hiking
* 3 *views* : create.php, update.php, read.php

À ce stade, l'architecture de fichier ressemble à ça : 

```
|-controllers/
|---HikingController.php
|-models/
|---Hiking.php
|-views/
|---create.php
|---update.php
|---read.php
|-index.php
```

# Comment choisir le bon contrôleur

Notre architecture est posée mais comment faire pour appeler le bon *controller* ?

Il y a plusieurs solutions. On va opter pour un *dispatcher*.

L'objectif est d'appeler à chaque fois le même script, le *dispatcher*, et selon l'url il va "choisir" le bon *controller*.

Vous avez remarqué le fichier index.php ? C'est lui qui sera notre *dispacher*.

Pour rester simple on va se fixer un modèle d'URL à respecter. On va dire que chaque URL doivent contenir les variables *controller* et *action*. Les liens pour les différentes pages deviennent : 

* read : index.php?controller=Hiking&action=read
* update : index.php?controller=Hiking&action=update
* create : index.php?controller=Hiking&action=create
* delete : index.php?controller=Hiking&action=delete 

Vous allez me dire que certaines action ont besoin de id, comme update ou delete. Et vous avez raison. Nous allons donc ajouter un troisième paramètre qu'on appellera id. Ce qui donne : 

* read : index.php?controller=Hiking&action=read
* update : index.php?controller=Hiking&action=update&id=18
* create : index.php?controller=Hiking&action=create
* delete : index.php?controller=Hiking&action=delete&id=5 

Ce n'est pas très évolutif et assez contraignant mais encore une fois, ici, le but c'est de comprendre le concept du MVC.

 



**Ce que l'on vient de faire est juste un exemple et n'est pas du tout optimal ! C'est une base pour comprendre les principes. **




# Ressources 

[Le MVC](https://openclassrooms.com/courses/concevez-votre-site-web-avec-php-et-mysql/organiser-son-code-selon-l-architecture-mvc)

# Credits 

* [cyblanc.com](http://www.cyblance.com)