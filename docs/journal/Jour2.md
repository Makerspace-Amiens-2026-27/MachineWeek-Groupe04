---
layout: default
title: "Jour 2"
parent: Journal de bord

---

# Jour 2

- Fabrication du porte-feutre
- Test du porte-feutre sur la machine


## Test de mise en route : code du morpion

Pour tester la mise en route de la machine, nous avons écrit un programme G-code qui dessine une **partie de morpion**.

Nous avons d’abord émis la demande suivante à Copilot 

« je travaille sur une vevor 3018, il me faudrait un code pour faire un morpion, avec comme signe la croix et le cercle et une grille de 3 cases par 3 cases » 

Ensuite Copilot nous propose de remplir directement les cases, j’ai donc accepté et il m’a donné un code : 

<details>
<summary>Voir le code complet</summary>

```gcode
Code pour le morpion (reste à tester en vrai)
G21

G90

G0 Z5

; ===== GRILLE =====

G0 X30 Y0

G1 Z-1 F200

G1 X30 Y90 F500

G0 Z5

G0 X60 Y0

G1 Z-1 F200

G1 X60 Y90 F500

G0 Z5

G0 X0 Y30

G1 Z-1 F200

G1 X90 Y30 F500

G0 Z5

G0 X0 Y60

G1 Z-1 F200

G1 X90 Y60 F500

G0 Z5

; ===== FONCTIONS DESSIN =====

; Croix : 20 mm de largeur

; Cercle : rayon 10 mm

; X Case 1 (haut gauche)

G0 X5 Y65

G1 Z-1

G1 X25 Y85

G0 Z5

G0 X25 Y65

G1 Z-1

G1 X5 Y85

G0 Z5

; O Case 2 (haut centre)

G0 X55 Y75

G1 Z-1

G2 X55 Y75 I-10 J0

G0 Z5

; X Case 3 (haut droite)

G0 X65 Y65

G1 Z-1

G1 X85 Y85

G0 Z5

G0 X85 Y65

G1 Z-1

G1 X65 Y85

G0 Z5

; O Case 4 (milieu gauche)

G0 X25 Y45

G1 Z-1

G2 X25 Y45 I-10 J0

G0 Z5

; X Case 5 (centre)

G0 X35 Y35

G1 Z-1

G1 X55 Y55

G0 Z5

G0 X55 Y35

G1 Z-1

G1 X35 Y55

G0 Z5

; O Case 6 (milieu droite)

G0 X85 Y45

G1 Z-1

G2 X85 Y45 I-10 J0

G0 Z5

; X Case 7 (bas gauche)

G0 X5 Y5

G1 Z-1

G1 X25 Y25

G0 Z5

G0 X25 Y5

G1 Z-1

G1 X5 Y25

G0 Z5

; O Case 8 (bas centre)

G0 X55 Y15

G1 Z-1

G2 X55 Y15 I-10 J0

G0 Z5

; X Case 9 (bas droite)

G0 X65 Y5

G1 Z-1

G1 X85 Y25

G0 Z5

G0 X85 Y5

G1 Z-1

G1 X65 Y25

G0 Z5

G0 X0 Y0

M30
```

</details>

## Réalisation du support pour stylo
![Texte alternatif]({{ '/assets/images/3D_1.png' | relative_url }})
![Texte alternatif]({{ '/assets/images/3D_2.png' | relative_url }})
![Texte alternatif]({{ '/assets/images/3D_3.png' | relative_url }})

## Problèmes rencontrés

### Casse de la machine
Après installation du stylo sur le support créée, un mauvais réglage du déplacement sur l'axe Z a provoqué la casse d'une pièce de la machine. En effet, le support avec le stylo est trop descendu et cela a forcé au contact du plateau créant une contrainte trop importante amenant à la casse de la pièce qui coulisse sur l'axe X et maintient le moteur de l'axe Z. Voici une photo de la pièce cassée : 

![Texte alternatif]({{ '/assets/images/pièce cassée.jpg' | relative_url }})