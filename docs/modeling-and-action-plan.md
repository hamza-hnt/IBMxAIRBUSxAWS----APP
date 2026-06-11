# Plan d'action final

## Objectif

Defendre et reproduire la soumission finale:

```text
outputs/submission_v7_suggestion_pseudoneg_blend_shrink_070.csv
```

Le notebook canonique est:

```text
src.ipynb
```

## Pipeline final

1. Charger les CSV Kaggle locaux.
2. Reconstruire la cible officielle:
   - `T = 1`;
   - `T-24 = 0`.
3. Ajouter les pseudo-negatifs:
   - mois entre `T-48` et `T-30`;
   - label `0`;
   - `sample_weight = 0.30`.
4. Construire les features physiques:
   - parking ratio;
   - humidite, temperature, point de rosee;
   - sels marins, poussiere, polluants acides;
   - expositions cumulees et rolling windows;
   - signaux d'acceleration;
   - dose compacte de corrosion.
5. Entrainer les modeles tabulaires:
   - LightGBM;
   - HistGradientBoosting;
   - ExtraTrees;
   - LogisticRegression.
6. Calibrer sur les vrais points officiels `T/T-24`.
7. Blender les modeles.
8. Appliquer le shrink final:

```text
p_final = 0.70 * p_blend + 0.30 * prior_train
```

## Validation

La validation se fait par avion, jamais par ligne aleatoire:

```text
StratifiedGroupKFold(group=aircraft_id)
```

La stratification combine le label officiel et un quartile de maturite de l'historique.

## Checklist avant soumission

- CSV avec deux colonnes: `id`, `corrosion_risk`;
- 14 303 lignes;
- ordre identique a `data/sample_submission-3.csv`;
- aucun NaN;
- probabilites dans `[0, 1]`;
- un seul fichier conserve dans `outputs/`.

## Message a defendre

Notre solution apprend la difference entre:

- une phase saine suffisamment eloignee de l'observation;
- une phase a risque au moment ou la corrosion est observee.

Les pseudo-negatifs sont faibles en poids, donc ils enrichissent le signal sans ecraser la convention officielle Airbus.
