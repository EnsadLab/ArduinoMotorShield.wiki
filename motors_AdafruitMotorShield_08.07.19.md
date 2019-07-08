### Résumé
* A priori, pas de soucis à avoir en parallèle 1 stepper et deux DCs. 2 steppers, j'avais aussi déjà testé. Pas de soucis. 4 DCs, pas testé, mais j'ai assez confiance. Il y a pas de raisons que ça ne joue pas.
* Le prob vient plutôt quand on connecte des servos. A voir en dessous. Mais en gros, j'ai avec ce que j'ai sous la main quand même pu faire tourner 2 servos, 1 stepper et 2 DCs en parallèle depuis la GUI/midi. Cela dépend des servos qu'on utilise!!
* J'ai testé qqes minutes. Une fois qu'on a d'autres servos, il faudra pousser les tests plus loin.
* Suivant ce qu'on fait, il faut s'attendre à un peu de latence. A observer et voir comment on résoud le problème si c'est nécessaire. Dans une prochaine étape.

### Setup
setup de base: 
* stepper Nema ID 2 (M1-M2)
* DC(jaune, à moi) ID 6 (M3)
* DC(jaune, à moi) ID 7 (M4)

L'alim du câble arduino-usb m'a suffi, donc je n'ai pas eu besoin d'alim externe. On a sans doute plus de torque avec une alim externe. Et j'ai mis le capuchon si jamais. Mais à priori, dans ce cas, ça ne devrait pas faire de différence. => A tester.

Tests:

* les trois marchaient bien en parallèle depuis GUI/midi puis j'ai connecté le servo Fiitech à rotation continue FS5103R, et les autres ne marchaient plus. Communication GUI/midi avec arduino ou le problème vient de la carte?
* j'ai redémarré la gui processing et ça a marché qqes minutes.
* j'ai essayé avec le petit servo bleu à rotation continue Fiitec FS90R pendant plusieurs minutes et avec celui-là, c'était bon. Débrancher/rebrancher sur le pin9 et le pin10, contrôle midi pendant plusieurs minutes et là, pas de soucis.
Par contre, suivant ce qu'on fait, il faut s'attendre à un peu de latence.
* test avec petit servo bleu ET modelcraft (servo standard) MC-410. Alors dès que j'allais au delà de certaines valeurs que le modelcraft n'arrive apparemment pas à gérer, pareil que pour le Fiitech noir à rotation continue, plus rien ne réagissait. => prob de comm ou prob de la carte?
En respectant les valeurs que modelcraft arrive à supporter, j'ai pu faire tourner via GUI/midi les deux servos, le stepper et les deux DCs. Mais à retester plus longuement quand on aura d'autres servos. J'en ai pas d'autres sous la main en ce moment.
Ca serait intéressant de voir si les moteurs fiitech noirs que j'utilisent fonctionnent aussi si mal avec la servo shield, car je ne me rappelle pas avoir eu des soucis à l'époque. Et j'utilisais 20 moteurs en même temps.