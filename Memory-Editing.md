
La mémoire du processus contient tout ce qui est utilisé par le programme.

## Exemple : Wow (Octobre 2014)
Un chunk de fichier ADT (fichier contenant le terrain) dont chaque point a été mis à la même hauteur.  

Recharger les graphismes du jeu (en passant en low, puis high) et la carte est rechargée, affichant la modification en jeu :  
![WoWScrnShot_061014_223848](https://user-images.githubusercontent.com/9498543/158701253-610849a9-6441-488a-b4f0-0b586a3c9ec2.jpg)

## Exemple : StarforgeTools
> On notera que Starforge est un jeu **Unity** (donc .Net) et qu'il aurait été beauuuuucoup plus facile de le modder en éditant son code directement avec un [outil adapté](%5BDot-Net-Framework%5D-Outils), mais je ne le savais pas encore...

Starforge était un jeu non terminé fait par des arnaqueurs, certes. Mais il était un bon terrain de jeu pour pratiquer le Memory Editing par recherche de patterns.  
Le jeu était en version Alpha et principalement solo (le multi étant extrêmement instable) mais il n'avait pas encore de mode créatif ! (sachant que l'exploration et la construction étaient réellement les deux seules choses que l'on pouvait faire)

C'est là que l'idée de triturer la mémoire du jeu pour essayer de bloquer les dépenses de ressources est née et a donné naissance à : https://github.com/Bob74/StarforgeTools

Les fonctionnalités à implémenter étaient :
  * Ressources infinies (pouvoir tout crafter sans rien dépenser)
  * Blocks infinis (ne pas dépenser nos blocks lorsqu'on les poses)

```vb
    ' Constantes "Infinite Blocks"
    Public Const infBlockFunc1Pattern As String = "83 C4 10 89 45 F4 8B 4D F4 8B 45 F8 89 48 18 EB 0D"
    Public Const infBlockFunc1ADD As Integer = 12               '0C (h)         -> Adresse du "mov [eax+18],ecx"

    Public infBlockFunc1ORG As Byte() = {137, 72, 24}           '89 48 18 (h)   -> mov [eax+18],ecx
    Public infBlockFunc1MOD As Byte() = {144, 144, 144}         '90 90 90 (h)   -> nop


    ' Constantes "Unlimited Resources"
    Public Const infResFuncPattern As String = "75 09 8B 47 08 03 45 10 89 47 08 43"
    Public Const infResFuncADD As Integer = 0               '0 (h)      -> Adresse du "jne"

    Public infResFuncORG As Byte = 117                      '75 (h)     -> jne
    Public infResFuncMOD As Byte = 116                      '74 (h)     -> je
```