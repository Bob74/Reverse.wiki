# Principe :
Lors d'un échange entre un processus sur un ordinateur et un processus sur un serveur (ex : mise à jour Windows, connexion à un jeu en ligne, etc), il est possible de lire/modifier/bloquer ou réémettre les paquets TCP qui sont échangés. On peut ainsi modifier les paquets reçus sur un processus spécifique pour modifier le comportement du programme.

## Paquets TCP
La partie qui nous intéresse est la partie **Data** tout en bas car ce sont les données écrites par le processus émetteur que le processus destinataire va devoir lire et interpréter.  
Il peut y avoir n'importe quelle donnée dans cette section suivant ce que le développeur a juger nécessaire d'échanger entre le client et le serveur.  
![image](https://user-images.githubusercontent.com/9498543/158708118-c929e40a-7fd6-49bc-9b7c-c38a55392262.png)

## Modification des paquets processus à la volée
On modifie le contenu du paquet en remplaçant des octets dans les données au format hexadécimal (section **Data**). La ligne **SEARCH** indique la valeur à chercher dans un octet précis et la ligne **MODIFY** indique la valeur à écrire en remplacement :
![image](https://user-images.githubusercontent.com/9498543/158707895-9064b475-503b-4781-b619-af6f307448a2.png)


## Exemples d'utilisation :  
1. (lancement d'un logiciel à licence)
1. CLIENT : envoie une demande au serveur pour savoir si le logiciel est activé
1. SERVEUR : renvoie que nous n'avons pas de licence
1. CLIENT : interception du paquet sur notre ordinateur et modification pour indiquer que l'on possède la licence avant de le renvoyer au processus
1. CLIENT : le logiciel considère que la licence est active et se lance

## Exemple : Wow (Février 2010 - Event St-Valentin)
1. (choix du personnage)
1. CLIENT : clic sur le bouton de connexion du personnage
1. SERVEUR : envoie la carte sur laquelle se trouve le personnage, sa position, son stuff, etc
1. CLIENT : charge la carte correspondante, place le joueur, l'équipe, etc

But : modifier l'id de map envoyé par le serveur vers notre client pour en charger une autre à la place.  
Pour ça on recherche l'id de la map sur laquelle on devrait apparaître et on le remplace par un autre.  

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