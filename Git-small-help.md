## petite aide github

* ouvres un terminal
* va dans le répertoire du projet
```
cd /Users/noro-fpa/Desktop/WORK\ WORK\ WORK/Ensadlab/misbkit/Arduino—MISBKIT/ArduinoMotorShield
```
* fais un
```
git status
```
Ca t'affichera des informations sur les éventuels fichiers modifiés et etc... Une bonne habitude à prendre. Mais t'as pas besoin de trop t'y attarder non plus.
* fait un 
```
git pull
```
Cette commande met à jour tes fichiers en local par rapport au projet sur le serveur.
S'il te met des messages d'erreurs, cela veut dire que tu as du modifier/ajouter/supprimer un répertoire/fichier. Dans ce cas, pour l'instant, copy-paste ton répertoire si tu veux conserver tes propres changements.
Puis, fais un
```
git stash
```
Et à nouveau un 
```
git pull
```
Là, ça devrait normalement être bon. En théorie, tu pourrais même récupérer tes changements, mais pour l'instant o n va faire comme cela. Puis, tu pourrais aussi avoir ta propre branche, si tu fais des changements que l'on veuille guarder sur le serveur. A voir dans un deuxième temps.