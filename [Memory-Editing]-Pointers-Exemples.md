# Exemple d'utilisation de pointeurs pour retrouver une valeur après chaque lancements d'un programme
> But : retrouver la variable contrôlant le FOV sur The Last Of Us part 1 (version 1.1.5.0)

On lance le jeu, on démarre Cheat Engine et c'est tipar.

## Recherche de la valeur contrôlant le FOV

> On fait la recherche en étant en jeu pour se simplifier la vie car on aura la possibilité de changer le FOV en jeu pour nous aider dans notre recherche.

On va faire une recherche classique de valeur dans Cheat Engine :
- Il y a de grandes chances que le FOV soit un `float` pour avoir un minimum de flexibilité (pouvoir avoir 75.5 de FOV par exemple). Il y a peu de chances que ce soit un double car ça serait ridiculement précis pour le besoin
- Le FOV est certainement plus grand que 0.0

<img alt="Paramètres de recherche Cheat Engine" src="https://github.com/user-attachments/assets/fa53349c-68dc-49eb-9599-4d57f45f4a43" />

Je fais une seconde passe en enlevant tout ce qui est plus grand que 1000 (je me laisse un peu de marge car on ne sait pas réellement ce que le jeu utilise comme valeur pour son FOV, c'est peut être une autre unité que les °)

Maintenant on va commencer la partie rébarbative. On va dans les options et on modifie le slider de FOV.

<img alt="Slider de FOV en jeu" src="https://github.com/user-attachments/assets/331cd3ba-b782-4fd2-a402-4f8011ac046a" />

⚠️ **Attention :** le FOV ne s'applique réellement qu'après être revenu en jeu, il faudra donc :
- Appliquer la modification
- Revenir jusqu'en jeu (on voit le FOV changer à ce moment)
- Faire notre recherche dans Cheat Engine de type `Increased value` ou `Decreased value` (suivant si on a augmenté ou réduit le FOV)
- Rouvrir le menu des options et ainsi de suite

A un moment vous commencerez à trouver des valeurs qui fleurent bon le FOV :

<img alt="Valeurs prometteuses" src="https://github.com/user-attachments/assets/a2532182-e6a6-44f4-bce7-d0fce726a785" />

Quand vous commencez à ne plus avoir beaucoup de valeurs possibles (je dirais < 100), vous pouvez vous permettre de toutes les ajouter à votre liste d'adresses, les trier par valeurs et supprimer toutes celles qui ne vous intéressent pas :

<img alt="Tris des valeurs" src="https://github.com/user-attachments/assets/f75403d7-b35d-41be-b8cd-6130986dfdd8" />

Testez ensuite de modifier les valeurs de chaque adresses restantes pour trouver celle qui agit réellement sur le FOV. **Testez des valeurs cohérentes (par exemple entre 60 et 120) pour éviter un crash du jeu et avoir à tout refaire !**

⚠️ **Si aucune valeur ne fonctionne** : peut être avez-vous dégagé la bonne valeur au cours de votre recherche (ça m'est arrivé plusieurs fois, je penche pour un de mes filtrages un peu agressif..). Si vous avez au moins une valeur qui correspond au FOV, même si vous ne pouvez pas la modifier, servez-vous en pour faire une **nouvelle recherche** par `Exact value`, ça sera beaucoup plus rapide cette fois-ci car vous aurez juste à chercher la même valeur que la variable trouvée précédemment.

<img alt="Recherche par valeur exacte" src="https://github.com/user-attachments/assets/25503859-62ce-4d20-bec8-12088d70c34e" />

_Par exemple ici je n'avais trouvé que 4 variables alors qu'en cherchant par valeur j'en ai 6_

A ce stade vous devriez avoir une valeur (et donc une adresse) qui permet de modifier le FOV.

Note : si vous pouvez modifier le FOV mais qu'il revient à la normale dès que vous quittez le menu, on verra ça un peu plus tard. Considérez que si visuellement le FOV bouge, c'est la bonne adresse.

## Pouvoir retrouver la valeur après avoir quitté le jeu

### Générer la pointermap

Pour ça on va utiliser [les pointeurs](https://github.com/Bob74/Reverse/wiki/[Memory-Editing]-Pointers) (mais ceux là sont sympas). On va commencer par demander à Cheat Engine de générer une map des pointeurs que l'on pourra utiliser ensuite.

<img alt="Génération de la pointermap" src="https://github.com/user-attachments/assets/143aeadc-2619-4d01-92ad-ec936161c078" />

⚠️ **Attention :** la génération cette map va **temporairement** prendre plusieurs giga-octets (~5Go) sur votre disque, assurez-vous d'avoir de la place pendant la génération. Après ça, la carte en elle même ne pèsera qu'une centaine de Mo

Donnez le nom que vous voulez au fichier, assurez-vous juste d'être capable de le retrouver pour l'étape suivante.

Patientez quelques minutes le temps que la génération se termine (la fenêtre de génération va se fermer toute seule).

### Chercher les pointeurs

Cette fois-ci on lance la recherche de pointeurs sur l'adresse voulue :

<img alt="Recherche de pointeurs" src="https://github.com/user-attachments/assets/6458c3a2-afeb-4e12-95b9-dd08b45c6297" />

On fourni la pointermap créée juste avant à la recherche :

<img alt="Pointerscan options" src="https://github.com/user-attachments/assets/b6df611f-8edc-4158-9035-8afa55c41f07" />

__J'ai peut être des options différentes mais ça devrait fonctionner avec les options par défaut.__

On indique un fichier pour enregistrer le résultat du scan et c'est partie !

<img alt="Pointerscan résultats" src="https://github.com/user-attachments/assets/6b1ba34f-8ed5-49e3-9954-8d4967b6b0e3" />

Alors... il y a du monde.

Si vous avez suivi les petits rappels sur [les pointeurs](https://github.com/Bob74/Reverse/wiki/[Memory-Editing]-Pointers), vous devriez vous dire qu'un objet aussi important que la caméra ne devrait pas se trouver très très loin dans le code. Donc on va trier cette liste pour avoir les résultats avec le moins de sauts (offset/pointeur) en premier. Pour ça, on clique sur la dernière colonne d'offset :

<img alt="Tris des résultats" src="https://github.com/user-attachments/assets/4a047775-9588-4f41-a42f-91960c827317" />

Ça va prendre plusieurs minutes pour trier mais ça vaut la peine d'attendre...

<img alt="Résultats triés" src="https://github.com/user-attachments/assets/ba17938b-370f-4399-9418-a2d830934877" />

Là c'est BEAUCOUP mieux et ça fait beaucoup moins peur.

On va juste récupérer toutes les valeurs qui ont le moins d'offsets possibles car ce sont celles qui ont le plus de chances de ne pas bouger après un nouveau lancement.

Je vous conseille de vous limiter à ce lot d'adresses :

<img alt="Adresses à tester" src="https://github.com/user-attachments/assets/46b5fed6-519f-43a7-971e-632930beac68" />

ℹ️ Note : Si vous devez refaire un scan après avoir fermé le jeu, vous **devrez refaire une pointer map** avant de relancer une recherche de pointeurs.

Maintenant qu'on a notre liste d'adresse avec pointeurs, on serre les doigts, on croise les fesses et on relance le jeu.

<img alt="Les survivantes" src="https://github.com/user-attachments/assets/a0af9b3a-eca4-4299-9ea7-b60d5fbe3154" />

On voit que dans la bataille, deux adresses ont survécus, et on est heureux ☺️

Les deux adresses utilisent des chemins différents pour cibler la même variable, on peut garder l'une ou l'autre sans distinction (ou les deux si vous êtes parano comme moi).

# COOL ! Mais moi le FOV se reset dès que je quitte le menu !!

Alors, oui, bon...

Ça veut dire que quelque chose vient écrire la valeur que le FOV est sensé avoir pendant que le jeu tourne (certainement à chaque frame, ça doit faire partie de la pipeline de rendu de la scène).

On peut ruser en empêcher le jeu de réécrire la variable.

Pour ça on va chercher qui écrit dans la variable :

<img alt="Trouver qui écrit à cette adresse" src="https://github.com/user-attachments/assets/b9810898-be78-4a4e-b6eb-1c6afe0bbd51" />

On accepte d'attacher le debugger de Cheat Engine au processus.

Si vous avez déjà trouvé votre pointer, une fenêtre supplémentaire va s'afficher :

<img alt="Qui écrit au contenu du pointeur" src="https://github.com/user-attachments/assets/7c5f11ef-0569-4412-a250-17092fddf11b" />

On indique que l'on veut savoir qui écrit dans la valeur à l'adresse indiquée par le pointeur (et non pas qui écrit le pointeur en lui même).

Pas besoin de faire tourner le scan très longtemps, on le tient le saligaud :

<img alt="Ecriture du FOV en jeu" src="https://github.com/user-attachments/assets/b65388fd-b85f-43e9-8fef-72564ae01783" />

On affiche la vue [désassembleur](https://github.com/Bob74/Reverse/wiki/Memory-Editing#m%C3%A9moire-et-code-assembleur).

> ℹ️ La vue désassembleur : elle nous montre le code du jeu (code assembleur interprété par le processeur). Ici on peut suivre le déroulé du code (mais bon courage) et surtout modifier les instructions assembleur pour changer le comportement du programme

<img alt="Désassembleur" src="https://github.com/user-attachments/assets/76399cad-283a-407a-b941-95cddd424cbe" />

La fenêtre qui s'affiche nous montre le code assembleur et a déjà pré-sélectionné notre coupable. On va le rendre inoffensif en remplaçant son code par du code qui ne fait rien (il y a une instruction assembleur pour ça : `nop` (code hexa 0x90)) :

<img alt="NOP NOP NOP NOP" src="https://github.com/user-attachments/assets/23bf014b-33e2-4d88-9281-43665a4a4db0" />

Et voilà ! A partir de maintenant nous sommes les seules à écrire dans cette variable.

<img alt="FOV 160" src="https://github.com/user-attachments/assets/1812d998-6fb5-4ad8-bb61-807446fe959e" />
