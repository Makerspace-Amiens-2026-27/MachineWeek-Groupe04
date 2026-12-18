---
layout: default
title: Audit
parent: Firmware
grand_parent: Conception
nav_order: 1
---

# Audit firmware

## Version

- Firmware : **GRBL 1.1h** (build du 25/08/2019)
- Options : `VS,15,128`

## Paramètres des axes

| Paramètre | X | Y | Z |
|-----------|---|---|---|
| Résolution (`$100` à `$102`) | 800 pas/mm | 800 pas/mm | 800 pas/mm |
| Vitesse max (`$110` à `$112`) | 1200 mm/min | 1200 mm/min | 1000 mm/min |
| Accélération (`$120` à `$122`) | 50 mm/s² | 50 mm/s² | 20 mm/s² |
| Course max (`$130` à `$132`) | 200 mm | 200 mm | 100 mm |

## Sécurité et prise d'origine

| Paramètre | Valeur | Signification |
|-----------|--------|---------------|
| `$20` Limites logicielles | 0 | Désactivées |
| `$21` Limites matérielles | 0 | Désactivées |
| `$22` Prise d'origine (homing) | 0 | Désactivée |
| `$23` Sens de la prise d'origine | 0 | Sens par défaut sur tous les axes |
| `$27` Dégagement après prise d'origine | 1 mm | |

## Broche et mode

| Paramètre | Valeur | Signification |
|-----------|--------|---------------|
| `$30` Vitesse max broche | 1000 tr/min | |
| `$31` Vitesse min broche | 0 tr/min | |
| `$32` Mode laser | 0 | Mode fraiseuse (1 = mode laser) |
| `$13` Unités du rapport | 0 | Millimètres (1 = pouces) |

## Points d'attention

{: .warning }
Sans limites logicielles, matérielles ni prise d'origine, la machine ne connaît pas ses fins de course. Cela s'ajoute à l'absence de butées mécaniques (voir l'[audit mécanique]({{ '/conception/mecanique/audit.html' | relative_url }})).

Les valeurs de course `$130` à `$132` (200 × 200 × 100 mm) sont supérieures à la course mesurée sur la machine (3,5 cm en Z). Elles ne bloquent rien tant que les limites logicielles sont désactivées.

<details>
<summary>Sortie brute des commandes <code>$I</code> et <code>$$</code></summary>

```
>>> $I
[VER:1.1h.20190825:]
[OPT:VS,15,128]
ok
>>> $$
$0 = 10    (Step pulse time, microseconds)
$1 = 25    (Step idle delay, milliseconds)
$2 = 0    (Step pulse invert, mask)
$3 = 0    (Step direction invert, mask)
$4 = 0    (Invert step enable pin, boolean)
$5 = 0    (Invert limit pins, boolean)
$6 = 0    (Invert probe pin, boolean)
$10 = 1    (Status report options, mask)
$11 = 0.010    (Junction deviation, millimeters)
$12 = 0.002    (Arc tolerance, millimeters)
$13 = 0    (Report in inches, boolean)
$20 = 0    (Soft limits enable, boolean)
$21 = 0    (Hard limits enable, boolean)
$22 = 0    (Homing cycle enable, boolean)
$23 = 0    (Homing direction invert, mask)
$24 = 25.000    (Homing locate feed rate, mm/min)
$25 = 500.000    (Homing search seek rate, mm/min)
$26 = 250    (Homing switch debounce delay, milliseconds)
$27 = 1.000    (Homing switch pull-off distance, millimeters)
$30 = 1000    (Maximum spindle speed, RPM)
$31 = 0    (Minimum spindle speed, RPM)
$32 = 0    (Laser-mode enable, boolean)
$100 = 800.000    (X-axis travel resolution, step/mm)
$101 = 800.000    (Y-axis travel resolution, step/mm)
$102 = 800.000    (Z-axis travel resolution, step/mm)
$110 = 1200.000    (X-axis maximum rate, mm/min)
$111 = 1200.000    (Y-axis maximum rate, mm/min)
$112 = 1000.000    (Z-axis maximum rate, mm/min)
$120 = 50.000    (X-axis acceleration, mm/sec^2)
$121 = 50.000    (Y-axis acceleration, mm/sec^2)
$122 = 20.000    (Z-axis acceleration, mm/sec^2)
$130 = 200.000    (X-axis maximum travel, millimeters)
$131 = 200.000    (Y-axis maximum travel, millimeters)
$132 = 100.000    (Z-axis maximum travel, millimeters)
ok
```

</details>