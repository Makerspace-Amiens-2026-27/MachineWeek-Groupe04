---
layout: default
title: Cahier des charges
parent: Conception
nav_order: 1
permalink: /conception/cahier-des-charges/
---

# Cahier des charges

## Ce que doit faire la machine

La machine doit prendre des jetons sur une grille, les aspirer à l'aide d'une pompe à vide et d'une ventouse, puis aller les placer sur une seconde grille, à l'emplacement prévu pour chaque jeton.

## Combien d'endroits ? Disposés comment ?

- Deux grilles de **dix cases** (4 cm × 4 cm, deux lignes de cinq cases), avec des cases numérotées et des jetons numérotés de 30 mm de diamètre
- Les deux grilles ne sont **pas disposées de la même manière**, pour que la machine ne se contente pas de coulisser sur l'axe X pour se retrouver sur la bonne case
- Les deux grilles tiennent sur le plateau de la machine (300 × 180 mm)

![Plan des deux grilles sur le plateau]({{ '/assets/images/plan_grilles.png' | relative_url }})

## Avec quelle précision ?

Chaque jeton doit se retrouver dans sa case sur la deuxième grille, et ne doit pas dépasser de cette dernière. Avec des jetons de 30 mm dans des cases de 40 mm, cela laisse une marge de **5 mm de chaque côté**.

## Dans quel ordre ? Avec quelle pause ?

Les jetons sont déplacés **du numéro 1 au numéro 10**. La pompe aspire une seconde après le contact avec le jeton, et attend une demi-seconde après l'avoir lâché.

## Combien de temps ?

En prenant une marge, nous prévoyons **10 minutes maximum** pour la réalisation de la tâche.

## Comment voir que c'est réussi ?

**Critère de réussite :** les 10 jetons sont dans leur case, en moins de 10 minutes, puis la machine s'arrête et revient à son point de départ.

**Mesure :** comptage des jetons correctement placés, chronomètre du premier mouvement au retour au point de départ, sur 3 essais.

## Compatibilité avec les limites de la machine

| Limite relevée à l'audit | Prise en compte |
|--------------------------|-----------------|
| Plateau de 300 × 180 mm | Les deux grilles (200 × 80 mm chacune) tiennent dans cette zone |
| Course de l'axe Z de 3,5 cm | La ventouse et son support se déplacent dans cette course |
| Pas de butées ni de limites actives ([voir l'audit firmware]({{ '/conception/firmware/audit.html' | relative_url }})) | Zéro pièce posé avant chaque essai, essai au feutre avant la ventouse |
| Sortie actionneur de la carte | La pompe à vide est commandée par `M3` (aspire) et `M5` (lâche) |