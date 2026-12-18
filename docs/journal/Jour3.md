---
layout: default
title: "Jour 3"
parent: Journal de bord
nav_order: 3
---

# Jour 3 : 16 décembre 2026

## Réparation de la machine

Nous avons démonté la machine et la pièce cassée, recollé les parties entre elles, puis remonté la machine. Elle fonctionne de nouveau, mais présente une faiblesse sur le point de colle.

![Réparation de la pièce cassée, photo 1]({{ '/assets/images/5133.jpg' | relative_url }})
![Réparation de la pièce cassée, photo 2]({{ '/assets/images/5136.jpg' | relative_url }})
![Réparation de la pièce cassée, photo 3]({{ '/assets/images/5137.jpg' | relative_url }})
![Réparation de la pièce cassée, photo 4]({{ '/assets/images/5138.jpg' | relative_url }})

## Fraisage sur la mousse

![Machine pendant le fraisage]({{ '/assets/images/20261216_102520.jpg' | relative_url }})

Pour fraiser la demi-sphère :

1. Modélisation d'une sphère de **30 mm de diamètre** avec l'outil sphère.
2. Esquisse d'un rectangle sur la moitié de la sphère, puis extrusion pour retirer la matière et obtenir la demi-sphère.
3. Export en **STL**.
4. Dans Kiri:Moto, passage en mode **CNC** et configuration de la machine (**Genmitsu 3018**).
5. Ancrage Z sur le haut, largeur et hauteur du brut à 20 mm pour ne pas découper toute la surface du bloc de mousse.
6. Choix de la bonne tête de fraise.
7. Export en G-code et envoi dans Universal G-Code Sender.

{: .warning }
Nous avons oublié de remettre la tête de fraise que nous avions configurée, ce qui a causé de petits manques de fraisage.

![Fraisage de la demi-sphère, photo 1]({{ '/assets/images/mousse5.jpg' | relative_url }})
![Fraisage de la demi-sphère, photo 2]({{ '/assets/images/mousse4.jpg' | relative_url }})
![Fraisage de la demi-sphère, photo 3]({{ '/assets/images/mousse3.jpg' | relative_url }})
![Fraisage de la demi-sphère, photo 4]({{ '/assets/images/mousse2.jpg' | relative_url }})
![Fraisage de la demi-sphère, photo 5]({{ '/assets/images/mousse1.jpg' | relative_url }})

Voir aussi la page [Fraisage avec Kiri:Moto]({{ '/conception/software/kiri-moto.html' | relative_url }}).

## Choix du sujet

Après concertation, nous avons choisi de **ranger et déplacer des objets avec une ventouse**, car ce sujet exploite directement ce que la fraiseuse fait de mieux : se positionner avec précision en X, Y et Z. Il suffit de remplacer la fraise par une ventouse commandée en G-code pour lui confier une tâche utile, sans modifier la machine. Ce sujet nous semble réalisable et fait travailler les trois domaines du projet : un support imprimé en 3D, la commande électronique de l'aspiration et un programme Python qui génère le G-code.

## Cahier des charges

Le cahier des charges est sur [sa page dédiée]({{ '/conception/cahier-des-charges/' | relative_url }}).

## Modélisation des grilles, du support de pompe et des jetons

La modélisation est détaillée dans le guide de fabrication :

- [Plateau à grilles]({{ '/fabrication/etape-1.html' | relative_url }})
- [Support de pompe]({{ '/fabrication/etape-2.html' | relative_url }})
- [Jetons]({{ '/fabrication/etape-3.html' | relative_url }})