# Exemple d'utilisation de pointeurs pour retrouver une valeur après chaque lancements d'un programme
> But : retrouver la variable contrôlant le FOV sur The Last Of Us part 1 (version 1.1.5.0)

On lance le jeu, on démarre Cheat Engine et c'est tipar.

## Recherche de la valeur contrôlant le FOV

> On fait la recherche en étant en jeu pour se simplifier la vie car on aura la possibilité de changer le FOV en jeu pour nous aider dans notre recherche.

On va faire une recherche classique de valeur dans Cheat Engine :
- Il y a de grandes chances que le FOV soit un `float` pour avoir un minimum de flexibilité (pouvoir avoir 75.5 de FOV par exemple). Il y a peu de chances que ce soit un double car ça serait ridiculement précis pour le besoin
- Le FOV est certainement plus grand que 0.0

<img width="397" height="401" alt="image" src="https://github.com/user-attachments/assets/fa53349c-68dc-49eb-9599-4d57f45f4a43" />

Je fais une seconde passe en enlevant tout ce qui est plus grand que 1000 (je me laisse un peu de marge car on ne sait pas réellement ce que le jeu utilise comme valeur pour son FOV, c'est peut être une autre unité que les °)

Maintenant on va commencer la partie rébarbative. On va dans les options et on modifie le slider de FOV.

<img width="914" height="86" alt="image" src="https://github.com/user-attachments/assets/331cd3ba-b782-4fd2-a402-4f8011ac046a" />

⚠️ **Attention : ** le FOV ne s'applique réellement qu'après être revenu en jeu, il faudra donc :
- Appliquer la modification
- Revenir jusqu'en jeu (on voit le FOV changer à ce moment)
- Faire notre recherche dans Cheat Engine de type `Increased value` ou `Decreased value` (suivant si on a augmenté ou réduit le FOV)
- Rouvrir le menu des options et ainsi de suite

A un moment vous commencerez à trouver des valeurs qui fleurent bon le FOV :

<img width="449" height="385" alt="image" src="https://github.com/user-attachments/assets/a2532182-e6a6-44f4-bce7-d0fce726a785" />

Quand vous commencez à ne plus avoir beaucoup de valeurs possibles (je dirais < 100), vous pouvez vous permettre de toutes les ajouter à votre liste d'adresses, les trier par valeurs et supprimer toutes celles qui ne vous intéressent pas :

<img width="1917" height="1105" alt="image" src="https://github.com/user-attachments/assets/f75403d7-b35d-41be-b8cd-6130986dfdd8" />

Testez ensuite de modifier les valeurs de chaque adresses restantes pour trouver celle qui agit réellement sur le FOV. **Testez des valeurs cohérentes (par exemple entre 60 et 120) pour éviter un crash du jeu et avoir à tout refaire !**

⚠️ **Si aucune valeur ne fonctionne** : peut être avez-vous dégagé la bonne valeur au cours de votre recherche (ça m'est arrivé plusieurs fois, je penche pour un de mes filtrages un peu agressif..). Si vous avez au moins une valeur qui correspond au FOV, même si vous ne pouvez pas la modifier, servez-vous en pour faire une **nouvelle recherche** par `Exact value`, ça sera beaucoup plus rapide cette fois-ci car vous aurez juste à chercher la même valeur que la variable trouvée précédemment.

<img width="860" height="756" alt="image" src="https://github.com/user-attachments/assets/25503859-62ce-4d20-bec8-12088d70c34e" />

_Par exemple ici je n'avais trouvé que 4 variables alors qu'en cherchant par valeur j'en ai 6_

A ce stade vous devriez avoir une valeur (et donc une adresse) qui permet de modifier le FOV.

Note : si vous pouvez modifier le FOV mais qu'il revient à la normale dès que vous quittez le menu, on verra ça un peu plus tard. Considérez que si visuellement le FOV bouge, c'est la bonne adresse.

## Pouvoir retrouver la valeur après avoir quitté le jeu

Pour ça on va utiliser [les pointeurs](https://github.com/Bob74/Reverse/wiki/[Memory-Editing]-Pointers) (mais ceux là sont sympas). On va commencer par demander à Cheat Engine de générer une map des pointeurs que l'on pourra utiliser ensuite.

<img width="573" height="597" alt="image" src="https://github.com/user-attachments/assets/143aeadc-2619-4d01-92ad-ec936161c078" />

⚠️ **Attention : ** la génération cette map va **temporairement** prendre plusieurs giga-octets (~5Go) sur votre disque, assurez-vous d'avoir de la place pendant la génération. Après ça, la carte en elle même ne pèsera qu'une centaine de Mo

Donnez le nom que vous voulez au fichier, assurez-vous juste d'être capable de le retrouver pour l'étape suivante.

Patientez quelques minutes le temps que la génération se termine.


