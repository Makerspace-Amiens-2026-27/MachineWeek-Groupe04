---
layout: default
title: "Jour 3"
parent: Journal de bord

---

# Jour 3

## Réparation de la machine

Premièrement nous avons effectuer le démontage de la machine et de la pièce cassée, nous avons recollé les parties entre elles, puis remontée la machine. Elle fonctionne de nouveau mais présente une faiblesse sur le point de colle.

![Texte alternatif]({{ '/assets/images/5133.jpg' | relative_url }})
![Texte alternatif]({{ '/assets/images/5136.jpg' | relative_url }})
![Texte alternatif]({{ '/assets/images/5137.jpg' | relative_url }})
![Texte alternatif]({{ '/assets/images/5138.jpg' | relative_url }})

## Fraisage sur la mousse


![Texte alternatif]({{ '/assets/images/20261216_102520.jpg' | relative_url }})

Pour procéder au fraisage de la demi-sphère, on a d'abord modélisé une sphère à partir de l'outil sphère. Elle fait 30mm de diamètre. Ensuite on a esquissé un rectangle sur la moitié de la sphère et j'ai extrudé le rectangle de manière à retirer de la matière sur la sphère pour obtenir la demi-sphère. 
On exporte en STL.
Dans kiri-moto, on passe en mode CNC, on configure la machine avec les dimensions. Bien choisir la machine Genmitsu.3018.  Nous mettons l'ancrage Z sur le haut, on définit la largeur et la hauteur sur 20 pour ne pas découper toute la surface du bloc de mousse.
Bien choisir la bonne tête de fraise. Ici nous avons oublié de remettre la tête de fraise que nous avions configuré, ce qui a causé des petits manques de fraisage.
On exporte en g-code et on met dans Universal G-Code Sender.


![Texte alternatif]({{ '/assets/images/mousse5.jpg' | relative_url }})
![Texte alternatif]({{ '/assets/images/mousse4.jpg' | relative_url }})
![Texte alternatif]({{ '/assets/images/mousse3.jpg' | relative_url }})
![Texte alternatif]({{ '/assets/images/mousse2.jpg' | relative_url }})
![Texte alternatif]({{ '/assets/images/mousse1.jpg' | relative_url }})


## Choix du sujet

Après concertation, nous avons choisi le sujet ranger et déplacer des objets avec une ventouse car ce sujet exploite directement ce que la fraiseuse fait de mieux : se positionner avec précision en X, Y et Z. Il suffit de remplacer la fraise par une ventouse commandée en G-code pour lui confier une tâche utile, sans modifier la machine. Ce sujet nous semble réalisable et fait travailler les trois domaines du projet : un support imprimé en 3D, la commande électronique de l'aspiration et un programme Python qui génère le G-code.

## Cahier des charges

Nous avons réalisé le cahier des charges pour réaliser le sujet:

### Ce que doit faire la machine

La machine doit prendre des jetons sur une grille, les aspirer à l'aide d'une pompe à vide et d'une ventouse, puis aller les placer sur une seconde grille, à l'emplacement prévu pour chaque jeton.

### Combien d'endroits ? Disposés comment ?

- Deux grilles de **dix cases** (4 cm × 4 cm), avec des cases numérotées et des jetons numérotés
- Les deux grilles ne sont **pas disposées de la même manière**, pour que la machine ne se contente pas de coulisser sur l'axe X pour se retrouver sur la bonne case

### Avec quelle précision ?

Chaque jeton doit se retrouver dans sa case sur la deuxième grille, et ne doit pas dépasser de cette dernière.

### Dans quel ordre ? Avec quelle pause ?

Les jetons sont déplacés **du numéro 1 au numéro 10**.

### Combien de temps ?

En prenant une marge, nous prévoyons **10 minutes maximum** pour la réalisation de la tâche.

### Comment voir que c'est réussi ?

- Tous les jetons sont à leur place
- La machine est arrêtée et revenue à son point de départ

![Texte alternatif]({{ '/assets/images/plan_grilles.png' | relative_url }})


## Modélisation des grilles

Pour la modélisation :
On a d'abord fait une esquisse d'un rectangle de 300mm par 180mm, soit les dimensions du plateau.
Ensuite on a réalisé deux grilles de 80mm par 200mm. Dans ces grilles on a tracé des cases de 40mm par 40mm sur deux lignes, 5 cases par lignes. Sur une des deux grilles, on a tracé 10 cercles sur une des deux grilles dans les cases (32mm de diamètre), chaque centre de cercle se situe à 20mm du bord de la case pour être centré.

Par la suite, on a extrudé le plateau de 3mm et les cercles de 2mm afin de pouvoir loger les jetons et être le plus précis possible dans le placement des jetons avant de lancer la machine.

![Texte alternatif]({{ '/assets/images/Mod1.png' | relative_url }})
![Texte alternatif]({{ '/assets/images/Mod2.png' | relative_url }})

### Création des supports 

## Conception d'un support de pompe. 
![Texte alternatif]({{ '/assets/images/supp1.png' | relative_url }})
![Texte alternatif]({{ '/assets/images/supp2.png' | relative_url }})
![Texte alternatif]({{ '/assets/images/supp3.png' | relative_url }})
![Texte alternatif]({{ '/assets/images/supp4.png' | relative_url }})
## Création des jetons
![Texte alternatif]({{ '/assets/images/jeton1.png' | relative_url }})
![Texte alternatif]({{ '/assets/images/jeton2.png' | relative_url }})
![Texte alternatif]({{ '/assets/images/supp5.png' | relative_url }})
![Texte alternatif]({{ '/assets/images/supp6.png' | relative_url }})