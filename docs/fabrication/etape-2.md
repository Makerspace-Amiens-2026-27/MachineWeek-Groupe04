---
layout: default
title: "Étape 2 : support de pompe"
parent: Fabrication et assemblage
nav_order: 2
---

# Étape 2 : support de pompe

Le support fixe la pompe sur l'axe Z, à la place de la fraise.

## Modélisation

1. Partir d'un rectangle de **60 × 35 mm**, extrudé sur une hauteur de **5 cm**.
2. Placer le centre d'un cercle de **28 mm de diamètre** sur l'arête supérieure du bloc, pour avoir **2 mm de marge** autour de la pompe, puis extruder pour supprimer la matière.
3. Percer un trou de **25 × 25 mm**.
4. Percer un trou de **4,2 mm de diamètre de chaque côté**, pour y mettre un insert.

![Support de pompe, vue 1]({{ '/assets/images/supp1.png' | relative_url }})
![Support de pompe, vue 2]({{ '/assets/images/supp2.png' | relative_url }})
![Support de pompe, vue 3]({{ '/assets/images/supp3.png' | relative_url }})
![Support de pompe, vue 4]({{ '/assets/images/supp4.png' | relative_url }})
![Supports, vue 5]({{ '/assets/images/supp5.png' | relative_url }})
![Supports, vue 6]({{ '/assets/images/supp6.png' | relative_url }})

## Points d'attention

- Le support doit rester dans la **course de l'axe Z** (3,5 cm) : un mauvais réglage de l'axe Z a déjà cassé une pièce de la machine (voir le [journal du jour 2]({{ '/journal/jour2.html' | relative_url }})).


## Support de ventouse 
Pour réaliser le support de la ventouse, on a commencé par faire un rond de diamètre 46 ep2, puis un autre de d44 ep34.
Un de d8 ep34 et couper de d6 et ep 36 sur tout le solide.
Un cercle de d intérieure 14.5 et 14.7 extérieure et un autre pour relier au précédant solide d'ep 1 

Ce support relie la ventouse à la pompe par un tube. Il a été modélisé en CAO en plusieurs étapes.

![Support de ventouse terminé]({{ '/assets/images/ventouse-01.png' | relative_url }})

### Base et corps

1. Esquisser un cercle de **36 mm de diamètre** et l'extruder de **2 mm** : c'est la base.
2. Esquisser un cercle de **34 mm de diamètre** sur la base et l'extruder de **34 mm** : c'est le corps.

![Base, esquisse]({{ '/assets/images/ventouse-02.png' | relative_url }})
![Base, extrusion]({{ '/assets/images/ventouse-03.png' | relative_url }})
![Corps, esquisse]({{ '/assets/images/ventouse-04.png' | relative_url }})
![Corps, extrusion]({{ '/assets/images/ventouse-05.png' | relative_url }})

### Tube

3. Esquisser un cercle de **8 mm de diamètre** au centre du dessus du corps et l'extruder pour former le tube.
4. Percer un trou de **6 mm de diamètre**, sur **36 mm** de profondeur, à travers tout le solide : c'est le passage de l'air.

![Tube, esquisse]({{ '/assets/images/ventouse-06.png' | relative_url }})
![Tube, extrusion]({{ '/assets/images/ventouse-07.png' | relative_url }})

### Collerette de la ventouse

5. En haut du tube, esquisser deux cercles concentriques de **14,5 mm** (intérieur) et **17 mm** (extérieur), puis extruder la couronne.
6. Ajouter une seconde pièce de **1 mm d'épaisseur** qui relie cette couronne au tube.

![Collerette, esquisse]({{ '/assets/images/ventouse-08.png' | relative_url }})
![Collerette, extrusion]({{ '/assets/images/ventouse-09.png' | relative_url }})
![Liaison, vue 1]({{ '/assets/images/ventouse-10.png' | relative_url }})
![Liaison, vue 2]({{ '/assets/images/ventouse-11.png' | relative_url }})

### Perçage latéral et canal

![Perçage latéral]({{ '/assets/images/ventouse-12.png' | relative_url }})
![Canal]({{ '/assets/images/ventouse-13.png' | relative_url }})