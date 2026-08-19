# Exemple commun pour un crack de logiciel
## Workflow d'un crack
1. (lancement d'un logiciel à licence)
1. CLIENT : envoie une demande au serveur pour savoir si le logiciel est activé
1. SERVEUR : renvoie que nous n'avons pas de licence
1. CLIENT : interception du paquet sur notre ordinateur et modification pour indiquer que l'on possède la licence avant de le renvoyer au processus
1. CLIENT : le logiciel considère que la licence est active et se lance

# Exemple : Wow serveur officiel (Février 2010 - Event St-Valentin)
> But : modifier l'id de map envoyé par le serveur vers notre client pour en charger une autre à la place.  
Pour ça on recherche l'id de la map sur laquelle on devrait apparaître et on le remplace par un autre.  

## Workflow de base
1. (choix du personnage)
1. CLIENT : clic sur le bouton de connexion du personnage
1. SERVEUR : envoie la carte sur laquelle se trouve le personnage, sa position, son stuff, etc
1. CLIENT : charge la carte correspondante, place le joueur, l'équipe, etc

Il faut intervenir entre les étapes 3 et 4 pour altérer ce que le serveur nous envoie et faire croire au client que notre joueur est sur une carte totalement différente.

## Démarche
Le plus dur est de trouver l'emplacement de l'id de map dans les données du paquet. Pour le retrouver, je me suis connecté plusieurs fois avec mes personnages depuis plusieurs maps différentes et j'ai cherché l'id de la map dans les données de paquets. Les Royaumes de l'Est et Kalimdor sont de mauvais candidats car leurs id sont respectivement 0 et 1, inutile de dire que c'est une valeur très répandue dans un paquet. Les id de l'outre terre et de Norfendre sont plus spécifiques et font ressortir moins de paquets. En continuant de chercher, on fini par comprendre quel paquet s'occupe d'envoyer l'id de la map et où se trouve la valeur pour la modifier.  

Additionnellement, par chance, les données n'étaient pas chiffrée ! Si les données étaient chiffrées et devaient être déchiffrées par le client, je n'aurais rien pu faire car modifier 1 octet du paquet aurait fausser toute la chaîne, le rendant illisible par le jeu.

> Liste des id de maps :
> | ID | Name |
> | -- | ---- |
> | 0 | Royaumes de l'Est |
> | 1 | Kalimdor |
> | 530 | Outreterre |
> | 571 | Norfendre |
> 
> _(Tableau incomplet, version complète ici : https://wowpedia.fandom.com/wiki/InstanceID)_

Le personnage se trouve à Hurlevent (carte Royaume de l'est, id 0) et le filtre remplaçait l'id 0 par l'id 1 (Kalimdor).  
On se retrouve donc avec les objets serveurs des Royaumes de l'Est (panneaux, chaises, caisses, joueurs, pnj, etc) car le serveur sait que l'on est là bas, et la carte de Kalimdor chargée sur notre client.

![WoWScrnShot_021710_012425](https://user-images.githubusercontent.com/9498543/158702887-ec71cc94-21b1-4e86-8c20-b49929eaf4aa.jpg)
![WoWScrnShot_021710_012430](https://user-images.githubusercontent.com/9498543/158703912-0df2f6ca-d881-4d81-b905-c0420d59cba9.jpg)
![WoWScrnShot_021710_013153](https://user-images.githubusercontent.com/9498543/158704944-e1f16ee5-aaf6-41a7-a0af-06e8500036e9.png)

On notera que notre jeu (client) nous affiche à Silithus car notre position réelle (à Hurlevent) se trouve aux même coordonnées que Silithus.