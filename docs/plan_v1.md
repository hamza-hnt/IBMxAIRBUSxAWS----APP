# STRATÉGIE ML CORRIGÉE - AIRBUS CORROSION HACKATHON

Ce plan remplace la version initiale qui traitait la cible comme ambiguë. Après lecture de Kaggle, la cible est officielle et non ambiguë:

- mois de première observation de corrosion: `corrosion_risk = 1`;
- mois exactement 24 mois avant cette observation: `corrosion_risk = 0`;
- le fichier de soumission doit prédire tous les mois du test, mais Kaggle score seulement ces points de référence cachés.

Le problème devient donc: apprendre une probabilité calibrée à partir de deux points de référence par avion, puis appliquer le modèle à tout l'historique mensuel test.

---

## 0. Objectif exact

Pour chaque ligne de `environment_test.csv`, prédire:

```text
id = aircraft_id + "_" + year_month
corrosion_risk in [0, 1]
```

La métrique est le Brier score:

```text
Brier = mean((p_i - y_i)^2)
```

Une prédiction trop confiante est fortement pénalisée. La stratégie gagnante doit donc combiner:

- features physiques crédibles;
- validation sans fuite par `aircraft_id`;
- calibration des probabilités;
- soumission complète dans l'ordre de `sample_submission-3.csv`.

---

## 1. Constats sur les fichiers fournis

Fichiers locaux:

```text
environment_training.csv  : 63 524 lignes, 758 aircraft_id
environment_test.csv      : 14 303 lignes, 142 aircraft_id
corrosions_training.csv   : 790 observations, 790 aircraft_id uniques
sample_submission-3.csv   : 14 303 lignes
```

Points importants:

- pas d'overlap entre les `aircraft_id` train et test;
- ne pas utiliser `aircraft_id` comme feature brute;
- `aircraft_delivery_year/month` existe côté corrosion train, mais pas côté test;
- Kaggle précise que les avions test sont livrés en 2014, mais cette info n'est pas dans `environment_test.csv`.

Conséquence:

- utiliser `aircraft_id` uniquement pour split, cumul, rolling et tri temporel;
- privilégier `months_since_first_env`, `month_idx_global`, cumul d'exposition et features de parking;
- si on utilise l'âge, le faire explicitement et documenter le fallback côté test.

---

## 2. Cible officielle Kaggle

Créer `obs_month = floor_month(observation_date)`.

Pour chaque ligne de `corrosions_training.csv`:

```text
(aircraft_id, obs_month)      -> y = 1
(aircraft_id, obs_month - 24) -> y = 0
```

Puis faire un inner join avec `environment_training.csv` sur:

```text
aircraft_id, year_month
```

Avec les CSV locaux, on observe:

```text
points théoriques             : 1 580
points présents dans env train : 1 270
labels positifs présents       : 616
labels négatifs présents       : 654
```

Il ne faut pas entraîner une cible cumulative `year_month >= obs_month`, ni une cible événement rare `year_month == obs_month`. Ces formulations étaient des hypothèses utiles avant lecture de Kaggle, mais elles ne sont pas la convention officielle.

---

## 3. Validation correcte

Ne jamais faire un `train_test_split` aléatoire sur les lignes.

Les deux points d'un même avion sont corrélés. Si `T-24` tombe dans train et `T` dans validation, le score local devient trop optimiste.

Validation recommandée:

```python
StratifiedGroupKFold(
    n_splits=5,
    shuffle=True,
    random_state=42,
)
```

avec:

```text
y = corrosion_risk
groups = aircraft_id
```

Toute décision modèle/features/calibration doit être pilotée par l'OOF Brier score. L'AUC et l'average precision peuvent aider au diagnostic, mais ne doivent pas choisir la soumission.

---

## 4. Feature engineering physique

### Temps

Créer:

```text
date
year
month
month_idx_global
month_sin, month_cos
months_since_first_env
months_since_first_env_log
```

### Sol / vol

Créer:

```text
month_minutes = days_in_month * 1440
parking_ratio = total_parking_minutes / month_minutes
flight_ratio = 1 - parking_ratio
ground_to_flight_ratio = total_parking_minutes / (month_minutes - total_parking_minutes + 1)
log_ground_to_flight_ratio = log1p(ground_to_flight_ratio)
```

### Agrégats environnementaux

Créer:

```text
sea_salt_total
dust_total
organic_total
black_carbon_total
nox_total
acid_pollution
oxidants
```

### Corrosion / matériaux

Créer:

```text
rh_frac = metar_relative_humidity / 100
dewpoint_spread = metar_temperature_c - metar_dew_point_c
wetness = parking_ratio * rh_frac * (metar_temperature_c > 0)
tow_60, tow_70, tow_80, tow_90
salt_wet
salt_parking
acid_wet
pollution_wet
dust_wet
warm_wet
precip_parking
```

### Transformations logarithmiques

Les colonnes polluants/aérosols sont très asymétriques. Garder les brutes pour les arbres, et ajouter des `log1p` robustes pour les modèles linéaires:

```text
log1p_scaled_feature = log1p(feature / median_positive_feature)
```

---

## 5. Features cumulées et rolling

Trier par:

```text
aircraft_id, date
```

Créer des features d'exposition avant le mois courant. Pour respecter "prior to that date", utiliser `shift(1)` avant les cumul/rolling:

```text
prev_wetness = groupby(aircraft_id).wetness.shift(1)
cum_wetness = cumsum(prev_wetness)
rolling_mean_12m_wetness = rolling(12).mean(prev_wetness)
```

Fenêtres recommandées:

```text
3, 6, 12, 24 mois
```

Features à cumuler/roller en priorité:

```text
parking_ratio
wetness
tow_70, tow_80, tow_90
sea_salt_total
salt_wet
acid_pollution
acid_wet
pollution_wet
dust_total
metar_relative_humidity
metar_temperature_c
specific_humidity
metar_hour_precipitation
sulphur_dioxide_mass_mixing_ratio
nitrogen_dioxide_mass_mixing_ratio
hno3
```

---

## 6. Pooling train + test pour features

Faire le feature engineering sur:

```python
full_env = concat(environment_training, environment_test)
```

Autorisé et utile:

- mêmes colonnes train/test;
- calcul des features temporelles par avion;
- mêmes transformations log;
- diagnostics de distribution.

Interdit:

- utiliser les labels du test;
- target-encoder `aircraft_id`;
- utiliser `observation_date` comme feature;
- normaliser avec la cible.

---

## 7. Modèles recommandés, priorité scikit-learn

Commencer simple et robuste:

1. `DummyClassifier(strategy="prior")` pour baseline.
2. `LogisticRegression` avec imputation + scaling.
3. `HistGradientBoostingClassifier` avec imputation.
4. `ExtraTreesClassifier` ou `RandomForestClassifier`.
5. Blend moyen ou pondéré des meilleurs modèles OOF.

Si le temps le permet, tester ensuite LightGBM/CatBoost. Mais le notebook initial doit rester reproductible avec scikit-learn.

Éviter les poids de classe agressifs: ils peuvent améliorer le ranking mais dégrader la calibration Brier.

---

## 8. Calibration

Le Brier score récompense les probabilités fiables.

À produire:

- OOF predictions par modèle;
- Brier OOF;
- reliability table par bins;
- calibration sigmoid ou isotonic si elle améliore l'OOF.

Méthodes:

- `CalibratedClassifierCV` en validation croisée si simple;
- calibration OOF maison avec `LogisticRegression` sur le logit des probabilités brutes;
- shrinkage vers le prior:

```text
p_final = alpha * p_model + (1 - alpha) * p_prior
```

Tester `alpha` sur OOF, pas à l'intuition.

---

## 9. Post-processing temporel

Même si Kaggle score seulement deux points cachés par avion, la soumission doit couvrir tout l'historique mensuel.

À tester sur OOF avant d'appliquer:

- clipping conservateur dans `[0.01, 0.99]`;
- shrinkage vers le prior;
- monotonisation douce par avion avec `cummax` si elle améliore la validation.

Attention: une monotonisation brutale peut dégrader si le modèle apprend des effets saisonniers utiles. Ne l'appliquer que si le Brier OOF s'améliore.

---

## 10. Métriques à logger

Pour chaque modèle:

```text
Brier Score
LogLoss
AUC
average_precision
predicted_mean
target_mean
calibration bins
```

La décision finale reste:

```text
OOF Brier Score minimal
```

---

## 11. Plan de submissions

Ne pas utiliser le leaderboard pour deviner la cible. Elle est officielle.

Créer plutôt des variantes contrôlées:

```text
submission_sklearn_blend.csv
submission_histgb_calibrated.csv
submission_conservative_shrink.csv
```

Chaque soumission doit:

- avoir exactement les IDs de `sample_submission-3.csv`;
- contenir 14 303 lignes;
- avoir `corrosion_risk` dans `[0, 1]`;
- ne pas contenir de NaN;
- être régénérable depuis le notebook.

---

## 12. Anti-leakage checklist

Interdictions:

- utiliser `aircraft_id` comme feature brute;
- split random par ligne;
- calibrer sur les prédictions in-sample;
- utiliser `observation_date` comme feature;
- entraîner une cible non officielle à la place de `T-24/T`;
- target-encoder `aircraft_id`;
- normaliser avec labels test;
- oublier l'ordre de `sample_submission-3.csv`.

Obligatoire:

- split par `aircraft_id`;
- OOF predictions;
- calibration sur OOF;
- même feature pipeline train/test;
- tri par `aircraft_id/date` avant rolling/cumulative;
- `shift(1)` pour les expositions avant date;
- contrôle NaN/inf;
- clip final dans `[0, 1]`;
- respect de l'ordre de sample submission.

---

## 13. Priorité d'implémentation notebook

1. Chargement + audit des données.
2. Construction cible officielle `T-24/T`.
3. Feature engineering physique + cumul/rolling.
4. Join target/features.
5. Validation `StratifiedGroupKFold`.
6. Baselines scikit-learn.
7. Calibration/shrinkage.
8. Comparaison OOF Brier.
9. Entraînement final sur tous les points labellisés.
10. Génération `submission.csv`.
11. Graphiques utiles au rapport et pitch.

Le meilleur gain attendu vient de la bonne cible, des features d'exposition et de la calibration, pas d'un modèle inutilement complexe.
