# Commandes RS-232

## Quartier
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_quartier.png)
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_adaptateur_usb_ttl.png)
### Commandes propres aux quartiers
#### POKE
| | |
|---|---|  
| **Description** | Chaque quartier peut être questionné pour voir s'il est présent ou non. |  
| **Syntaxe** | `POKE<xx>` |  
| **Paramètres** | xx : Un ID valide est un nombre décimal de 1 à 99. Doit toujours avoir 2 chiffres (01 au lieu de 1). |
| **Retourne** | `OK`si le quartier existe, rien sinon. |
| **Exemple** | `POKE23` Vérifie l'existance du quartier `23`<br>`OK` Le quartier 23 existe.

#### SETQxx
Chaque quartier doit posséder son numéro d’identification (ID). Cette adresse est par défaut 00. Pour changer l'adresse, il faut :  
1. Appuyer et maintenir le bouton du quartier (image ci-dessous). Le quartier envoie une requête de changement de ID : `BPQ<xx>`, où xx est le numéro de quartier actuel.
2. Envoyer la commande `SETQ`
3. Relâcher le bouton  
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_quartier_bouton.png)  

| | |
|---|---|  
| **Description** | Assigne un ID à un quartier |  
| **Syntaxe** | `SETQ<xx>` |  
| **Paramètres** | xx : Un ID valide est un nombre décimal de 1 à 99. Doit toujours avoir 2 chiffres (01 au lieu de 1). |
| **Retourne** | `ID=<aa>` si l'assignation a fonctionné, aa devrait correspondre à la valeur de paramètre de la commande envoyée. |
| **Exemple** | `SETQ03` Commande qui assigne le ID `03` au quartier dont le bouton est pressé. |

#### POKExxQ
| | |
|---|---|  
| **Description** | Connaître les quartiers raccordés à un quartier donné. |  
| **Syntaxe** | `POKE<xx>Q` |  
| **Paramètres** | xx : Un ID valide est un nombre décimal de 1 à 99. Doit toujours avoir 2 chiffres (01 au lieu de 1). |
| **Retourne** | `N<aa>,S<bb>,E<cc>,W<dd>` où aa, bb, cc et dd sont les ID des quartiers respectivement au nord, au sud, à l'est et à l'ouest du quartier questionné.  |
| **Exemple** | `POKE06Q` Commande qui demande les voisins du quartier `06`<br>`N01,S,E,W` Le quartier `01`est situé au nord du quartier `06`|

## Terrain
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_terrain.png)
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_shield_bouton.png)
### Commandes propres aux terrains
#### POKExxJyy
| | |
|---|---|  
| **Description** | Questionner une des 36 prises audio sur un quartier |  
| **Syntaxe** | `POKE<xx>J<yy>` |  
| **Paramètres** | xx : Un ID valide est un nombre décimal de 1 à 99. Doit toujours avoir 2 chiffres (01 au lieu de 1).<br>yy : Numéro de la prise audio à questionner. Nombre décimal de 1 à 36. Doit toujours avoir 2 chiffres (01 au lieu de 1) |
| **Retourne** | La LED dans la prise audio questionnée est allumée pendant une seconde.<br>`OK` : si la prise est vide<br>`JACK <yy> SAYS :<aa>` si un terrain est présent, où yy confirme la position du terrain et aa indique l'accessoire installé sur le terrain :<br> - `00` : Rien<br> - `01` : Accessoire I2C (JVM Duino)<br> - `02` : Route<br> - `03` : Mur led<br> - `04` : Module I2C inconnu<br> - `05` : Entrées digitales (shield bouton) |
| **Exemple** | `POKE02J24` : Commande qui demande au quartier `02` ce qui est présent sur le prise `24`. <br>La réponse `JACK 24 SAYS :02` indique que la prise 24 est occupée par un terrain équipé d'une route.|
#### SETJxxyyzzaa

## Mur Led
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_murled.png)
### Commandes propres aux murs LED
####SETJxxyyzza1
Jxx : prise 1/8 à assigner le data (1-36), si xx=00, le data sera envoyé à toutes les prise 1/8 jack. Cela est utile si on veut par exemple éteindre tout les accessoires ou assigner la même fonction à tout les pcb terrains d’un seul coup.
Yy= quartier à qui s’adresse la fonction,  00-99
Zz=mode
Aa=fct, a1 (nible de poids faible=1, celui de poids fort identifie le mode)
 		a=0-4
Mode actifs :
01 All off
		11 all on
		21 random
		31 none (tbd)
		41 caractères

#### RANDOM
le mode random permet d’afficher de façon aléatoire divers leds, avec vitesse et intensité variable.:
Exemple : SETJ 31 00 23 21 (cr)
jack 31			(byte1)
quartier 00		(byte2)
vitesse  2	(21)	(byte3h)  (min 0 max 3)
intensité 3	(03)	(byte3l)  (min 0 max 3)
FCT : random 	(21)	(byte4h)  (min 0 max 3)
pour mur led 	(21)	(byte4l)

#### Envoi de CARACTERES
Exemple : SETJ 31 00 0A 41 (cr)
jack 31
quartier 00
caractère : 0A, le caractère A sera envoyé au mur et traité comme tel
FCT : caractère 	(41)
pour mur led 	(41)


## Routes (I, L, T, X)
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_route_i.png)
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_route_l.png)
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_route_t.png)
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_route_x.png)
SETJxxyyzzaa (cr)
Xx= identification du pcb terrain (01-36) sur laquelle la route est enfichée
Yy= quartier à qui s’adresse la fonction,  00-99
Zz=voie
Aa=fct de la route

•	fonction « initier une nouvelle voiture »
si fonction « aa » =0x02, point d’entrée routes, en hex, mis en format binaire, chaque bit correspond à une voie sur un pcb route, worst case le pcb route en croix X, il y aura 8 points d’entrée de route. Normalement ce byte est transféré tel quel au terrain direct.

contenu du byte zz assigné aux voies:
TABLE DES VOIES
00000001 1iere voie (01h)
00000010 2iem voie (02h)
00000100 3iem voie (04h)
00001000 4iem voie (08h)
00010000 5iem voie (10h)
00100000 6iem voie (20h)
01000000 7iem voie (40h)
10000000 8iem voie (80h)

Exemple :
SETJ31000102 (cr)
31 : la route sur le pcb terrain dans le jack #31 recevra la commande
00 : quartier 00
01 : voie 1 (voir table des voies plus haut)
02 : initier une nouvelle voiture sur une voie

Une voiture sera initiée sur la première voie du jack 31 du quartier 00

•	fonction de voie tournante

la fonction en aa « 3 » détermine si on veut forcer la route à tourner à son point d’intersection
03=tourne droite
30=tourne gauche

Exemple
SETJ31000103 (cr)

31 : la route sur le pcb terrain dans le jack #31 recevra la commande
00 : quartier 00
01 : voie 1 (voir table des voies plus haut)
03 : tourne droite

La voie 1 du jack 31 sur le quartier 00 tournera à droite

Si on désire cesser de faire tourner une route, simplement renvoyer la fonction mais avec le bit de la voie associé à 0
TBD amélioration à apporter, voir pour créer une fonction de « cancel la tournette »
Exemple :
SETJ31000003
31 : jack 31
00 : quartier 00
00 : aucune voie
03 fonction tourner droite
Aucune voie ne tournera à gauche, elle ira tout droit.


## Terrain custom / JVM Duino
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_JVM_Duino.png)
![](https://github.com/Elabore-inc/JVM-Python/blob/main/wiki/img/pcb_JVM_Duino_shield.png)