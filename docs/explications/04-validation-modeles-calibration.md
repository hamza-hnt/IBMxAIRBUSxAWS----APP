# 04 - Validation, modèles et calibration

## Protocole de validation

Le notebook utilise:

```python
StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=42)
```

avec:

```text
y      = corrosion_risk
groups = aircraft_id
```

Pourquoi:

- les deux points `T-24` et `T` d'un même avion sont corrélés;
- un split aléatoire par ligne pourrait mettre `T-24` dans le train et `T` en validation;
- cela créerait une fuite indirecte et un score local trop optimiste.

Le split groupé force le modèle à généraliser à des avions jamais vus, ce qui ressemble mieux au test Kaggle.

## Pourquoi utiliser OOF

OOF signifie "out-of-fold". Chaque prédiction OOF est faite par un modèle qui n'a pas vu cette ligne en entraînement.

Le notebook utilise les OOF pour:

- comparer les modèles;
- calibrer les probabilités;
- optimiser le blend;
- produire des reliability tables.

Cela évite d'évaluer ou calibrer sur des prédictions in-sample trop optimistes.

## Modèles testés

Le notebook favorise scikit-learn:

1. `DummyClassifier(strategy="prior")`
2. `LogisticRegression`
3. `HistGradientBoostingClassifier`
4. `ExtraTreesClassifier`
5. `RandomForestClassifier`

## Rôle de chaque modèle

### DummyClassifier

Baseline minimale. Il prédit le prior global.

Intérêt:

- vérifier que le pipeline fonctionne;
- donner un seuil de référence.

Résultat OOF:

```text
Brier raw = 0.249777
```

### LogisticRegression

Modèle linéaire régularisé.

Pipeline:

```text
SimpleImputer(median)
StandardScaler
LogisticRegression(C=0.35, max_iter=5000)
```

Intérêt:

- modèle explicable;
- utile pour capter les effets monotones simples;
- apporte une diversité au blend.

Limite:

- les interactions non linéaires sont difficiles malgré les features construites.

Résultat OOF final:

```text
Brier = 0.165041
AUC   = 0.834852
```

### HistGradientBoostingClassifier

Modèle arbre boosting scikit-learn.

Paramètres principaux:

```text
max_iter=350
learning_rate=0.035
max_leaf_nodes=15
min_samples_leaf=20
l2_regularization=0.15
early_stopping=True
```

Intérêt:

- capte les non-linéarités;
- robuste aux interactions;
- souvent efficace sur données tabulaires;
- reste disponible dans scikit-learn.

Résultat OOF final:

```text
Brier = 0.121019
AUC   = 0.903578
```

C'est le meilleur modèle seul.

### ExtraTreesClassifier

Forêt d'arbres très randomisée.

Intérêt:

- apporte de la diversité;
- fournit un diagnostic simple d'importance de variables;
- moins sensible aux transformations d'échelle.

Résultat OOF final:

```text
Brier = 0.143338
AUC   = 0.874516
```

### RandomForestClassifier

Forêt d'arbres baggée.

Intérêt:

- modèle robuste;
- bon complément au boosting;
- prédictions souvent moins extrêmes.

Résultat OOF final:

```text
Brier = 0.133568
AUC   = 0.889007
```

## Calibration

La calibration est essentielle car Kaggle utilise le Brier score.

Le notebook applique une calibration de type Platt scaling:

```text
logit(p_cal) = a * logit(p_raw) + b
```

Implémentation:

- récupérer les prédictions OOF brutes;
- fitter une `LogisticRegression` sur `logit(p_raw)` vers `y`;
- appliquer le calibrateur aux prédictions test moyennées.

Pourquoi Platt plutôt qu'isotonic:

- dataset labellisé assez petit: 1 270 points;
- Platt est plus stable;
- isotonic peut surapprendre avec peu de points par zone.

## Shrinkage vers le prior

Le notebook teste ensuite:

```text
p_final = alpha * p_cal + (1 - alpha) * p_prior
```

avec plusieurs valeurs de `alpha`.

Objectif:

- réduire les probabilités trop agressives si cela améliore le Brier;
- garder une prédiction plus prudente.

Résultat:

```text
alpha optimal = 1.00 pour les meilleurs modèles
```

Interprétation: la calibration Platt suffisait; le shrinkage supplémentaire n'a pas amélioré l'OOF pour la soumission principale.

## Blend optimisé

Le notebook construit une matrice OOF:

```text
P = [p_histgb, p_random_forest, p_logistic, p_extra_trees]
```

Puis il optimise:

```text
minimize mean((P @ w - y)^2)
subject to:
    w_i >= 0
    sum(w_i) = 1
```

Poids obtenus:

| Modèle | Poids |
| --- | ---: |
| `hist_gradient_boosting` | 0.786819 |
| `random_forest` | 0.164350 |
| `logistic_l2` | 0.048831 |
| `extra_trees` | 0.000000 |

Résultat blend:

```text
Brier = 0.120052
AUC   = 0.905946
AP    = 0.915491
```

Le blend améliore légèrement le meilleur modèle seul.

## Reliability table

Le notebook crée une table de calibration en 10 bins.

Extraits:

| Bin | Count | Mean pred | Mean true | Gap |
| --- | ---: | ---: | ---: | ---: |
| bas risque | 127 | 0.058987 | 0.047244 | 0.011742 |
| milieu | 127 | 0.493844 | 0.433071 | 0.060774 |
| haut risque | 127 | 0.976512 | 1.000000 | 0.023488 |

Lecture:

- la calibration est globalement cohérente;
- le modèle est un peu trop haut dans certaines zones intermédiaires;
- les bins très hauts correspondent bien à une forte fréquence positive.

## Pourquoi ne pas utiliser class_weight agressif

La cible est presque équilibrée après convention officielle:

```text
616 positifs / 654 négatifs
```

Des poids de classe agressifs ne sont donc pas nécessaires et peuvent casser la calibration. Le notebook privilégie les probabilités brutes calibrées au Brier.

## Défense orale

Phrase simple à utiliser:

> Nous avons validé par avion et non par ligne, puis calibré les probabilités sur des prédictions out-of-fold. C'est cohérent avec le Brier score: le but n'est pas seulement de reconnaître les cas à risque, mais de fournir une probabilité fiable.
