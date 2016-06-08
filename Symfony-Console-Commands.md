Symfony vous propose des commandes pour générer du code ou faire des actions.

### Générer un bundle
```
bin/console generate:controller
```

### Créer une base de données
```
bin/console doctrine:database:create
```

### Mettre à jour la base de données d'après les entités du projet
```
bin/console doctrine:schema:udpdate
```

### Générer une entité
```
bin/console doctrine:generate:entity
```

### Mettre à jour une entité
```
bin/console doctrine:generate:entities NomDuBundle:Entity
```
*remplacer NomDuBundle par le nom de votre bundle et Entity par le nom de votre entité*

### Générer un type de formulaire pour une entité
```
bin/console doctrine:generate:form NomDuBundle:Entity
```
*remplacer NomDuBundle par le nom de votre bundle et Entity par le nom de votre entité*

### Vérifier la validité d'un schéma Doctrine
```
bin/console doctrine:schema:validate
```

### Générer un controller 
```
bin/console generate:controller
```
