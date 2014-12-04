Ce wiki a pour but d'accompagner l'utilisation et l'installation de [Libreosteo](http://libreosteo.olympe.in).

Il permet également de définir les grandes étapes, et les jalons du développement afin d'en publier les grands principes.

# Installation #
- [Installation de Libreosteo sur Windows](Installation_Windows)
- [Installation de Libreosteo sur GNU/Linux](Installation_Linux)
- [Installation de Libreosteo sur MacOSX](Installation_Macosx)

# Première utilisation #
## Sur Windows ##
Dans le menu démarrer, apparaît le groupe Libreosteo, avec 3 éléments : 
 - *Désinstaller Libreosteo*
 - *Libreosteo* (avec son icône)
 - *Libreosteo (Service)* (sans icône)

Il faut exécuter le service avant de lancer l'application. Pour cela, cliquer sur l'élément *Libreosteo (Service)*. Une fenêtre noir s'ouvre.

**Attention : Il faut laisser la fenêtre ouverte tout le temps de l'exécution.**

Vous pouvez bien sûr la réduire. Ce point sera résolu dans des versions ultérieures afin de simplifier le démarrage et l'exécution.

Vous pouvez à présent lancer l'application.

Les identifiants à renseigner sont ceux inscrits lors de l'installation.

## Sur Linux ##

Lancer l'exécution de Libreosteo avec : 
``
python server.py
``
Ouvrir le navigateur et se rendre sur la page http://localhost/ ou bien http://localhost:[numport]/ si vous avez changé le port dans le script à l'installation.

# Développement #