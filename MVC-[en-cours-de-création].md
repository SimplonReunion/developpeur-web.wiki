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

Il faudrait avoir un script qui devrait choisir, selon la requête, quel *controller* appeler. 



**Ce que l'on vient de faire est juste un exemple et n'est pas du tout optimal ! C'est une base pour comprendre les principes. **




# Ressources 

[Le MVC](https://openclassrooms.com/courses/concevez-votre-site-web-avec-php-et-mysql/organiser-son-code-selon-l-architecture-mvc)

# Credits 

* [cyblanc.com](http://www.cyblance.com)