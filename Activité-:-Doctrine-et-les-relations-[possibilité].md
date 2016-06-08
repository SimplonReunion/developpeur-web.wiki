# Rappel 

[énoncé](https://github.com/SimplonReunion/developpeur-web/wiki/Activité-:-Doctrine-et-les-relations).

# Une des solutions

Tout d'abord je crée les entités *Equipe*,*Joueur* et *Match* et leurs relations.

## Entité Joueur

Tout d'abord on crée l'entité *Joueur*
```php
<?php
//src/SimplonReunion/Playground/Entity
namespace SimplonReunion\PlaygroundBundle\Entity;

use Doctrine\ORM\Mapping as ORM;

/**
 * Joueur
 *
 * @ORM\Table(name="joueur")
 * @ORM\Entity(repositoryClass="SimplonReunion\PlaygroundBundle\Repository\JoueurRepository")
 */
class Joueur
{
    /**
     * @var int
     *
     * @ORM\Column(name="id", type="integer")
     * @ORM\Id
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    private $id;

    /**
     * @var string
     *
     * @ORM\Column(name="nom", type="string", length=255)
     */
    private $nom;

    /**
     * @var string
     *
     * @ORM\Column(name="prenom", type="string", length=255)
     */
    private $prenom;

    /**
    * @ORM\ManyToOne(targetEntity="Equipe", inversedBy="joueurs")
    */
    private $equipe;

    /**
     * @ORM\Column(name="numero_joueur", type="integer")
     */
    private $numeroJoueur;


    public function getNumeroJoueur(){
      return $this->numeroJoueur;
    }

    public function setNumeroJoueur($numeroJoueur){
      $this->numeroJoueur = $numeroJoueur;

      return $this;
    }


    /**
     * Get id
     *
     * @return int
     */
    public function getId()
    {
        return $this->id;
    }

    /**
     * Set nom
     *
     * @param string $nom
     *
     * @return Joueur
     */
    public function setNom($nom)
    {
        $this->nom = $nom;

        return $this;
    }

    /**
     * Get nom
     *
     * @return string
     */
    public function getNom()
    {
        return $this->nom;
    }

    /**
     * Set prenom
     *
     * @param string $prenom
     *
     * @return Joueur
     */
    public function setPrenom($prenom)
    {
        $this->prenom = $prenom;

        return $this;
    }

    /**
     * Get prenom
     *
     * @return string
     */
    public function getPrenom()
    {
        return $this->prenom;
    }

    /**
     * Set equipe
     *
     * @param \SimplonReunion\PlaygroundBundle\Entity\Equipe $equipe
     *
     * @return Joueur
     */
    public function setEquipe(\SimplonReunion\PlaygroundBundle\Entity\Equipe $equipe = null)
    {
        $this->equipe = $equipe;

        return $this;
    }

    /**
     * Get equipe
     *
     * @return \SimplonReunion\PlaygroundBundle\Entity\Equipe
     */
    public function getEquipe()
    {
        return $this->equipe;
    }
}
```

On sait que l'on doit avoir une relation entre *Joueur* et *Equipe* de type *ManyToOne*. *Plusieurs* joueurs font parti que d'*une* seule équipe. 

Pour que Doctrine crée cette relation il faut le lui dire. d'où l'utilisation de l'annotation au-dessus de la propriété ```$equipe``` : 

```php
    /**
    * @ORM\ManyToOne(targetEntity="Equipe", inversedBy="joueurs")
    */
    private $equipe;
``` 


## Entité Equipe

On créé l'entité *Equipe* :
```php
<?php

namespace SimplonReunion\PlaygroundBundle\Entity;

use Doctrine\ORM\Mapping as ORM;

/**
 * Equipe
 *
 * @ORM\Table(name="equipe")
 * @ORM\Entity(repositoryClass="SimplonReunion\PlaygroundBundle\Repository\EquipeRepository")
 */
class Equipe
{
    /**
     * @var int
     *
     * @ORM\Column(name="id", type="integer")
     * @ORM\Id
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    private $id;

    /**
     * @var string
     *
     * @ORM\Column(name="nom", type="string", length=255)
     */
    private $nom;

    /**
     * @ORM\OneToMany(targetEntity="Joueur", mappedBy="equipe",cascade={"persist"})
     */
    private $joueurs;


    private $matchs;

    /**
     * Get id
     *
     * @return int
     */
    public function getId()
    {
        return $this->id;
    }

    /**
     * Set nom
     *
     * @param string $nom
     *
     * @return Equipe
     */
    public function setNom($nom)
    {
        $this->nom = $nom;

        return $this;
    }

    /**
     * Get nom
     *
     * @return string
     */
    public function getNom()
    {
        return $this->nom;
    }
    /**
     * Constructor
     */
    public function __construct()
    {
        $this->joueurs = new \Doctrine\Common\Collections\ArrayCollection();
    }

    /**
     * Add joueur
     *
     * @param \SimplonReunion\PlaygroundBundle\Entity\Joueur $joueur
     *
     * @return Equipe
     */
    public function addJoueur(\SimplonReunion\PlaygroundBundle\Entity\Joueur $joueur)
    {
        $this->joueurs[] = $joueur;

        return $this;
    }

    /**
     * Remove joueur
     *
     * @param \SimplonReunion\PlaygroundBundle\Entity\Joueur $joueur
     */
    public function removeJoueur(\SimplonReunion\PlaygroundBundle\Entity\Joueur $joueur)
    {
        $this->joueurs->removeElement($joueur);
    }

    /**
     * Get joueurs
     *
     * @return \Doctrine\Common\Collections\Collection
     */
    public function getJoueurs()
    {
        return $this->joueurs;
    }
}
```

De même, on sait que la relation qui lie *Equipe* à *Joueur* est de type *OneToMany*. *Une* équipe peut avoir plusieurs *Joueur*, d'où l'annotation sur la propriété ```joueurs```


```php
     /**
     * @ORM\OneToMany(targetEntity="Joueur", mappedBy="equipe")
     */
    private $joueurs;
```

Comme l'équipe peut avoir plusieurs joueurs vous vous doutez bien que ```joueurs``` ressemble plus à un tableau. J'écris "ressemble" car plus exactement c'est ```joueurs``` et de type *ArrayCollection*. Retenez juste que c'est un tableau amélioré pour Doctrine.

C'est pourquoi, lors de la construction de l'entité (lorsqu'on fait un ```new```) il le faut définir explicitement. Dans le constructeur de *Equipe* on ajoute : 

```php
    /**
     * Constructor
     */
    public function __construct()
    {
        $this->joueurs = new \Doctrine\Common\Collections\ArrayCollection();
    }
```

## Entité Equipe


# Insérer dans la base

Je crée un controller ```JeuController``` qui va gérer la création des 12 joueurs, 2 équipes et 1 match.
