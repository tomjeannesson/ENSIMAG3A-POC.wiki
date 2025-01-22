# Projet objet connectés

## Description

L'objectif était de concevoir un échiquier connecté permettant de retranscrire une partie d'échecs en temps réel directement sur un site web, sans dépendre de services tiers. La partie peut ainsi être visualisée instantanément en ligne.

## Membres de l'équipe

\- Adame Abdelaziz  
\- Hugo Brucker  
\- Julian Coux  
\- Tom Jeannesson

## Table des matières

1. **Description**  
2. **Membres de l'équipe**  
3. **Problématique liée au projet**  
4. **Budget**  
5. **Scénario d’utilisation**  
   5.1. Imagination du plateau  
   5.2. Création du plateau  
6. **Fonctionnement technique**  
   6.1. Fonctionnement de la carte Arduino  
   6.2. Fonctionnement de la Raspberry Pi  
7. **Backend**  
8. **Visualisation sur le web**  
9. **Bilan du projet**  
   9.1. Introduction  
   9.2. Initiation au Hardware  
   9.3. Lien entre Hardware et Software  
10. **À améliorer**

## Problématique liée au projet

Aujourd’hui, il existe de nombreuses applications web qui permettent aux joueurs de se défier en ligne. Il y a également une multitude de sites qui diffusent et commentent les compétitions d'échecs. Toutefois, ces outils ne permettent pas de relier directement le jeu physique au jeu virtuel. De plus, pour la retransmission de parties, on est obligé de filmer la partie pour la reproduire sur un échiquier 2D. Une automatisation améliore les délais et la fluidité de retransmission.

Nous avons donc choisi de répondre à cette problématique en créant un lien entre le monde réel et le monde virtuel des échecs. L’idée centrale de notre projet repose sur un échiquier connecté capable de transmettre en temps réel les positions des pièces. Cette innovation permet de suivre les déplacements directement via une interface web, offrant ainsi plusieurs avantages :

* **Un suivi instantané des parties physiques** : chaque mouvement est automatiquement capturé et affiché en ligne.  
* **Un historique complet des déplacements** : les joueurs peuvent revenir sur les parties jouées pour les analyser.  
* **La détection automatique d’éventuels déplacements illégaux** : le système alerte en cas de non-conformité avec les règles.  
* **L'identification automatique de la fin de partie** : le système reconnaît les situations comme l'échec et mat ou la nulle.

Pour ce projet, nous avons décidé de créer une première version prototype de l’échiquier connecté en réduisant la taille du plateau à 2x2 cases. Ce choix vise à minimiser les coûts matériels et la complexité technique tout en nous permettant de valider les concepts de base.

Cette réduction d’échelle nous permet également de concentrer nos efforts sur le développement des capteurs de présence intégrés, de la communication entre le plateau et l’interface web, ainsi que sur la conception d'un système robuste de suivi en temps réel.

En somme, ce projet s’inscrit dans une perspective d’innovation en alliant technologie et tradition, avec pour ambition de redéfinir la manière dont les échecs physiques et numériques peuvent interagir.

## Budget

Le budget a été calculé pour le plateau réalisé avec 4 cases. Pour un plateau complet à 64 cases, il faudra de la matière supplémentaire.

\- **Raspberry Pi 3B+ :** 1 unité à 50 euros  
\- **Arduino MEGA 2560 :** 1 unité à 40 euros  
\- **Plaque à trous 420 points :** 1 unité à 5 euros  
\- **Ruban adhésif en cuivre :** quelques morceaux pour 0,10 euros  
\- **Fils de connexion :** 14 unités à 1 euro chacune (total : 14 euros)  
\- **Bois** : 18 découpes \=\> 1€  
\- **Boulons :** 4 unités pour 1 euros  
\- **Total :** 110,10 euros

## Scénario d’utilisation  

### Imagination du plateau

Notre problématique était de trouver un moyen de détecter la présence ou non d’une pièce sur une case. Pour cela, nous avons eu de nombreuses idées, réalisables ou non. En passant par un câblage matriciel comme les claviers, aux cases aimantées, nous avons eu de nombreuses idées intéressantes mais impossible à réaliser ou demandant trop de matériel complexe.  
Finalement, nous avons opté pour une méthode simple: voir la pièce comme un interrupteur qui viendrait fermer un circuit lorsqu’elle est posée.  
L’idée est simplement d’envoyer du courant dans un circuit électrique et de faire en sorte qu'une fois la pièce posée, alors le courant traverse l’ensemble du circuit. Si la pièce n’est pas présente, nous avons un circuit ouvert.

Pour réaliser ce plateau, nous avons eu besoin d’une graveuse laser et scotch cuivre pour mettre en place le circuit électrique.

![pieceschema](pieceschema.svg)

### Création du plateau

Comme dit précédemment, nous avons opté pour un plateau à 4 cases afin de faire une démonstration de ce que serait un plateau complet à 64 cases.

Concernant les gravures et les découpes du plateau d'échecs, nous avons utilisé le logiciel Inkscape pour dessiner le modèle qui sera envoyé à la graveuse laser. Afin de réaliser une boîte pour le plateau, nous avons utilisé le logiciel (jsp le nom) qui nous a généré le modèle pour une boîte aux dimensions demandées.

Nous avons utilisé comme composant du bois de 3mm d’épaisseur.  

![boardirl](board)

Nous avons prévu 2 trous sur chaque case afin d’y ajouter 2 bouts de scotch en cuivre, qui sont les deux bornes de l’interrupteur. Si un contact est créé entre ces deux bandes, alors le circuit est fermé, la pièce est présente sur la case.

Afin que la dépose d’une pièce sur la case soit détectée (ferme le circuit), il faut que celle-ci ait un socle conducteur. Pour cela, nous avons utilisé le même scotch cuivré que pour les bandes de la case. En mettant une bande épaisse de scotch en dessous de la pièce, lorsque celle-ci est posée, le circuit est bien fermé.

![piece](piece.svg)

Désormais, il faut mettre en place la détection en temps réel de la présence ou non d’une pièce.

### Fonctionnement de la carte Arduino

Afin de détecter la présence d’une pièce, nous avons utilisé une carte Arduino, qui permet de mesurer des signaux via ses entrées numériques.
Comme vu, chaque case est équipée d’un interrupteur connecté entre l’entrée digitale de l’Arduino et la masse (GND). Nous avons activé la résistance pull-up interne des broches numériques pour garantir un état stable. Lorsque l’interrupteur est ouvert (aucune pièce posée), la broche est tirée vers 5V par la résistance pull-up, ce qui correspond à un état HIGH (1). Lorsque l’interrupteur est fermé (pièce posée), la broche est connectée à 0V (GND), correspondant à un état LOW (0).

![dessinarduino](dessinarduino.svg)

Nous avons le breadboard qui permet de partager  la terre (GND) entre 4 câbles qui seront reliés à chaque case du plateau. Ensuite, comme montré sur le schéma, c’est la pièce qui sert d’interrupteur pour ouvrir ou fermer le circuit, ce qui fera changer l’état reçu sur la pin du digital input.

Ensuite, on envoie une chaîne de 64 caractères (en pratique, seulement 4\) sur la liaison série, qui est un enchaînement de 0 ou de 1, pour l’état de chaque case du plateau. Cette chaîne est envoyée sur la liaison série 1 car on a connecté la carte Arduino à la carte Raspberry Pi via la connexion RX1/TX1.

![arduinoirl](arduinoirl)

Au niveau du code, voici comment est configuré la carte Arduino :

Ainsi, la carte lis toutes les 10ms l’état global du plateau et l’envoie sur la liaison série.  
Désormais, il faut lire les données envoyées par l’Arduino sur la liaison série 1 afin de les traiter et les afficher sur une page web.

![codesample](codesample.svg)

### Fonctionnement de la Raspberry Pi

La raspberry pi récupère l'état de l'Arduino via une liaison uart, et vient ensuite, si une modification a été effectuée, écrire ce nouvel état dans un fichier. C'est ce fichier json qui sera responsable d'alimenter le backend par la suite.

![arduinoandraspbi](arduinoandraspbi.svg)

### Backend

Pour traduire le mouvement de notre chaîne de bits à un mouvement, on procède à une division euclidienne par 8 pour un plateau de 64 cases, 2 pour 4 cases. Le quotient et le reste nous donnent la ligne et la colonne de la pièce jouée.

Lors d’un mouvement de l’utilisateur, une structure \`Board\` détecte la pièce jouée. La classe pièce est une classe abstraite dont les pièces héritent de la méthode \`legal\` calculant si le coup joué est légal. Elle a un attribut représentant sa couleur

Les pions ont un attribut en plus pour savoir si c’est le premier coup. La prise en passant et les rocks ne sont pas programmés.

La pièce roi a un attribut et une méthode supplémentaire. L’attribut sert à vérifier s' il est en échec ou non et la méthode permet de savoir si le roi se met en échec ou non. Ces méthodes servent à décider si un coup est légal ou non.

Il y a aussi un compteur permettant de savoir combien de coups ont été joués. Si ce compteur est pair c’est au blancs de jouer et doivent jouer une pièce blanche sinon c’est aux noirs.

La connaissance du tour est aussi essentielle dans le calcul des coups possibles. Un des difficultés à été de programmer le comportement de stop lors d’une rencontre d’une pièce. Pour ça il a fallu calculer quels étaient les pièces sur les chemins et en déduire la case maximale de déplacement. Si la première pièce rencontrée était de la même couleur que celle jouée, il faut reculer d’une case car on ne peut capturer ses propres pièces. Dans le cas contraire, on déclare la case comme maximale et on ne peut aller au delà.

*Structure du Back End*  
![algoClass](algoClass)

Beaucoup de ses fonctionnalités ne sont pas disponibles dans le produit final, faute de temps pour les debugger. Surtout, n’ayant que des pions, beaucoup de calculs de légalité de coups sont inutiles en l’état.  

### Visualisation sur le web

Pour la visualisation sur le web, nous avons choisi d’utiliser la technologie Nextjs, qui permet de facilement mettre en place un site web et d’y connecter un backend.  

![chessboard](chessboard)

Pour cela, un simple appel à l’API du backend permet de récupérer l’état actuel du plateau. Ensuite, on parcourt toutes les pièces et on ajoute la figure correspondante sur la case du frontend.  
Pour connaître quelles pièces ont été changés pour chaque joueur, on compare simplement l’état du plateau avec un plateau complet. Les pièces qui ont été mangées sont celles qui ne sont pas présentes… Il suffit de les identifier et de les ajouter dans l’espace dédié.

## Bilan du projet

### Introduction

Le projet a permis de travailler avec une équipe aux profils variés, favorisant une réflexion collaborative et enrichissante autour de l’architecture du système. Les idées proposées, telles que l’utilisation d’une plaque de pression ou d’une matrice de clavier, ont permis de nourrir les échanges et de trouver un compromis optimal entre efficacité, simplicité et coût. La solution retenue, décrite précedemment, répond à ces exigences.

### Initiation au Hardware

L’équipe était composée de membres aux niveaux de compétences variés :

-**Hugo et Adame :** en phase d'initiation au hardware.

-**Tom et Julian :** déjà expérimentés.

Cette hétérogénéité a permis un apprentissage mutuel et une montée en compétences pour les moins expérimentés.

### Lien entre Hardware et Software

Le projet a mis en lumière plusieurs défis techniques nécessitant une étroite collaboration entre les aspects hardware et software :

Mémoire limitée : un code propre et optimisé était impératif pour garantir le bon fonctionnement du système.

Débogage complexe : le processus a été long et rigoureux, avec des exemples de problèmes rencontrés :

-Pièce non détectée.

-Défauts matériels (ruban cuivré, faux contacts).

-Bugs logiciels (Arduino, Raspberry Pi, backend, frontend).

-Chaque incident a nécessité une analyse minutieuse pour identifier la cause et appliquer des correctifs adaptés.

### Conclusion

Le projet a été une expérience extrêmement enrichissante, permettant à l’équipe d’explorer les défis techniques du hardware et du software, tout en développant des compétences en résolution de problèmes et en travail collaboratif. La diversité des profils et les contraintes techniques ont poussé l’équipe à innover et à s'adapter, aboutissant à une solution efficace et bien pensée.

## À améliorer

Pour améliorer le projet, il serait pertinent d’ajouter une fonctionnalité logicielle permettant de visualiser les mouvements possibles lorsqu’un joueur soulève une pièce, afin de rendre l’interaction plus intuitive. L’intégration d’un algorithme d’évaluation des coups, comme l’alpha-bêta ou une approche d’apprentissage profond, pourrait également enrichir l’analyse stratégique en comparant les coups joués à des choix théoriques optimaux. Côté hardware, un plateau à taille réelle améliorerait l’immersion, tandis que l’utilisation de pièces en cuivre permettrait de résoudre les problèmes de faux contacts liés au ruban cuivré. Enfin, un Raspberry Pi plus puissant serait nécessaire pour prendre en charge des algorithmes d’intelligence artificielle plus exigeants.