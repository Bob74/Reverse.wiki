# Exemple : Wow serveur officiel (Octobre 2014)
Un chunk de fichier ADT (fichier contenant le terrain) dont chaque point a été mis à la même hauteur.  

Recharger les graphismes du jeu (en passant en low, puis high) et la carte est rechargée, affichant la modification en jeu :  
![WoWScrnShot_061014_223848](https://user-images.githubusercontent.com/9498543/158701253-610849a9-6441-488a-b4f0-0b586a3c9ec2.jpg)

Pour ça j'ai ouvert le fichier ADT extrait du jeu et retrouvé les coordonnées des points constituant les sommets du maillage du terrain. J'ai ensuite recherché ces points en mémoire et les ait tous écrasés avec la même valeur. De mémoire j'avais préparé une version modifiée du fichier ADT avec tous les points remplacés que j'ai ensuite copié/collé en mémoire pour écraser la totalité du fichier en une fois.

# Exemple : StarforgeTools
> On notera que Starforge est un jeu **Unity** (donc .Net) et qu'il aurait été beauuuuucoup plus facile de le modder en éditant son code directement avec un [outil adapté](https://github.com/Bob74/Reverse/wiki/.Net-Framework), mais je ne le savais pas encore...

### Contexte concernant le jeu
Starforge était un jeu non terminé fait par des arnaqueurs, certes. Mais il était un bon terrain de jeu pour pratiquer le Memory Editing par recherche de patterns.  
Le jeu était en version Alpha et principalement solo (le multi étant extrêmement instable) mais il n'avait pas encore de mode créatif ! (sachant que l'exploration et la construction étaient réellement les deux seules choses que l'on pouvait faire)

C'est là que l'idée de triturer la mémoire du jeu pour essayer de bloquer les dépenses de ressources est née et a donné naissance à : https://github.com/Bob74/StarforgeTools

Les fonctionnalités à implémenter étaient :
  * Ressources infinies (pouvoir tout crafter sans rien dépenser)
  * Blocks infinis (ne pas dépenser nos blocks lorsqu'on les poses)

### Bon, comment on procède ?
Avec mes connaissances du moment, le réflexe a été de sortir [Cheat Engine](https://github.com/cheat-engine/cheat-engine) et de rechercher l'adresse mémoire dont la valeur contenait le nombre de blocks que je pouvais poser.  

Après avoir trouvé la valeur, je pouvais la figer (fonction très pratique de Cheat Engine qui vient réécrire la valeur en permanence à l'adresse mémoire) et l'augmenter. En regardant depuis quels instructions l'adresse mémoire était écrite, j'ai pu retrouver le code qui faisait le décrément de la valeur depuis Cheat Engine.  

A partir de là, on peut patcher le code du jeu chargé en mémoire en remplaçant les instruction processeur (toujours via Cheat Engine, cet outils est magique).

Les instructions responsables du décrément de mes blocks était la suivante :
`mov [eax+18],ecx` (= `89 48 18` en hexadécimal)
En les remplaçant (patchant) par des instructions qui ne font rien, on empêche le décrément :
`nop nop nop` (= `90 90 90` en hexadécimal)

Quand on arrive ici, on est déjà très content mais ce n'est pas suffisant. Les adresses mémoire changent à chaque lancement de programme et c'est hors de question de se retaper toute cette recherche manuelle à chaque fois.  

### Comment faire pour retrouver nos valeurs à chaque lancement
Les gens qui savent utilisent les pointeurs pour accéder à la variable identifiée de façon sûre même après avoir relancé le programme. Le pointeur trouvé amène dynamiquement vers l'emplacement mémoire qui contient notre variable.  

Bon moi, je ne savais pas...

### Mais quand on est trop nul pour les pointeurs ?
Ben on y va à la bourrin !  

Le code (en langage assembleur) d'un programme chargé en mémoire peut être lu. Précédemment on a trouvé les instructions qui décrémentaient les blocks quand on les posait. Donc on peut automatiser une recherche des instructions assembleurs dans la mémoire du processus pour retrouver automatiquement l'instruction que l'on veut patcher. C'est là qu'intervient la recherche mémoire par patterns !  

Ça consiste à rechercher une suite d'instructions assembleur au format hexadécimal dans la mémoire.  
L'inconvénient, c'est que si on recherche une suite d'instruction trop petite, on va en trouver plusieurs (et oui, des décréments dans un jeu, y'en a partout).  
Si à l'inverse on prend trop de données, on risque de ne trouver aucun résultats car la mémoire, ça bouge et d'un lancement à l'autre les données ne seront pas toutes au même endroit. Il faut arriver à prendre suffisamment de données pour identifier de manière unique le code que l'on veut patcher et suffisamment peu pour qu'il soit le même à chaque recherche (par exemple, le décrément se trouvant sûrement dans une fonction, on essaye de ne pas prendre d'instructions assembleur en dehors de la fonction. Ce n'est pas chose facile car l'assembleur ne facilite pas du tout la lecture, le plus simple est d'essayer).  

Enfin il faut noter que les bibliothèques permettant de chercher des données en mémoires de cette manière permettent souvent d'utiliser des jokers. Une chaîne qui ne bouge pas d'un lancement à l'autre n'est pas nécessaire si on peut se permettre de jokeriser certains octets.


Du coup, j'ai pris des instructions avant et après celles qui m'intéressent pour créer mon pattern :
> 83 C4 10 89 45 F4 8B 4D F4 8B 45 F8 _**89 48 18**_ EB 0D  
> Notez que les fameuses instructions à patcher sont présentes dans le pattern de recherche

Une fois trouvée, les 3 octets responsables des instructions de décréments sont écrasés par 3 octets ne faisant rien.  
En VB (en utilisant la bibliothèque BlackMagic qui ne semble plus être trouvable de nos jours), ça se traduit comme ça :
```vb
' Constantes "Infinite Blocks"
Public Const infBlockFunc1Pattern As String = "83 C4 10 89 45 F4 8B 4D F4 8B 45 F8 89 48 18 EB 0D"
Public Const infBlockFunc1ADD As Integer = 12               '0C (h)         -> Adresse du "mov [eax+18],ecx"

Public infBlockFunc1ORG As Byte() = {137, 72, 24}           '89 48 18 (h)   -> mov [eax+18],ecx
Public infBlockFunc1MOD As Byte() = {144, 144, 144}         '90 90 90 (h)   -> nop
```

```vb
Dim result As New ArrayList
Dim memStart As IntPtr = "&h06FFFFFF"
Dim memStop As IntPtr = "&h7FFFFFFF"

' Detection : Infinite blocks
' -----------
Try
    result = ScanForPattern(memStart.ToInt32, memStop.ToInt32, infBlockFunc1Pattern)
Catch ex As Exception
    ' Valeur introuvable (plage d'adresses non allouée / Pb syntaxe pattern ?)
    MsgBox(ex.ToString, MsgBoxStyle.Critical + MsgBoxStyle.OkOnly, "Critical error")
End Try

If result.Count Then
    adrInfBlockFunc = result.Item(0)
    ' adrInfBlockFunc contient l'adresse du début de notre pattern
End If
```

Puis on patch :
```vb
' L'objet `Starforge` est l'instance de la lib BlackMagic

' Ecriture du patch
StarForge.WriteBytes(adrInfBlockFunc + infBlockFunc1ADD, StarForgeToolsFunc.infBlockFunc1MOD)

' Ecriture du code d'origine
StarForge.WriteBytes(adrInfBlockFunc + infBlockFunc1ADD, StarForgeToolsFunc.infBlockFunc1ORG)
```