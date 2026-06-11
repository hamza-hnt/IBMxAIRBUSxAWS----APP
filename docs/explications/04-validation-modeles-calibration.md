# Validation, modeles et calibration

## Protocole

La validation respecte la contrainte principale du challenge: ne pas melanger les points d'un meme avion entre train et validation.

Le notebook utilise:

```text
StratifiedGroupKFold(n_splits=5, group=aircraft_id)
```

La stratification combine:

- le label officiel `0/1`;
- un quartile d'age/profondeur d'historique via `months_since_first_env`.

Objectif: eviter des folds trop faciles ou trop difficiles selon la maturite de l'avion.

## Cible officielle

La cible officielle reste la reference de calibration:

```text
T        -> corrosion_risk = 1
T - 24   -> corrosion_risk = 0
```

Ces points sont reconstruits depuis `corrosions_training.csv`, puis merges avec `environment_training.csv`.

## Extension pseudo-negative

La meilleure version ajoute des pseudo-negatifs:

```text
mois entre T-48 et T-30 -> corrosion_risk = 0, sample_weight = 0.30
```

Intuition:

- Airbus indique que `T-24` est suppose sain;
- les mois encore plus loin de l'observation sont tres probablement sains;
- on les utilise avec un poids faible pour ne pas contredire la cible officielle.

Important: les pseudo-negatifs servent a entrainer le modele, mais la calibration et l'evaluation locale restent faites sur les vrais points officiels `T/T-24`.

## Modeles

Le notebook entraine quatre familles sur la version pseudo-negative:

- `logistic_l2`;
- `hist_gradient_boosting`;
- `lightgbm`;
- `extra_trees`.

LightGBM est active dans l'environnement local grace a `libomp`.

## Calibration

Chaque modele produit des predictions out-of-fold. Le notebook applique ensuite:

1. calibration Platt sur les predictions OOF;
2. recherche d'un shrink vers le prior train;
3. blend optimise des modeles pseudo-negatifs;
4. shrink final manuel a `alpha = 0.70` pour le fichier Kaggle defendu.

Formule finale:

```text
p_final = 0.70 * p_pseudoneg_blend + 0.30 * prior_train
prior_train ~= 0.485
```

Ce shrink est important pour le Brier score: il conserve le ranking du modele tout en reduisant l'exces de confiance.
