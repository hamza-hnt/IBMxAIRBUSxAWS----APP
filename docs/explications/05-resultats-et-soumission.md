# 05 - Résultats et soumission

## Résultats OOF

Métriques finales principales:

| Modèle | Stage | Brier | AUC | Average precision |
| --- | --- | ---: | ---: | ---: |
| `optimized_blend` | platt + weighted | 0.120052 | 0.905946 | 0.915491 |
| `hist_gradient_boosting` | platt | 0.121019 | 0.903578 | 0.915644 |
| `random_forest` | platt | 0.133568 | 0.889007 | 0.891219 |
| `extra_trees` | platt | 0.143338 | 0.874516 | 0.880585 |
| `logistic_l2` | raw | 0.164536 | 0.834852 | 0.836800 |
| `dummy_prior` | raw | 0.249777 | 0.499046 | 0.484506 |

La baseline constante `0.5` donne un Brier de 0.25. Le prior local est très proche et donne `0.249777`. Le blend réduit donc fortement l'erreur OOF.

## Lecture des résultats

Le modèle apprend bien plus qu'un effet prior:

```text
Dummy prior Brier       : 0.249777
HistGB Brier            : 0.121019
Optimized blend Brier   : 0.120052
```

L'amélioration vient principalement:

- du bon cadrage de cible `T-24/T`;
- des features temporelles;
- des expositions cumulées au parking/humidité;
- de la capacité du boosting à capter les interactions non linéaires;
- de la calibration des probabilités.

## Soumissions générées

Le notebook génère trois fichiers:

| Fichier | Utilisation recommandée |
| --- | --- |
| `outputs/submission_sklearn_blend.csv` | soumission principale |
| `outputs/submission_hist_gradient_boosting.csv` | meilleure soumission modèle seul |
| `outputs/submission_conservative_shrink.csv` | variante prudente avec shrinkage vers le prior |

## Checks de validité

Chaque soumission vérifiée:

```text
lignes            : 14 303
colonnes          : id, corrosion_risk
NaN               : 0
probabilités      : dans [0, 1]
ordre des IDs     : identique à sample_submission-3.csv
```

Soumission principale:

```text
min corrosion_risk  : 0.0377828
mean corrosion_risk : 0.4344001
max corrosion_risk  : 0.9845675
```

Variante conservative:

```text
min corrosion_risk  : 0.1495969
mean corrosion_risk : 0.4470599
max corrosion_risk  : 0.8596855
```

## Pourquoi proposer plusieurs fichiers

La soumission principale optimise le score OOF.

La soumission HistGB seule sert de fallback:

- modèle plus simple à expliquer;
- très proche du blend;
- moins de dépendance à l'optimisation de poids.

La soumission conservative sert si l'on veut réduire le risque de probabilités trop extrêmes:

- utile si le leaderboard public semble instable;
- moins agressive dans les hauts et bas risques;
- potentiellement plus robuste si la distribution test diffère du train.

## Fichiers de diagnostic

Le notebook sauvegarde aussi:

- `outputs/model_report_with_blend.csv`: toutes les métriques principales;
- `outputs/blend_weights.csv`: poids du blend;
- `outputs/feature_importance_extra_trees.csv`: variables les plus importantes;
- `outputs/reliability_blend.csv`: calibration par bins.

Ces fichiers sont utiles pour défendre la démarche sans rouvrir tout le notebook.

## Limites

Le dataset labellisé final est petit:

```text
1 270 points labellisés
```

Conséquences:

- il faut éviter les modèles trop complexes;
- le score OOF peut varier selon les folds;
- les importances de features sont indicatives, pas causales;
- il faut rester prudent sur les probabilités extrêmes.

Le modèle ne dispose pas:

- des vraies dates de C-check;
- des colonnes de livraison dans le test;
- des aéroports explicites;
- des trajectoires de vol brutes.

Le modèle travaille donc sur l'agrégation mensuelle fournie par Kaggle.

## Améliorations possibles

Si on a plus de temps:

1. Tester LightGBM ou CatBoost.
2. Ajouter une calibration isotonic contrôlée si plus de données ou si les bins montrent un gap fort.
3. Faire une sélection de features pour réduire le bruit.
4. Tester un post-processing monotone par avion, uniquement s'il améliore l'OOF.
5. Faire des analyses de stabilité par année ou par mois.
6. Générer des SHAP values si la librairie est disponible.

## Défense orale

Phrase simple à utiliser:

> La soumission principale est un blend calibré de modèles scikit-learn, validé en group split par avion. Elle bat largement le prior OOF et produit un CSV complet, ordonné comme Kaggle l'attend, avec des probabilités bornées et sans valeurs manquantes.
