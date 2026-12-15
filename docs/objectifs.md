---
layout: default
nav_order: 2
title: Objectifs du projet
---

# Objectifs du projet

## Le projet

Une fraiseuse CNC est un **portique XYZ piloté en G-code** : trois axes motorisés amènent un outil à une position précise. Remplacer la fraise par un autre outil permet de lui confier une tout autre tâche.

Pendant la **Machine Week**, notre équipe :

1. prend en main une fraiseuse **VEVOR 3018**, apprend à la régler et à la piloter ;
2. valide cette maîtrise en **fraisant une pièce en mousse** ;
3. **détourne la machine vers une autre application** : un outil monté sur l'axe Z, commandé depuis le G-code, et un programme Python qui génère ce G-code.


## Planning

nous avons établi ce planning:

| Lundi | Mardi | Mercredi | Jeudi | Vendredi |
|-------|-------|----------|-------|----------|
| - Positionnement : CAO et impression 3D<br>- Positionnement : découpe laser | - Mettre la machine en service<br>- Fabriquer le porte-feutre<br>- Écrire son premier G-code<br>- Poser le zéro pièce et tracer au feutre | - Choisir son sujet<br>- Rédiger le cahier des charges<br>- Esquisser l'outil et se répartir le travail | - Monter l'outil sur la machine<br>- Essayer étape par étape<br>- Préparer la démonstration | - Faire la démonstration<br>- Finir le dépôt et ranger |
| - Positionnement : découpe laser<br>- Former l'équipe et répartir les rôles<br>- Créer son repo depuis le template<br>- Publier son site avec GitHub Pages<br>- Syntaxe Markdown<br>- Installation de VSCode<br>- Git et GitHub avec VSCode<br>- Tenir un journal de bord<br>- Auditer la machine | - Dessiner la pièce à fraiser<br>- Préparer le G-code avec Kiri:Moto<br>- Fraiser la pièce en mousse | - Dessiner et fabriquer l'outil<br>- Préparer la commande de l'outil<br>- Écrire le programme Python<br>- Essayer le programme au feutre | | |


## Cahier des charges

{: .a_modifier }
> Listez les fonctions attendues avec des critères **mesurables** :
> **FP** pour une fonction principale (ce que le projet doit faire),
> **FC** pour une fonction contrainte (ce à quoi il doit s'adapter).
> Flexibilité : de F0 (impératif) à F3 (négociable). Exemple :

| Fonction | Critère | Niveau attendu | Flexibilité |
|---|---|---|---|
| FP1 : trier les déchets | Taux de tri correct | ≥ 80 % sur 20 essais | F1 |
| FP2 : informer le visiteur | Lisibilité du panneau | Lisible à 2 m | F2 |
| FC1 : s'alimenter | Autonomie sur batterie | ≥ 4 h | F0 |
| FC2 : s'intégrer au tapis | Largeur | ≤ 1 m | F0 |
