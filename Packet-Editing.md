## Exemple : Wow (Février 2010 - Event St-Valentin)

Modifier l'id de map envoyé par le serveur vers notre client pour savoir quelle carte charger.

| ID | Name |
| -- | ---- |
| 0 | Eastern Kingdoms |
| 1 | Kalimdor |
| 530 | Outland |
| 571 | Northrend |

_(Tableau incomplet des ID de map. Version complète ici : https://wowpedia.fandom.com/wiki/InstanceID)_

Le personnage se trouve à Hurlevent (carte Royaume de l'est, id 0) et le filtre remplaçait l'id 0 par l'id 1 (Kalimdor).  
On se retrouve donc avec les objets serveurs des Royaumes de l'Est (panneaux, chaises, caisses, joueurs, pnj, etc) car le serveur sait que l'on est là bas, et la carte de Kalimdor chargée sur notre client.

![WoWScrnShot_021710_012425](https://user-images.githubusercontent.com/9498543/158702887-ec71cc94-21b1-4e86-8c20-b49929eaf4aa.jpg)
![WoWScrnShot_021710_012430](https://user-images.githubusercontent.com/9498543/158703912-0df2f6ca-d881-4d81-b905-c0420d59cba9.jpg)
![WoWScrnShot_021710_013153](https://user-images.githubusercontent.com/9498543/158704944-e1f16ee5-aaf6-41a7-a0af-06e8500036e9.png)

On notera que notre jeu (client) nous affiche à Silithus car notre position réelle (à Hurlevent) se trouve aux même coordonnées que Silithus.