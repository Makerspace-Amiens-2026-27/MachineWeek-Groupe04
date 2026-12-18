---
layout: default
title: "Étape 1 : plateau à grilles"
parent: Fabrication et assemblage
nav_order: 1
---

# Étape 1 : plateau à grilles

Le plateau pose les deux grilles aux positions utilisées par le programme, et loge les jetons pour qu'ils soient placés avec précision avant le lancement. Il a été fabriqué en deux versions.

## Version 1

1. Esquisser un rectangle de **300 × 180 mm**, soit les dimensions du plateau de la machine.
2. Y tracer deux grilles de **200 × 80 mm**.
3. Dans chaque grille, tracer **10 cases de 40 × 40 mm**, sur deux lignes de cinq.
4. Sur l'une des deux grilles, tracer **10 cercles de 32 mm de diamètre**, chacun centré dans sa case (centre à 20 mm du bord de la case).
5. Extruder le plateau de **3 mm** et les cercles de **2 mm**, pour que les jetons s'y logent.

![Plateau à grilles, vue 1]({{ '/assets/images/Mod1.png' | relative_url }})
![Plateau à grilles, vue 2]({{ '/assets/images/Mod2.png' | relative_url }})

## Version 2

Nous sommes partis de la même base que la version 1 et avons seulement ajouté des **rainures de 2 mm entre les cases**. Cela réduit la distance entre les côtés gauche et droit du plateau et les grilles à **46 mm**.

| Dimension | Valeur |
|-----------|--------|
| Case | 40 × 40 mm |
| Écart entre deux cases (rainure) | 2 mm |
| Pas entre deux centres de cases | 42 mm |
| Largeur d'une grille (5 cases) | 208 mm |
| Distance entre les bords gauche et droit du plateau et les grilles | 46 mm |
| Plateau de la machine | 300 × 180 mm |

Le calcul se vérifie : 46 + 208 + 46 = 300 mm.

## Découpe laser

Le plateau V2 a été fabriqué à la **découpeuse laser** dans une plaque de **5 mm** d'épaisseur.

| Opération | Réglage |
|-----------|---------|
| Découpe | Paramètres non modifiés : ils sont adaptés à l'épaisseur de la plaque (5 mm) |
| Score (rainures entre les cases) | Puissance à 20 %, vitesse non modifiée |
| Engrave (cercles des jetons) | Puissance à 80 % |

## Vérification

- Les deux grilles tiennent dans le plateau de 300 × 180 mm.
- Les jetons se logent dans les cercles sans jeu excessif.