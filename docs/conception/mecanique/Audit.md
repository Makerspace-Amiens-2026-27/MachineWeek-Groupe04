---
layout: default
title: Audit
parent: Mécanique
grand_parent: Conception
nav_order: 1
---

# Audit mécanique

## Axes

| Axe | Fonction |
|-----|----------|
| **X** | Position latérale (gauche/droite) |
| **Y** | Déplacement du plateau |
| **Z** | Hauteur de la fraise (course : 3,5 cm) |

## Transmission

- Mouvement transmis par une vis, avec un moteur par axe (3 moteurs au total)
- Aucun jeu mécanique constaté


## Points d'attention

{: .warning }
**Pas de butées de fin de course** : les moteurs forcent en bout de vis. Risque d'usure ou de dégradation des moteurs et des vis.

Ce défaut a eu une conséquence pendant le projet : une pièce de la machine s'est cassée lors d'un essai (voir le [journal du jour 2]({{ '/journal/jour2.html' | relative_url }}), puis la [réparation au jour 3]({{ '/journal/jour3.html' | relative_url }})). Le point de colle de la réparation reste une zone fragile.