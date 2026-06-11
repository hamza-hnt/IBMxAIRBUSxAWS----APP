# Approche finale V7 pseudo-negatifs

## Idee centrale

Le challenge score deux points par avion:

```text
T-24 mois -> sain
T mois    -> corrosion observee
```

Le probleme est que l'entrainement strict sur ces deux points donne peu de lignes labellisees. La version finale augmente le signal en ajoutant des mois tres probablement sains:

```text
T-48 a T-30 mois -> pseudo-negatif, poids 0.30
```

Ces lignes ne remplacent pas la cible officielle: elles l'aident.

## Pourquoi c'est defendable metier

Si Airbus considere que l'avion est sain 24 mois avant l'observation, il est raisonnable de considerer que des mois encore plus anciens sont majoritairement sains. Le poids faible `0.30` limite le risque de bruit.

Cette strategie colle aussi a la dynamique corrosion:

- la corrosion est progressive;
- le risque monte avec les expositions cumulees;
- le modele doit distinguer une periode saine d'une phase de degradation.

## Features cles

La version finale utilise:

- expositions cumulees et glissantes 3/6/12/24 mois;
- `wetness = parking_ratio * humidite_relative * temperature_positive`;
- `salt_wet`, `acid_wet`, `pollution_wet`;
- signaux d'acceleration recente `accel_*`;
- dose compacte `corrosion_dose`;
- termes polynomiaux limites sur les features cumulatives majeures;
- encodage cyclique du mois.

## Modele final

Le notebook entraine un blend pseudo-negatif de:

- LightGBM;
- HistGradientBoosting;
- ExtraTrees;
- LogisticRegression.

Puis applique:

```text
p_final = 0.70 * p_blend + 0.30 * prior_train
```

Le shrink rend les probabilites plus robustes au public/private split du leaderboard.

## Artefact a defendre

```text
outputs/submission_v7_suggestion_pseudoneg_blend_shrink_070.csv
```

Tous les autres outputs exploratoires ont ete supprimes du repo nettoye.
