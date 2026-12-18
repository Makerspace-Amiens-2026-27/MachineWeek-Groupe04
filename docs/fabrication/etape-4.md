---
layout: default
title: "Étape 4 : gcodes et tests"
parent: Fabrication et assemblage
nav_order: 4
---
## G-codes utilisés

Le G-code de déplacement des 10 jetons a été généré avec Copilot, puis adapté par l'équipe (`M8` remplacé par `M3 S1000`, `M9` par `M5`). La demande faite à l'IA, les déplacements obtenus et le code complet sont sur la page [Programme G-code]({{ '/conception/Sofware.md/software.html' | relative_url }}).

Chaque jeton suit la même séquence : aller au-dessus du jeton, descendre, aspirer, attendre 1 s, remonter, aller à la case d'arrivée, descendre, lâcher, attendre 1 s, remonter. Le programme se termine par l'arrêt de la pompe et le retour à `X0 Y0`.

[Programme G-code]({{ '/conception/software/software.html' | relative_url }})

## Tests

Nous avons réalisé **plusieurs essais**, car l'aspiration de la ventouse n'était pas satisfaisante : elle aspirait, mais pas assez fort pour tenir les jetons de façon fiable.

### Vérification des exigences

| Exigence du cahier des charges | Comment nous la vérifions | Résultat |
|--------------------------------|---------------------------|----------|
| La machine prend un jeton avec la ventouse et la pompe | On regarde si le jeton est aspiré à la prise |✅|
| Le jeton reste accroché pendant le déplacement | On regarde s'il tombe avant d'arriver |✅|
| Chaque jeton est déposé dans sa case, sans dépasser | On compare la position finale à la case (marge de 5 mm de chaque côté) |✅ |
| Les jetons sont déplacés du n°1 au n°10 | On suit l'ordre des déplacements |✅|
| La tâche dure 10 minutes au maximum | Chronomètre, du premier mouvement au retour au point de départ | 4min 14 |
| La machine s'arrête et revient à son point de départ | On regarde la position finale de la machine |✅ |



## Analyse

**Le problème principal que l'on a rencontré l'aspiration.** La ventouse aspire, mais l'aspiration n'est pas assez forte ou pas assez régulière pour tenir un jeton pendant tout le déplacement. C'est ce qui nous a obligés à refaire plusieurs essais.

**Ce que nous avons changé pour y remédier :** changer la force dans le gcode.

**Conclusion :** à la fin des essais, le critère de réussite (10 jetons sur 10 dans leur case, en moins de 10 minutes) est atteint.