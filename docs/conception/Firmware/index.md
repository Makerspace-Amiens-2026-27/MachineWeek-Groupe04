---
layout: default
title: Firmware
parent: Conception
nav_order: 3
has_children: true
---

# Firmware

La machine fonctionne avec **GRBL 1.1h**, un firmware qui transforme le G-code envoyé par l'ordinateur en impulsions pour les moteurs et en commandes de sortie (broche ou pompe).

Les réglages sont lus avec les commandes `$I` (version) et `$$` (paramètres). Ceux qui comptent pour le projet :

| Réglage | Valeur | Pourquoi c'est important |
|---------|--------|--------------------------|
| Résolution des axes | 800 pas/mm | Précision de positionnement très inférieure au millimètre |
| `$20`, `$21`, `$22` | 0 | Aucune limite ni prise d'origine : la machine ne connaît pas ses fins de course |
| `$30` | 1000 | Valeur maximale de `S` dans `M3 S1000` |
