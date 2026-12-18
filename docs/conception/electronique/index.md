---
layout: default
title: Électronique
parent: Conception
nav_order: 2
has_children: true
---

# Électronique

## Architecture

```mermaid
flowchart LR
    PC[Ordinateur<br/>Universal G-Code Sender] -->|USB, G-code| CARTE[Carte GRBL]
    CARTE --> X[Moteur axe X]
    CARTE --> Y[Moteur axe Y]
    CARTE --> Z[Moteur axe Z]
    CARTE -->|sortie actionneur<br/>M3 / M5| POMPE[Pompe à vide]
    POMPE --> VENTOUSE[Ventouse]
```

## Pages de cette section

- [Audit électronique](audit.html) : câblage des ports de la carte tel que nous l'avons trouvé