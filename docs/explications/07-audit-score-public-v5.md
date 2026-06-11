# Audit score public et plan V5

## Contexte

La meilleure soumission publique actuelle est `outputs/submission_conservative_shrink.csv` avec un Brier public de **0.20485**. Elle améliore `outputs/submission_sklearn_blend.csv` (**0.21299**) en appliquant un shrink linéaire:

```text
p_conservative = 0.75 * p_blend + 0.25 * prior_train
prior_train = 0.485039
```

Ce résultat donne une information importante: le modèle V1 classe probablement les mois dans un ordre utile, mais ses probabilités sont trop dispersées ou trop confiantes pour le split public Kaggle.

## Points d'audit majeurs

### 1. Bug d'alignement dans `submission_hist_gradient_boosting.csv`

Le fichier `outputs/submission_hist_gradient_boosting.csv` est formellement valide, mais les probabilités ne sont pas associées aux bons `id`.

Dans `src.ipynb`, le blend est correctement reconstruit par merge sur `id`, mais le modèle seul est écrit ainsi:

```python
best_single = sample_submission[["id"]].copy()
best_single["corrosion_risk"] = best_single_pred
```

Or `best_single_pred` est dans l'ordre de `test_features`, trié par `aircraft_id` puis `date`, alors que `sample_submission` suit l'ordre brut de `environment_test.csv`. Résultat:

```text
corr(histgb actuel, blend) = -0.012
corr(histgb réparé, blend) = 0.995
```

Conclusion: il ne faut pas soumettre `outputs/submission_hist_gradient_boosting.csv` tel quel. Une version réparée a été générée:

```text
outputs/submission_v5_hist_gradient_boosting_fixed.csv
```

### 2. Validation locale trop optimiste

Le meilleur score local OOF était très bon:

```text
optimized_blend OOF Brier = 0.120052
hist_gradient_boosting OOF Brier = 0.121019
```

Mais le score public est autour de 0.205. Cela indique un shift important entre la validation locale et les points publics test. Les causes les plus probables sont:

- train aircraft livrés entre 2015 et 2024, test aircraft livrés en 2014;
- scoring public seulement sur deux points cachés par avion;
- features calendaires très fortes dans V1;
- calibration trop confiante sur les mois tardifs.

### 3. Features calendaires trop dominantes

Dans les importances ExtraTrees V1, les deux premières features sont:

```text
month_idx_global    0.051840
year                0.050400
```

Ce n'est pas forcément faux, car la corrosion augmente avec le temps. Mais sur le test, tous les avions sont de la cohorte 2014; apprendre le calendrier absolu peut se transformer en raccourci fragile.

V2 a retiré une partie de ce risque via des features d'âge, mais sa validation locale était moins bonne. Le bon axe n'est donc pas de jeter V1, mais de le rendre moins confiant et de corriger les sorties mal alignées.

## Lecture du score public connu

On dispose de deux points publics sur la même base de ranking:

```text
alpha = 1.00 -> Brier public 0.21299
alpha = 0.75 -> Brier public 0.20485
```

En supposant un score proche de 0.25 pour une prédiction constante autour du prior, une approximation par parabole donne un optimum de shrink autour de:

```text
alpha ~= 0.69 a 0.71
```

Cela justifie de tester en priorité une version légèrement plus shrinkée que `submission_conservative_shrink.csv`.

## Fichiers V5 générés

Toutes les soumissions V5 ont:

- 14 303 lignes;
- exactement l'ordre de `data/sample_submission-3.csv`;
- aucune valeur manquante;
- probabilités bornées entre 0 et 1.

Fichiers principaux:

```text
outputs/submission_v5_blend_shrink_070.csv
outputs/submission_v5_blend_shrink_065.csv
outputs/submission_v5_blend_shrink_080.csv
outputs/submission_v5_hist_gradient_boosting_fixed.csv
outputs/submission_v5_histgb_fixed_shrink_070.csv
outputs/submission_v5_histgb_fixed_shrink_075.csv
```

Fichiers exploratoires:

```text
outputs/submission_v5_blend_asym_hi55_lo85.csv
outputs/submission_v5_blend_asym_hi50_lo80.csv
outputs/submission_v5_blend_asym_hi60_lo90.csv
```

Résumé chiffré complet:

```text
outputs/submission_v5_audit_summary.csv
```

## Ordre de soumission recommandé

### 1. `submission_v5_blend_shrink_070.csv`

C'est la soumission la plus rationnelle à tester en premier. Elle garde exactement le ranking du meilleur modèle déjà validé publiquement, mais applique un shrink plus proche de l'optimum estimé par les deux scores publics connus.

Attente: petite amélioration possible par rapport à 0.20485, sans changer brutalement le comportement du modèle.

### 2. `submission_v5_histgb_fixed_shrink_070.csv`

HistGradientBoosting est le meilleur modèle individuel en OOF, et son ancien CSV était mal aligné. Cette version teste donc une hypothèse propre: modèle individuel fort + correction ID + calibration prudente.

Attente: peut battre le blend si le mélange RandomForest/Logistic ajoutait du bruit sur le public.

### 3. `submission_v5_blend_shrink_065.csv`

Variante plus conservatrice que 0.70. À tester si 0.70 améliore peu ou si le leaderboard indique que le modèle reste trop confiant.

Attente: utile si les faux positifs tardifs coûtent encore trop cher.

## Ce qu'il ne faut pas prioriser

### `submission_v3_event_timing_curve.csv`

Score public: **0.32360**. Elle est beaucoup trop extrême et prédit trop souvent des probabilités proches de 1. Elle ne doit plus être utilisée comme base de soumission.

### `submission_hist_gradient_boosting.csv`

Ce fichier est mal aligné. Il faut utiliser `submission_v5_hist_gradient_boosting_fixed.csv` ou ses variantes shrinkées.

### V4 heuristiques max-minus

Elles restent intéressantes comme hypothèse de compréhension du scoring, mais elles changent trop violemment la forme de la prédiction. Tant que V5 n'a pas été testé, elles sont moins prioritaires.

## Améliorations modèle à coder ensuite

1. Corriger le notebook V1 pour écrire tout modèle seul via merge sur `id`.
2. Ajouter une validation par cohorte temporelle et non seulement par `StratifiedGroupKFold`.
3. Réduire le poids des features calendaires directes (`year`, `month_idx_global`) ou les remplacer par un âge estimé plus stable.
4. Tester une calibration out-of-fold plus robuste: isotonic, Platt par fold, ou temperature scaling logit.
5. Optimiser directement une famille de shrink/calibration sur validation cohorte, pas seulement sur OOF random group.
6. Construire un modèle hazard mensuel monotone: le risque peut augmenter avec l'exposition cumulée, mais la probabilité ne doit pas devenir quasi certaine trop tôt.

