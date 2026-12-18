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

## Code de retour des jetons

Pour pouvoir refaire un essai sans replacer les jetons à la main, nous avons ajouté un second programme qui **reprend chaque jeton dans sa case d'arrivée et le remet à sa place de départ**.

### Demande faite à Copilot

Nous avons poursuivi la même conversation que pour le premier code, afin que Copilot garde toutes les informations du plateau (dimensions, positions des cases, diamètre des jetons et de la ventouse).

> « Peux-tu faire le code pour que la machine reprenne chaque jeton et le remette à sa place. »

Le premier code généré commandait la pompe avec `M8` (marche) et `M9` (arrêt), comme le premier programme avant notre modification. Nous avons donc précisé :

> « L'activation de la pompe se fait par la commande M3 S1000, et la désactivation par M5. »

Copilot a alors fourni le code corrigé, que nous avons utilisé tel quel.

### Déplacements obtenus

Le retour est le trajet inverse de l'aller : la case de dépose devient la case de prise, et inversement.

| Jeton | Prise (X, Y en mm) | Dépose (X, Y en mm) |
|-------|--------------------|---------------------|
| 1 | 150, 20 | 66, 154 |
| 2 | 234, 20 | 108, 154 |
| 3 | 66, 20 | 150, 154 |
| 4 | 108, 62 | 192, 154 |
| 5 | 192, 62 | 234, 154 |
| 6 | 66, 62 | 66, 112 |
| 7 | 108, 20 | 108, 112 |
| 8 | 192, 20 | 150, 112 |
| 9 | 150, 62 | 192, 112 |
| 10 | 234, 62 | 234, 112 |

La séquence de chaque jeton est la même que pour l'aller : descendre, aspirer (`M3 S1000`), attendre 1 s, remonter, aller à la case de dépose, descendre, lâcher (`M5`), attendre 1 s, remonter.

### Code utilisé

<details>
<summary>Voir le code de retour complet</summary>

```gcode
(RETOUR DES 10 JETONS)
(VEVOR 3018 - GRBL)
G21
G90
G17
G94
M5
G0 Z10
(JETON 1)
G0 X150 Y20
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X66 Y154
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 2)
G0 X234 Y20
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X108 Y154
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 3)
G0 X66 Y20
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X150 Y154
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 4)
G0 X108 Y62
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X192 Y154
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 5)
G0 X192 Y62
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X234 Y154
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 6)
G0 X66 Y62
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X66 Y112
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 7)
G0 X108 Y20
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X108 Y112
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 8)
G0 X192 Y20
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X150 Y112
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 9)
G0 X150 Y62
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X192 Y112
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 10)
G0 X234 Y62
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X234 Y112
G1 Z0 F150
M5
G4 P1
G0 Z10
(FIN DU PROGRAMME)
M5
G0 X0 Y0
M30
```

</details>
