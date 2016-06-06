# Objectif

Votre objectif et de faire la relation entre les différentes entités.

Tout d'abord, dans une base de données dites relationnel c'est possible de créer des liens entre les tables. Par exemple entre une table livre et une table auteur il y a un lien de *type 1 à plusieurs* : 1 auteur peut écrire plusieurs livre et 1 livre peut être écrit par 1 seul auteur.

Vous pouvez aussi tomber sur des relations dites de *plusieurs à plusieurs*. Par exemple, plusieurs articles peuvent être dans plusieurs catégories.

Une fois ces liens créés c'est le moteur de la base de données qui va gérer l'intégrité, si tout est conforme. Il vous laissera pas créer un livre si vous ne mettez d'auteur.

En MySQL c'est un système avec [clé primaire/clé étrangère](https://openclassrooms.com/courses/administrez-vos-bases-de-donnees-avec-mysql/cles-primaires-et-etrangeres) qui gère ça.

# Doctrine et relations

Doctrine étant bien fait il permet de mettre en place des [relations](http://symfony.com/doc/current/book/doctrine.html#relationship-mapping-metadata).

Encore une fois on va utiliser les annotations pour le faire. 

Après avoir fait le [tuto](https://openclassrooms.com/courses/developpez-votre-site-web-avec-le-framework-symfony2/les-relations-entre-entites-avec-doctrine2), faites l'activité suivante

## Activité 

Créer les entités Doctrines suivantes *Equipes, Joueurs, Matchs* et leurs relations telles que :
* 1 équipe peut avoir plusieurs joueurs 
* 1 joueur ne peut faire parti que d'une seule 
* 1 match se joue entre 2 équipes

> Pour débuter on estimera que la dernière règle peut être assimilée à une relation d'*un à plusieurs*

Quand vous avez terminé de créer les entités et mis à jour le schéma de votre base, vérifier sa validité grâce à la commande : 
```
bin/console doctrine:schema:validate
```

Il ne doit pas avoir de rouge !

Cette étape passé vous pouvez maintenant tester pour voir si vous pouvez insérer correctement des éléments. Ecrivez votre code dans un controller. Dans un premier temps, pas la peine de faire un formulaire. 

Dans la même action, vous devez créer 2 équipes, 12 joueurs (6 par équipes) et 1 match

# Aller plus loin 

Utilisez des formulaires pour pouvoir créer des joueurs, des équipes et des matchs.