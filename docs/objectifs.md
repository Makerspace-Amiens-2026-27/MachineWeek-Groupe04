---
layout: default
title: Objectifs du projet
nav_order: 2
permalink: /objectifs/
---

# Objectifs du projet

## Le projet

Une fraiseuse CNC est un **portique XYZ piloté en G-code** : trois axes motorisés amènent un outil à une position précise. Remplacer la fraise par un autre outil permet de lui confier une tout autre tâche.

Pendant la **Machine Week**, notre équipe :

1. prend en main une fraiseuse **VEVOR 3018**, apprend à la régler et à la piloter ;
2. valide cette maîtrise en **fraisant une pièce en mousse** ;
3. **détourne la machine vers une autre application** : un outil monté sur l'axe Z, commandé depuis le G-code, et un programme Python qui génère ce G-code.

## Notre sujet

Nous avons choisi de **ranger et déplacer des objets avec une ventouse** (voir le [cahier des charges]({{ '/conception/cahier-des-charges/' | relative_url }})). Ce sujet exploite directement ce que la fraiseuse fait de mieux : se positionner avec précision en X, Y et Z. Il fait travailler les trois domaines du projet : un support imprimé en 3D, la commande électronique de l'aspiration et un programme Python qui génère le G-code.

## Planning

| Lundi | Mardi | Mercredi | Jeudi | Vendredi |
|-------|-------|----------|-------|----------|
| - Positionnement : CAO et impression 3D<br>- Positionnement : découpe laser | - Mettre la machine en service<br>- Fabriquer le porte-feutre<br>- Écrire son premier G-code<br>- Poser le zéro pièce et tracer au feutre | - Choisir son sujet<br>- Rédiger le cahier des charges<br>- Esquisser l'outil et se répartir le travail | - Monter l'outil sur la machine<br>- Essayer étape par étape<br>- Préparer la démonstration | - Faire la démonstration<br>- Finir le dépôt et ranger |
| - Positionnement : découpe laser<br>- Former l'équipe et répartir les rôles<br>- Créer son repo depuis le template<br>- Publier son site avec GitHub Pages<br>- Syntaxe Markdown<br>- Installation de VSCode<br>- Git et GitHub avec VSCode<br>- Tenir un journal de bord<br>- Auditer la machine | - Dessiner la pièce à fraiser<br>- Préparer le G-code avec Kiri:Moto<br>- Fraiser la pièce en mousse | - Dessiner et fabriquer l'outil<br>- Préparer la commande de l'outil<br>- Écrire le programme Python<br>- Essayer le programme au feutre | | |

Le détail de ce qui a réellement été fait chaque jour est dans le [journal de bord]({{ '/journal/' | relative_url }}).