# Objectif 

Installer une interface de connexion sécurisée pour permettre un utilisateur à accéder une partie sécurité du site.

Symfony de base vous propose de créer votre propre interface de connexion. Mais pour que ce soit plus simple et plus rapide on va utiliser le bundle [FOS](https://github.com/FriendsOfSymfony/FOSUserBundle).

# Étape 1 : Télécharger et installer avec Composer

```console
composer require friendsofsymfony/user-bundle "~2.0@dev"
```

# Étape 2 : Activer le bundle 

Aller dans le fichier *app/AppKernet.php* et ajouter la ligne suivante qui va permettre d'activer le bundle

```php
<?php
// app/AppKernel.php

public function registerBundles()
{
    $bundles = array(
        // ...
        new FOS\UserBundle\FOSUserBundle(),
        // ...
    );
}
```

# Étape 3 : Créer le ```User``` classe

Nos utilisateurs vont être stockés en base de données. Dès qu'on parle de sauvegarde en base de données, on doit s'attendre à utiliser une entité, d'où l'utilisation de la classe ```User``` qui est une entité qui va *persister* l'utilisateur.

FOSUserBundle est tellement gentil qu'il a déjà une classe ```User``` avec le gros du travail à l'intérieur. Il suffit juste d'étendre cette classe fournie.

Créer un fichier User.php qui se trouve dans *src/AppBundle/Entity/User.php* : 

```php
<?php
// src/AppBundle/Entity/User.php

namespace AppBundle\Entity;

use FOS\UserBundle\Model\User as BaseUser;
use Doctrine\ORM\Mapping as ORM;

/**
 * @ORM\Entity
 * @ORM\Table(name="fos_user")
 */
class User extends BaseUser
{
    /**
     * @ORM\Id
     * @ORM\Column(type="integer")
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    protected $id;

    public function __construct()
    {
        parent::__construct();
        // your own logic
    }
}
```


# Ressources

[Installer et configurer FOSUserBundle plus en détails](http://symfony.com/doc/current/bundles/FOSUserBundle/index.html)