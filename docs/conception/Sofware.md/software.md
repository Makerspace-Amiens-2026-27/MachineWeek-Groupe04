---
layout: default
title: Programme G-code
parent: Software
grand_parent: Conception
nav_order: 1
---
# G-code généré avec Copilot

Pour déplacer les 10 jetons, nous avons demandé le G-code à Copilot, puis adapté deux commandes pour piloter notre pompe à vide.

{: .note }
Le code de cette page a été généré par une IA (Copilot) à partir de notre demande, puis modifié par l'équipe.

## Données fournies

| Élément | Valeur |
|---------|--------|
| Cases des grilles | 40 × 40 mm |
| Écart entre deux cases | 2 mm |
| Écart entre les bords gauche et droit du plateau et les grilles | 46 mm |
| Diamètre des jetons | 30 mm |
| Diamètre de la ventouse | 25 mm |
| Disposition des jetons au départ | Ligne 1 : jetons 1 à 5, ligne 2 : jetons 6 à 10 |

À partir de ces valeurs, les centres des cases sont espacés de **42 mm** (40 + 2). Le premier centre est à X = 66 mm (46 + 20), et les suivants à 108, 150, 192 et 234 mm.

## Demande faite à Copilot

> « J'ai le plateau suivant : chaque case fait 40 mm par 40 mm, l'écart entre deux cases est de 2 mm, l'écart entre les extrémités droite et gauche du plateau et les grilles est de 46 mm. Les jetons à déplacer font 30 mm de diamètre et la ventouse qui doit les aspirer fait 25 mm de diamètre. Les jetons seront initialement placés dans les cercles dans l'ordre (1re ligne de 1 à 5 et 2e ligne de 6 à 10). Chaque jeton est numéroté et devra être déplacé dans la case numérotée qui lui correspond. Propose-moi un code qui me permette de déplacer chaque jeton dans la case qui correspond à son numéro. »

## Déplacements obtenus

| Jeton | Prise (X, Y en mm) | Dépose (X, Y en mm) |
|-------|--------------------|---------------------|
| 1 | 66, 154 | 150, 20 |
| 2 | 108, 154 | 234, 20 |
| 3 | 150, 154 | 66, 20 |
| 4 | 192, 154 | 108, 62 |
| 5 | 234, 154 | 192, 62 |
| 6 | 66, 112 | 66, 62 |
| 7 | 108, 112 | 108, 20 |
| 8 | 150, 112 | 192, 20 |
| 9 | 192, 112 | 150, 62 |
| 10 | 234, 112 | 234, 62 |

Chaque jeton suit la même séquence :

1. `G0 X.. Y..` : aller au-dessus du jeton
2. `G1 Z0 F150` : descendre lentement jusqu'au jeton
3. Pompe en marche, puis `G4 P1` : attendre 1 s pour établir le vide
4. `G0 Z10` : remonter
5. `G0 X.. Y..` : aller au-dessus de la case d'arrivée
6. `G1 Z0 F150` : descendre lentement
7. Pompe arrêtée, puis `G4 P1` : attendre 1 s pour que le jeton se détache
8. `G0 Z10` : remonter

## Modifications faites par l'équipe

Copilot avait écrit son code pour un système de liquide de refroidissement (`M8` et `M9`). Pour commander la pompe à vide de notre machine, nous avons remplacé :

| Commande de Copilot | Commande utilisée | Effet |
|---------------------|-------------------|-------|
| `M8` | `M3 S1000` | La pompe se met en marche |
| `M9` | `M5` | La pompe s'arrête |

## Code utilisé

<details>
<summary>Voir le code complet</summary>

```gcode
(MORPION - DEPLACEMENT 10 JETONS)
(VEVOR 3018 - GRBL)
G21
G90
G17
G94
M5
M5
G0 Z10
(JETON 1)
G0 X66 Y154
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X150 Y20
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 2)
G0 X108 Y154
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X234 Y20
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 3)
G0 X150 Y154
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X66 Y20
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 4)
G0 X192 Y154
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X108 Y62
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 5)
G0 X234 Y154
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X192 Y62
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 6)
G0 X66 Y112
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X66 Y62
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 7)
G0 X108 Y112
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X108 Y20
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 8)
G0 X150 Y112
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X192 Y20
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 9)
G0 X192 Y112
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X150 Y62
G1 Z0 F150
M5
G4 P1
G0 Z10
(JETON 10)
G0 X234 Y112
G1 Z0 F150
M3 S1000
G4 P1
G0 Z10
G0 X234 Y62
G1 Z0 F150
M5
G4 P1
G0 Z10
(FIN)
M5
M5
G0 X0 Y0
M30
```

</details>

## Avant de lancer

- Poser le **zéro pièce** : X0 Y0 au coin du plateau, Z0 sur la surface des jetons (le code descend à `Z0`).
- Faire d'abord un **essai au feutre**, la machine n'ayant ni butées ni limites actives (voir l'[audit firmware]({{ '/conception/firmware/audit.html' | relative_url }})).