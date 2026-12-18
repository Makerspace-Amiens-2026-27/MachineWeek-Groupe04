---
layout: default
title: Audit
parent: Électronique
grand_parent: Conception
nav_order: 1
---

# Audit électronique

## Câblage des ports

| Port | Élément raccordé |
|------|------------------|
| **X** | Moteur de déplacement latéral |
| **Y** | Moteur du plateau |
| **Z** | Tête de fraisage |

## Ce que nous en faisons pour le projet

La broche de fraisage est remplacée par la pompe à vide : elle est branchée sur la sortie actionneur de la carte, que GRBL pilote avec `M3` (la pompe aspire) et `M5` (la pompe s'arrête). Voir la [page Software]({{ '/conception/software/' | relative_url }}).