## Tester libreosteo rapidement ##

### Installation de docker ###

par exemple, sous Ubuntu

`sudo apt-get install docker.io`

### Installation de libreosteo ###

Rechercher la bonne version :

`sudo docker search libreosteo`


    NAME                      DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
    littlejo/libreosteo-0.4   webapps for osteopaths to manage patients ...   0                    
    littlejo/libreosteo-0.5   webapps for osteopaths to manage patients ...   0                    `

Pour récupérer une version :

`sudo docker pull littlejo/libreosteo-0.5`

La première fois lancer l'instance libreosteo_ins :

`sudo docker run --name libreosteo_ins -m 256m -d -p 8085:8085 littlejo/libreosteo-0.5`

Puis connecter vous sur votre navigateur pour définir le compte administrateur :

[http://127.0.0.1:8085/](http://127.0.0.1:8085/)

### Lancement de libreosteo ###

Maintenant que l'instance est créée, au démarrage de l'ordinateur, il faut la lancer de la manière suivante :

`sudo docker start libreosteo_ins`

Pour l'arrêter, il suffit :

`sudo docker stop libreosteo_ins`

## Installation en production de libreosteo ##

La solution précédente est simple et rapide. Cependant, pour la mettre dans un environnement de production, elle est déconseillée car vous aurez des chances de perdre les données de Libreosteo.

### Installation de la dernière version de docker ###

L'installation de la dernière version de Docker est conseillée.

### docker compose ###

Comme vous avez dû le remarquer dans la solution précédente, il y a beaucoup de paramètres dans la commande de lancement. L'idée de docker compose est d'utiliser un fichier pour regrouper tous ces paramètres.

### Backup/Mis à jour de libreosteo ###

TODO

### Mot de passe oubliée ###

Pour changer le mot de passe, d'un utilisateur (ici littlejo) :

`sudo docker exec -i -t libreosteo_ins python manage.py changepassword littlejo`

    Changing password for user 'littlejo'
    Password: 
    Password (again): 
    Password changed successfully for user 'littlejo'

### Fonctionnalités avancées ###

#### Créer plusieurs instances de l'image ####

Si vous voulez créer une deuxième instance, il suffit de changer de port (par exemple pour le port 8086) :

`sudo docker run --name libreosteo_ins2 -m 256m -d -p 8086:8085 littlejo/libreosteo-0.5`

Il suffit alors d'aller sur :
[http://127.0.0.1:8086/](http://127.0.0.1:8086/)

Je vous laisse deviner comment créer 100 instances et ainsi comment créer une solution cloud de libreosteo ;)

#### Arrêter une instance de l'image ####

Rien de bien compliquer :

`sudo docker stop libreosteo_ins2`

#### Supprimer une instance de l'image ####

Il faut vérifier que cette instance est bien arrêtée :

    sudo docker ps 
    CONTAINER ID        IMAGE                     COMMAND              CREATED             STATUS              PORTS                    NAMES
    4461b404831f        littlejo/libreosteo-0.5   "python server.py"   44 minutes ago      Up 25 minutes             0.0.0.0:8085->8085/tcp   libreosteo_ins


`sudo docker rm libreosteo_ins2`