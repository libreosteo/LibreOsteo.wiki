## Installer libreosteo ##

### Installation de docker ###

voir https://docs.docker.com/install/

par exemple, sous Ubuntu

`sudo apt-get install docker.io`

### Installation de libreosteo ###

Il suffit de taper les lignes suivantes :

`git clone -b docker_new https://github.com/littlejo/Libreosteo.git`

`cd Libreosteo/Docker/deploy/sqlite/`

`sudo ./install-libreosteo.sh`

`sudo libreosteo install`

### Lancer libreostero ###

`sudo libreosteo launch`

### Backup de libreosteo ###

`sudo libreosteo backup`

Cela crée un fichier (du format : libreosteo-DATE-HEURE.db) `/var/backups/libreosteo/prod/`.
Pour restaurer ce fichier, il suffit à l'installation de libreosteo de cliquer sur restaurer la base de données)

### Mot de passe oubliée ###

`sudo libreosteo passwd user #user est l'utilisateur de libreosteo qui a été choisi a l'installation`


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