Pour l'[activité partage](https://github.com/SimplonReunion/developpeur-web/wiki/Activité-PHP-:-Partage), vous avez, pour certains eu besoins de vérifier si un utilisateur (particulier ou association) avait rempli complètement son profil avant de pouvoir utiliser l'application.

Pour faire ça, nous pouvons mettre en place un système qui se base sur les événements symfony. En effet, durant le processus de traitement d'une requête, symfony, déclenche des [événements] à différentes étapes. Par exemple, un événement est déclenché lorsque l'application reçoit une requête ou un autre avant que symfony appelle le bon contrôleur...

Pour faire ce que nous voulons, nous allons "écouter" l'événement ```kernel.controller```. Cet événement est appelé juste avant que le controller qui a été déterminé par la requête soit appelé.

Tout d'abord il faut créer le *listener* (écouteur) ce sera l'objet qui va écouter l'événement et qui sera appelé quand ```kernel.controller``` sera déclenché.

```php
//src/UserBundle/Listener/UserRegisterListener.php

namespace UserBundle\Listener;

use FOS\UserBundle\FOSUserEvents;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;
use Symfony\Component\HttpFoundation\RedirectResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpKernel\Event\FilterControllerEvent;
use Symfony\Component\HttpKernel\KernelEvents;
use Symfony\Component\Routing\Generator\UrlGeneratorInterface;
use Symfony\Component\Security\Core\Authentication\Token\Storage\TokenStorageInterface;

/**
 * Listener responsible to change the redirection at the end of the password resetting
 */
class UserRegisterListener implements EventSubscriberInterface
{

    private $router;
    private $authenticatedUser = null;

    public function __construct(UrlGeneratorInterface $router, TokenStorageInterface $securityTokenStorage)
    {
        $this->router = $router;
        if ($securityTokenStorage->getToken()) {
            $this->authenticatedUser = $securityTokenStorage->getToken()->getUser();
        }
    }

    /**
     * {@inheritDoc}
     */
    public static function getSubscribedEvents()
    {
        //enregistre l'événement à écouter et la méthode à appeler quand l'événement se produit
        return array(
          KernelEvents::CONTROLLER => 'checkUserProfileComplet',
        );
    }
 
    /**
     * Vérifie si le profil utilisateur est complet 
     * 
     * @param FilterControllerEvent $event
     */
    public function checkUserProfileComplet(FilterControllerEvent $event)
    {
        
    }
    
}
```

Le point important ici est le tableau que retourne la méthode ```getSubscribedEvents```. C'est en se basant sur le tableau qui est retourné que symfony saura quel événement est écouté et quel méthode sera appelé.

