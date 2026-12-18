---
layout: default
title: "Jour 4"
parent: Journal de bord
nav_order: 4
---

# Jour 4 : 17 décembre 2026

## Fait

- Modélisation du support de ventouse (version 2)
- Génération du G-code de déplacement des 10 jetons avec Copilot
- Adaptation du G-code pour commander la pompe à vide
- Branchement de la pompe sur la carte de la machine

## Modélisation du support de ventouse (version 2)

Le support relie la ventouse à la pompe par un tube. Il a été modélisé en CAO, en plusieurs étapes :

1. une base de **36 mm de diamètre** et de **2 mm** d'épaisseur ;
2. un corps de **34 mm de diamètre** et de **34 mm** de hauteur ;
3. un tube central de **8 mm de diamètre**, percé d'un trou de **6 mm** à travers tout le solide pour laisser passer l'air ;
4. une collerette en haut du tube, de **14,5 mm** (intérieur) et **17 mm** (extérieur), reliée au tube par une pièce de **1 mm** d'épaisseur ;
5. un perçage latéral et un canal.

![Support de ventouse terminé]({{ '/assets/images/ventouse-01.png' | relative_url }})


Les étapes détaillées, avec toutes les captures, sont dans le [guide de fabrication]({{ '/fabrication/etape-2.html' | relative_url }}).

## G-code de déplacement des jetons

Nous avons demandé à Copilot de générer le G-code qui déplace chaque jeton vers la case portant son numéro, en lui donnant les dimensions du plateau :

| Élément | Valeur |
|---------|--------|
| Cases des grilles | 40 × 40 mm |
| Écart entre deux cases | 2 mm |
| Écart entre les bords du plateau et les grilles | 46 mm |
| Diamètre des jetons | 30 mm |
| Diamètre de la ventouse | 25 mm |

Les jetons sont placés au départ dans l'ordre : de 1 à 5 sur la première ligne, de 6 à 10 sur la deuxième.

Copilot a écrit son code pour un système de liquide de refroidissement. Nous avons modifié deux commandes pour piloter notre pompe :

La demande complète, les déplacements obtenus et le code sont sur la page [G-code généré avec Copilot]({{ '/conception/software/copilot.html' | relative_url }}).

## Branchement de la pompe

La pompe est branchée sur la carte de la machine :

| Fil de la pompe | Branché sur |
|-----------------|-------------|
| **Marron** | Le ground de la carte électronique et le « - » de la carte de la machine |
| **Rouge** | Les deux « + » |
| **Violet** | Le PWM |

Détail sur la page [Branchement de la pompe]({{ '/conception/electronique/pompe.html' | relative_url }}).


- Fabrication du plateau V2 et des jetons à la découpeuse laser

## Plateau V2 et découpe laser

La version 2 du plateau reprend la version 1, avec des **rainures de 2 mm entre les cases**. La distance entre les bords du plateau et les grilles passe à 46 mm. Le plateau et les jetons ont été découpés à la découpeuse laser (plaque de 5 mm) :

| Pièce | Découpe | Score | Engrave |
|-------|---------|-------|---------|
| Plateau | Paramètres non modifiés | 20 % de puissance | 80 % de puissance (cercles) |
| Jetons | Paramètres non modifiés | 20 % de puissance | |

Détail dans le [guide de fabrication]({{ '/fabrication/etape-1.html' | relative_url }}).

## Tests 

Lors de nos tests nous avons du corriger la force d'aspiration de la ventouse car elle n'arriver pas à prendre tous les jetons.
Après cela nous avons vérifiés tous les critères du cahier des charges.


Détail dans le [guide de fabrication]({{ '/fabrication/etape-4.html' | relative_url }}).