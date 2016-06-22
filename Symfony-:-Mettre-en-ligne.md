Il y a différentes façon d'envoyer les fichiers en ligne une web app (en utilisant git ou par le FTP). Le choix de la technique, dépends de votre hébergeur. 

Si vous avez un hébergement mutualisé basique (le moins cher). Il y a de forte chance qu'il faille passer par un logiciel FTP tel que Filezilla. Les hébergements mutualisés sont très bon marché mais ne permettent pas beaucoup de personnalisation. 

Le FTP comporte beaucoup d'inconvénients :  
* Ce n'est pas forcément sécurisé, 
* Il faut choisir manuellement les fichier à envoyer. 
* Pas de gestion de version. 

Si vous avez un serveur privé (Cloud, VPS, serveur dédié, etc.) vous serez un peu plus libre et vous pourrez utiliser git. 


# Serveur privé

## Se connecter

On va utiliser cette méthode. Je vous ai envoyé des informations de connexions qui vous permettent de vous connecter à distance au serveur de production en utilisant la console et la commande SSH.

Ouvrez une console puis tapez la commande suivante en remplaçant les variables par les valeurs se trouvant dans l'email.

```
ssh identifiant@adresse_ip
```

Tapez le mot de passe fournit. 

> Sous Ubuntu, si vous avez pas modifier les configurations de votre terminal vous pouvez coller le mot de passe , après l'avoir copié bien sûr, en faisaint CTRL+MAJ+V

## Copier son code avec Git

Une fois connecté, vous devez cloner votre repo dans le dossier *www/*

```
git clone mon_repo www
```

> Les fichiers et dossiers à la racine de votre web app doivent aussi se trouver à la racine du répertoire *www*

## Droits d'accès des fichiers cache

Vos fichiers se trouvent sur le serveur. Vous allez devoir gérer les droits d'accès sur les dossiers *cache* pour permettre à symfony de créer, modifier, supprimer ses fichiers *cache*.

```
sudo setfacl -R -m u:www-data:rwX www/app/cache www/app/logs
```
```
sudo setfacl -dR -m u:www-data:rwX www/app/cache www/app/logs
```

## Installer les vendors

Sur l'hébergement *composer* est disponible.