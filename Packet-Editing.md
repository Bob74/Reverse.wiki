# Principe :
Lors d'un échange entre un processus sur un ordinateur et un processus sur un serveur (ex : mise à jour Windows, connexion à un jeu en ligne, etc), il est possible de lire/modifier/bloquer ou réémettre les paquets TCP qui sont échangés. On peut ainsi modifier les paquets reçus sur un processus spécifique pour modifier le comportement du programme.

## Paquets TCP
La partie qui nous intéresse est la partie **Data** tout en bas car ce sont les données écrites par le processus émetteur que le processus destinataire va devoir lire et interpréter.  
Il peut y avoir n'importe quelle donnée dans cette section suivant ce que le développeur a juger nécessaire d'échanger entre le client et le serveur.  
![image](https://user-images.githubusercontent.com/9498543/158708118-c929e40a-7fd6-49bc-9b7c-c38a55392262.png)

## Modification des paquets processus à la volée
On modifie le contenu du paquet en remplaçant des octets dans les données au format hexadécimal (section **Data**). La ligne **SEARCH** indique la valeur à chercher dans un octet précis et la ligne **MODIFY** indique la valeur à écrire en remplacement :
![image](https://user-images.githubusercontent.com/9498543/158707895-9064b475-503b-4781-b619-af6f307448a2.png)
