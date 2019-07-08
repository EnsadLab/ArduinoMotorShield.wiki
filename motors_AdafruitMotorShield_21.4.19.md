
## Résumé

TEST: servos + steppers avec gui minimale et console midi. Utilisation de l'adafruit motor shield.

- il faut tester d'autres servos pour voir à quel point c'est pas très fiable!
- mais globalement, on a vraiment un problème quand on veut contrôler deux servos en parallèle. Est-ce que la servo shield résoud le problème?
- avec les steppers, il y a pas de soucis!
- petite latence cela dit lorsqu'on force sur le midi

## servomotors

Pour rappel, les valeurs pour les servos vont de 0 à 180. (avec la librairie servo de Arduino)

### servomoteurs standards

_Modelcraft MC-410_

Ne répond pas aux valeurs lorsqu'elles sont trop petite ou trop grande.
En mode GUI, l'envoi des commandes fait planter la communication.
En mode standalone:
- test 1: mode random au niveau de la position et au niveau des intervalles entre commandes.
=> tellement random qu'on arrive pas à voir ce qui "marche" pas et ce qui est effectivement "random".
- test 2: deux servomoteurs qui à intervalle de une seconde veulent atteindre la même position
```C
int fakeValues[] = {0,70,40,90,100,20,170,50,70,20,180}; 
```
les deux moteurs sont parfois synchrones, mais pas toujours et impossible de descendre en dessous de 1000ms(1s) entre chaque envoi de commande.
- test 3: les deux moteurs alternent entre deux positions à intervalle de une seconde. 
```C
int fakeValues[] = {40,140};
```
Même là, cela ne fonctionne pas. Ils restent synchrones, mais s'arrêtent de fonctionner pendant 2-3 secondes, puis continuent à nouveau de fonctionner.

J'ai essayé de descendre en dessous de 1s d'intervalle, mais en dessous de 500ms, ça fait un peu n'importe quoi.

```C
const int DELAY_TIME = 500;
```

COMMENTAIRES: les tests ont été effectués avec deux servomoteurs en parallèle. 

=> AVEC UN SERVOMOTEUR, c'est complètement autre chose. ON PEUT ALTERNER AVEC DU 100ms. Pas de soucis. ET EN MODE GUI avec du midi, ça répond bien aussi. Il y a une petite latence parfois si on force à fond sur le midi.

### servomoteurs à rotation continue

_Feetec FS5103R_

- test 1(à nouveau avec deux servos): mode Gui - chez moi, cela a bien fonctionné. J'ai bien bougé les moteurs pendant plusieurs minutes avec le midi, pas de gros soucis en vue. A part que évidemment, c'est pas du tout précis. A noter qu'il faut aussi calibrer "à la main avec un tournevis" la position zéro, donc la valeur 90 pour arduino.

- test 2: mode standalone. Comme ça marchait assez bien avec la gui, j'ai repris le test 3 (plus haut)en mettant 100ms comme intervalle et en fait, ça marche pas du tout. Les servomoteurs alternent bien entre deux vitesses, mais n'arrivent pas du tout à maintenir l'intervalle. Par contre, quand je branche qu'UN servomoteur,ça "marche". Dur cela dit d'arriver à estimer si c'est effectivement du 100ms, mais ça va relativement vite.

BREF, brancher UN servomoteur, qu'il soit servo ou continu "fonctionne" plus ou moins, avec les limitations du matériel. Par contre, avec deux, ça commence à foirer, surtout avec les servomoteurs modelcraft que j'ai testé. Avec les feetec, ça allait mieux. Problème de la libraire arduino? Message/fonction bloquant/e? Ou trop de messages? Mais quand on est en mode standalone, aucun message n'est envoyé. Pas assez de courant?

Ca serait intéressant de tester avec le shield PWM. A mon avis, on aura pas ce genre de problèmes. La librairie utilisée est aussi différente.

### Tests standalone - servos et steppers

_Nema stepper 16HS13-0404S ET stepper SY35ST26-0284A_

Alors les steppers alternent bien à 100ms(en mode vitesse), seul ou quand un autre servomoteur (à rotation continue) est branché. Lorsqu'on rajoute un deuxième servomoteur à rotation continue, ça bloque. Lorsqu'à la place du servo à rotation continue, on met un servo standard, ça bloque. Ca donne vraiment l'impression que la librairie servo utilise des appels bloquant pour les servos standards... étrange.

### Tests GUI - servos et steppers
Pareil que pour le mode standalone. Juste qu'avec le midi, lorsqu'on slide, les steppers accrochent un peu. Mais dans l'absolu, il faut voir comment on veut les contrôler. Avec quels outils. Car à la place d'envoyer un crescendo de vitesse à toute allure, on pourrait aussi donner une accélération. Possible avec la librairie accel.

## steppers

Contrôler les steppers depuis la gui avec le midi fonctionne bien. Les mouvements sont super fluides et précis. Un peu de latence si on force sur le midi.
J'ai fait des tests en standalone côté arduino, mais je conseillerai plutôt de tester les steppers depuis la gui.
Si on change de mode => dans arduino, il faut changer la valeur du boolean à "true" si on veut utiliser la vitesse:
```C
bool velocity_mode = false;
```