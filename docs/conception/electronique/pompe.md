---
layout: default
title: Branchement de la pompe
parent: Électronique
grand_parent: Conception
nav_order: 2
---

# Branchement de la pompe

La pompe à vide est branchée sur la carte de la machine à la place de la broche. Elle est commandée par `M3 S1000` (marche) et `M5` (arrêt) depuis le G-code.

## Câblage

| Fil de la pompe | Branché sur |
|-----------------|-------------|
| **Marron** | Le ground (GND) de la carte électronique et le « - » de la carte de la machine |
| **Rouge** | Les deux « + » |
| **Violet** | Le PWM |

Le fil violet reçoit le signal de commande : la valeur `S1000` de `M3 S1000` correspond à la vitesse maximale réglée dans GRBL (`$30 = 1000`), donc la pompe tourne à pleine puissance.

## Commande depuis le G-code

| Commande | Effet |
|----------|-------|
| `M3 S1000` | La pompe se met en marche : la ventouse aspire |
| `M5` | La pompe s'arrête : le jeton est lâché |

Le G-code qui utilise ces commandes est décrit dans la page [G-code généré avec Copilot]({{ '/conception/software/copilot.html' | relative_url }}).