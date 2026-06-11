# Pitch synthétique - Airbus Corrosion

## Problème

Airbus veut anticiper la corrosion des ailes avant qu'elle ne soit découverte trop tard en maintenance lourde. L'enjeu est opérationnel: réduire le temps MRO, mieux préparer les pièces, prioriser les inspections et améliorer la satisfaction airlines.

La corrosion dépend surtout de l'exposition au sol: humidité, sels marins, polluants, température et durée de parking.

## Notre approche

Nous avons construit un modèle de probabilité mensuelle de corrosion à partir de l'historique environnemental de chaque avion.

La cible suit exactement la convention Kaggle/Airbus:

```text
T-24 mois avant observation -> corrosion_risk = 0
mois d'observation T        -> corrosion_risk = 1
```

Le modèle apprend donc à distinguer un état sain deux ans avant observation d'un état à risque au mois d'observation.

## Données utilisées

Nous utilisons:

- météo METAR: température, humidité, point de rosée, précipitations;
- Copernicus: sels marins, poussières, sulfates, NOx, SO2, ozone et autres polluants;
- temps de parking mensuel;
- historique mensuel par avion.

Nous n'utilisons pas `aircraft_id` comme feature, seulement pour grouper les historiques et éviter les fuites en validation.

## Feature engineering clé

Nous avons transformé les variables brutes en indicateurs de corrosion:

- `parking_ratio`: part du mois passée au sol;
- `wetness`: humidité x parking x température positive;
- `sea_salt_total`, `acid_pollution`, `nox_total`;
- interactions comme `salt_wet` et `acid_wet`;
- expositions cumulées et fenêtres glissantes 3/6/12/24 mois.

L'idée métier: ce n'est pas une météo instantanée qui corrode l'avion, c'est l'exposition répétée et cumulée.

## Modélisation

Nous avons utilisé une approche scikit-learn reproductible:

- baseline prior;
- régression logistique;
- random forest;
- extra trees;
- histogram gradient boosting;
- blend optimisé des meilleurs modèles.

La validation est faite par avion avec `StratifiedGroupKFold`, pour éviter qu'un même avion apparaisse à la fois en train et en validation.

## Calibration

Kaggle utilise le Brier score. Il faut donc des probabilités fiables, pas seulement un bon classement.

Nous calibrons les modèles avec les prédictions out-of-fold, puis nous vérifions la calibration par bins.

## Résultats locaux

```text
Baseline prior Brier : 0.249777
Best single model    : 0.121019
Optimized blend      : 0.120052
AUC blend            : 0.905946
```

Le modèle principal divise fortement l'erreur Brier par rapport au prior.

## Soumission

Fichier principal:

```text
outputs/submission_sklearn_blend.csv
```

Checks:

```text
14 303 lignes
0 NaN
probabilités dans [0, 1]
ordre identique à sample_submission-3.csv
```

## Message final jury

Notre solution transforme les données météo, pollution et parking en probabilité mensuelle actionnable. Elle permettrait à Airbus et aux MRO de prioriser les inspections, préparer les pièces et réduire les coûts liés aux découvertes tardives de corrosion.
