# 01 - Cadrage et cible officielle

## Objectif métier

Airbus cherche à anticiper les cas de corrosion sur les ailes afin d'améliorer la planification MRO:

- prioriser les avions à inspecter;
- préparer les pièces avant immobilisation;
- éviter les découvertes tardives au moment des checks;
- réduire les coûts de maintenance et le temps avion au sol;
- apporter une réponse concrète aux airlines.

Le phénomène dépend fortement de l'environnement subi au sol: humidité, température, sels marins, pollution, précipitations et temps de parking. Le modèle doit donc transformer un historique environnemental mensuel en probabilité de corrosion.

## Objectif Kaggle

Kaggle demande une prédiction `corrosion_risk` pour chaque ligne de `environment_test.csv`.

Le format final est:

```csv
id,corrosion_risk
74b7d1_2020-01,0.321283
```

avec:

```text
id = aircraft_id + "_" + year_month
corrosion_risk in [0, 1]
```

Même si toutes les lignes mensuelles doivent être fournies, le score Kaggle est calculé seulement sur les points de référence cachés du test.

## Pourquoi ce n'est pas une classification classique

La métrique est le Brier score:

```text
Brier = mean((p_i - y_i)^2)
```

Le Brier score mesure la qualité des probabilités. Une probabilité trop confiante est très pénalisée si elle est fausse.

Exemples:

```text
p = 0.90, y = 0 -> erreur = 0.81
p = 0.15, y = 0 -> erreur = 0.0225
p = 0.75, y = 1 -> erreur = 0.0625
```

Conséquence: on ne cherche pas seulement à classer les avions du plus risqué au moins risqué. On cherche une probabilité bien calibrée.

## Convention officielle de cible

La cible est reconstruite à partir de `corrosions_training.csv`.

Pour chaque avion:

```text
mois de première observation de corrosion T      -> corrosion_risk = 1
mois exactement 24 mois avant T, donc T - 24     -> corrosion_risk = 0
```

Cette convention a été explicitée dans la page Kaggle. Elle représente l'hypothèse Airbus suivante:

- au mois `T`, la corrosion est observée;
- deux ans avant cette observation, l'avion est considéré sain;
- entre ces deux dates, le phénomène peut évoluer de façon non linéaire.

## Choix technique dans le notebook

Le notebook crée `target_all` avec deux lignes par avion:

```python
positive:
    aircraft_id, obs_month, corrosion_risk = 1

negative:
    aircraft_id, obs_month - 24, corrosion_risk = 0
```

Puis il fait un inner join avec `environment_training.csv`:

```python
target_present = target_all.merge(
    train_keys,
    on=["aircraft_id", "year_month"],
    how="inner",
)
```

Ce inner join est important: certains points `T` ou `T-24` n'existent pas dans l'historique environnemental local. Il vaut mieux les exclure proprement que créer des lignes artificielles.

## Chiffres obtenus

Avec les fichiers locaux:

```text
points théoriques              : 1 580
points présents dans env train : 1 270
labels positifs présents       : 616
labels négatifs présents       : 654
avions avec 2 points présents  : 571
avions avec 1 point présent    : 128
avions avec 0 point présent    : 91
```

La cible finale est donc presque équilibrée:

```text
taux positif = 616 / 1 270 = 0.485
```

Ce point est très important: une ancienne lecture du problème pouvait faire penser à une cible "événement rare". Ce n'est pas le cas une fois la convention Kaggle appliquée.

## Ce que nous n'avons pas fait

Nous n'avons pas utilisé une cible cumulative:

```text
y = 1 si year_month >= observation_month
```

Pourquoi: Kaggle ne score pas cette définition.

Nous n'avons pas utilisé une cible événement rare:

```text
y = 1 si year_month == observation_month, sinon 0
```

Pourquoi: Kaggle ne demande pas de prédire le seul mois exact dans un historique complet. Il demande de produire des probabilités pour tout le fichier, mais il score deux points de référence par avion.

Nous n'avons pas utilisé `observation_date` comme feature.

Pourquoi: ce serait une fuite de cible. `observation_date` sert uniquement à reconstruire les labels du train.

## Défense orale

Phrase simple à utiliser:

> Nous avons d'abord verrouillé la définition exacte de la cible Kaggle. Le modèle n'apprend pas une corrosion "présente tous les mois après T"; il apprend à distinguer un point sain officiel deux ans avant observation d'un point positif au mois d'observation. Toute la validation et la calibration sont construites sur cette convention.
