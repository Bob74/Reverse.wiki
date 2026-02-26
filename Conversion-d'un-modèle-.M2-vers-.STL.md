Conversion d'un modèle 3D issu du jeu World of Warcraft vers un format imprimable en 3D.

# Prérequis
- Commencer par télécharger le jeu dans sa dernière version (créer un compte d'essai gratuit si nécessaire) :
  - https://worldofwarcraft.com/fr-fr/start
- Wow Model Viewer dernière version impérativement :
  - https://wowmodelviewer.net/download/
- Blender :
  - https://www.blender.org/download/
- 3D Builder :
  - https://apps.microsoft.com/store/detail/3d-builder/9WZDNCRFJ3T6?hl=fr-fr&gl=FR
- WowHead (base de donnée d'objets dans Wow, permet de retrouver des items plus facilement que dans Wow Model Viewer) :
  - https://fr.wowhead.com/items

# Wow Model Viewer
## Utilisation
- Choisir un personnage (ou autre modèle 3D)
- Pour les personnages, prendre le nom qui se termine en **\_hd** et pas en **\_hd\_sdr** :  
![image](https://user-images.githubusercontent.com/9498543/170593812-51d62ef6-4cc0-420e-a08d-1fada7f3f21a.png)

## Export du modèle 3D
- Exporter le modèle au format **.obj** :  
![image](https://user-images.githubusercontent.com/9498543/170594226-e7c6311b-8b05-4c46-8cd4-eea4bc138b8d.png)


# Blender
## Utilisation

![image](https://user-images.githubusercontent.com/9498543/170595521-345dc47a-23d5-4bb8-9f8e-e0002d274771.png)

### Général
| Commande | Description  |
| -------- | ------------ |
| Clic molette | Tourner la caméra |
| Maj+Clic molette | Bouger la caméra |

### Mode Édition
| Commande | Description  |
| -------- | ------------ |
| Maj+Sélectionner | Ajouter à la sélection |
| Ctrl+Sélectionner | Soustraire à la sélection |


## Import du modèle
- Commencer par supprimer le cube qui est créé par défaut
- Importer le modèle 3D exporté auparavant :  
![image](https://user-images.githubusercontent.com/9498543/170594828-79c413c8-c781-4940-96b7-74a8ea04f854.png)

## Correction du modèle
- Le modèle peut avoir des problèmes suite à l'export, pour vérifier ça, on passe en mode édition (Edit Mode), on se met en type de sélection "Face", on clic sur une face du modèle et on la déplace :  
![image](https://user-images.githubusercontent.com/9498543/170597618-cb08aa87-bc60-4769-914c-52691e3220d8.png)
- Un exemple de modèle corrompu (les faces ne sont pas reliées en elles) : 
![image](https://user-images.githubusercontent.com/9498543/170598086-2aec0857-179d-4289-9cd7-decc41db7b56.png)
- Pour corriger ce problème : 
  - Passer en mode de sélection "Points"
  - Faire "A" (*Sélectionner tous les points*)
  - Faire "M" (*Merge vertices*)
  - Faire "B" (*By distance*)
- Un message devrait apparaître pour confirmer la fusion des points qui sont superposés :  
![image](https://user-images.githubusercontent.com/9498543/170599150-dfd44b28-22f0-417a-8309-6fbe51665360.png)
- On déplace une face pour confirmer qu'elle est bien attachée au reste :  
![image](https://user-images.githubusercontent.com/9498543/170599900-6edfe7e1-2888-402b-a5ad-b94f324d670a.png)

## Lisser le modèle
- Sélectionner les faces que l'on veut lisser (voir tout sélectionner avec la touche "A")
- Ici je choisi tout sauf le visage qui est déjà très détaillé
- Faire clic-droit -> "Subdivide"
![image](https://user-images.githubusercontent.com/9498543/170601856-2fa33bb1-d5b6-44a7-bfc4-3d8176d25c7a.png)
- Les options pour la division vont s'afficher en bas à gauche de l'écran :  
![image](https://user-images.githubusercontent.com/9498543/170602247-f9e311db-2e66-40d3-b571-e9b6b24a3e1f.png)
- Maintenant que le modèle a plus de faces, on peut les lisser (toujours avec les faces que l'ont veut lisser sélectionnées) :  
![image](https://user-images.githubusercontent.com/9498543/170602381-ccc5827d-6673-4294-b1db-928bb465ea28.png)
- "Mais ! Mon modèle est devenu tout dégueulasse en rendu !"  
![image](https://user-images.githubusercontent.com/9498543/170779132-b5543c74-6ed5-47d6-a508-857ec9a56daa.png)
- Alors déjà ça donne un style, et ensuite oui mais c'est facilement fixable ! Ce sont les normales des faces qui ne sont plus correctement alignées et donc le calcul des ombres se fait mal
  - Sélectionner toutes les faces du modèle
  - Menu "Mesh" -> "Normals" -> "Recalculate Outside"
  - Puis menu "Mesh" -> "Normals" -> "Set from faces"
![image](https://user-images.githubusercontent.com/9498543/170779954-bde3ff05-9698-4b16-a54f-d3f81caefc56.png)
- ~A noter que ceci ne gêne en rien pour l'impression, c'est seulement gênant dans les moteurs de rendu 3D qui ont besoin des normales pour calculer des effets~ EDIT : ⚠️ C'est bien un paramètre dont les slicer tiennent compte pour l'impression ! Il est important de corriger le sens des normales avant l'export.

- Résultat du lissage :  
![image](https://user-images.githubusercontent.com/9498543/170604627-b0ea1ebd-59da-4beb-8af3-159fdbe7f105.png)
![image](https://user-images.githubusercontent.com/9498543/170604608-c814097f-43dd-440c-9600-5fa6a89beb12.png)


## Exporter le modèle au format STL

Il faut maintenant exporter le modèle depuis Blender et l'importer dans 3D Builder pour qu'il soit préparé à l'impression et mis aux dimensions voulues

### Blender
![image](https://user-images.githubusercontent.com/9498543/170600367-8afa077b-8307-4dac-9baa-b437dadfef9f.png)

### 3D Builder
- Importer le modèle STL dans 3D Builder
- Cliquer sur le warning de correction du modèle qui apparaît en bas à droite :  
![image](https://user-images.githubusercontent.com/9498543/170893857-bdde1e03-1247-4af1-bcc5-a5a7a5c69b34.png)

Le modèle peut être déformé après la correction effectuée, vérifier s'il est toujours correct.

- Cliquer sur le modèle pour le redimensionner :  
![image](https://user-images.githubusercontent.com/9498543/170893829-beddaaa2-80cb-4ee0-943c-53e4c6eda80b.png)
- Une autre option intéressante du logiciel est de rendre le modèle creux :  
![image](https://user-images.githubusercontent.com/9498543/170893912-bae6ecdb-1d41-4e9b-9ed7-582f00d08667.png)



