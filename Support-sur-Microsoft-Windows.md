# Sauvegarder la base patient
WARNING : En Travaux :)
## L'archivage
Libreosteo fournit une fonction d'archivage de la base patient. C'est la méthode préconisée pour sauvegarder vos données. Vous pouvez ensuite les mettre sur un stockage distant (type cloud), disque dur externe, clé usb, etc.

Pour cela, connectez vous sur Libreosteo. Une fois identifié correctement, dans le bandeau supérieur, déroulez le menu sous votre nom d'utilisateur. 

<img src="https://i.screenshot.net/ve0zzh5">

Choisissez la fonction Import/Export, puis cliquez sur lien "Obtenir l'archive". 
<img src="https://i.screenshot.net/l96kkuz">


Le fichier que vous obtenez permet la restauration complète de votre base lors d'une réinstallation de Libreosteo (sur une autre machine par exemple).

## La sauvegarde de la base uniquement

Ce cas consiste uniquement à sauvegarder le fichier base patient. La restauration dans ce cas ne peut être effectuée depuis le logiciel mais en remplaçant le fichier existant d'une installation de Libreosteo.



# Retrouver son identifiant / son mot de passe

Pour retrouver son identifiant, ou bien réinitialiser son mot de passe, il va falloir utiliser des fonctions d'administration de Libreosteo.


Dans la suite de cet article nous supposerons que le login de l'utilisateur est `demo`.

## Reinitialiser le mot de passe

Saisissez la commande suivante : 
    ``



Une confirmation vous est demandée.



Le mot de passe est changé :+1: 

## Retrouver son identifiant

De la même manière dans le terminal, saisissez la commande suivante : 
    ``

Puis dans la console qui apparaît saisissez la séquence de ligne suivante : 

    from django.contrib.auth.models import User
    User.objects.all()[0]

Votre nom d'utilisateur administrateur de Libreosteo apparaîtra après `<User: ` comme surligné sur la capture suivante. Faire la combinaison de touche `Ctrl+D` pour sortir de cette fonction (affiche `^D` dans le Terminal)



# En cas de problème

Si il s'agit d'un problème d'exécution, il vous faudra fournir le maximum d'information aux développeurs : 
 - le système utilisé
 - la version du système
 - les logs d'exécution du logiciel

## Les logs d'exécution du logiciel

