---
title: Accueil
layout: home
nav_order: 1
---

# Prendre et ranger

Documentation du projet de l'équipe **Groupe 04**, réalisé pendant la **Machine Week** du MakerSpace d'Amiens (14 au 18 décembre 2026).

Nous avons transformé une fraiseuse **VEVOR 3018** en machine de rangement : la fraise est remplacée par une **ventouse** reliée à une pompe à vide. La machine prend 10 jetons numérotés sur une grille de départ et les place dans leur case sur une grille d'arrivée, du n°1 au n°10. Le G-code de la tâche est généré par un programme Python.

[Cahier des charges](conception/cahier-des-charges/){: .btn .btn-primary .mr-2 }
[Journal de bord](journal/){: .btn }

## Le projet en bref

| | |
|---|---|
| **Machine** | VEVOR 3018, firmware GRBL 1.1h |
| **Outil** | Ventouse sur l'axe Z, pompe à vide (`M3` aspire, `M5` lâche) |
| **Tâche** | Déplacer 10 jetons de 30 mm de la grille de départ à la grille d'arrivée |
| **Programme** | Script Python qui génère le G-code |
| **Critère de réussite** | 10 jetons sur 10 dans leur case, machine revenue à son point de départ |

## Documentation

| | |
|---------|---------|
| [Objectifs du projet](objectifs/) | Objectifs et planning de la semaine |
| [Équipe et rôles](equipe/) | Répartition des rôles |
| [Cahier des charges](conception/cahier-des-charges/) | Exigences et critère de réussite |
| [Électronique](conception/electronique/) | Câblage des axes et de la pompe |
| [Firmware](conception/firmware/) | Version GRBL et réglages |
| [Mécanique](conception/mecanique/) | Axes, transmission, points d'attention |
| [Software](conception/software/) | Programme Python, Kiri:Moto, G-code |
| [Fabrication et assemblage](fabrication/) | Guide pour refaire le projet |
| [Journal de bord](journal/) | Suivi jour par jour |