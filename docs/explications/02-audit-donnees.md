# 02 - Audit des données

## Fichiers disponibles

Le notebook lit quatre fichiers locaux:

| Fichier | Rôle | Lignes |
| --- | --- | ---: |
| `data/environment_training.csv` | historique environnemental mensuel train | 63 524 |
| `data/corrosions_training.csv` | date de première observation corrosion | 790 |
| `data/environment_test.csv` | historique environnemental mensuel test | 14 303 |
| `data/sample_submission-3.csv` | format attendu de soumission | 14 303 |

## Granularité

Les fichiers environnementaux sont à la granularité:

```text
1 ligne = 1 aircraft_id x 1 year_month
```

La clé utilisée est:

```text
(aircraft_id, year_month)
```

Le notebook vérifie que cette clé est unique dans `environment_training.csv` et `environment_test.csv`.

## Périodes couvertes

En local:

```text
environment_training : 758 avions, de 2014-04 à 2026-05
environment_test     : 142 avions, de 2014-03 à 2026-05
corrosions_training  : 790 observations, de 2016-10-19 à 2026-05-22
```

Kaggle indique que les avions test sont livrés en 2014. Cette information n'est pas une colonne du fichier test; elle doit donc être traitée comme contexte et non comme une feature brute directement disponible.

## Absence d'overlap train/test

Il n'y a pas de recouvrement entre les `aircraft_id` train et test.

Conséquence:

- `aircraft_id` ne doit pas être utilisé comme feature;
- il sert seulement à trier l'historique, calculer les cumul/rolling et créer les groupes de validation;
- un modèle qui mémoriserait un avion de train ne pourrait pas généraliser au test.

## Valeurs manquantes

Valeurs manquantes train:

```text
metar_relative_humidity      37
metar_dew_point_c            37
metar_temperature_c          36
metar_hour_precipitation      8
```

Valeurs manquantes test:

```text
metar_temperature_c           7
metar_relative_humidity       7
metar_dew_point_c             7
metar_wind_speed_kn           7
metar_visibility_mi           1
metar_hour_precipitation      1
```

Le notebook crée des indicateurs `*_is_missing` avant imputation pour les colonnes METAR sensibles, puis les pipelines scikit-learn imputent les valeurs numériques par médiane.

Pourquoi:

- les valeurs manquantes peuvent porter un signal de qualité de donnée ou de station météo;
- l'imputation médiane est robuste et simple;
- les modèles scikit-learn reçoivent une matrice sans NaN.

## Colonnes environnementales

Les colonnes sont regroupées en familles métier:

1. Structure et parking:
   - `aircraft_id`
   - `year_month`
   - `month_start_date`
   - `total_parking_minutes`

2. Météo METAR:
   - température;
   - humidité relative;
   - point de rosée;
   - vent;
   - visibilité;
   - précipitations.

3. Aérosols:
   - sels marins;
   - poussières;
   - matière organique;
   - carbone noir;
   - sulfates.

4. Gaz et chimie:
   - ozone;
   - NO / NO2;
   - SO2;
   - HNO3;
   - CO;
   - H2O2;
   - formaldéhyde;
   - humidité spécifique;
   - température Copernicus.

## Pourquoi l'audit est nécessaire

L'audit évite trois erreurs fréquentes:

1. Entraîner sur toutes les lignes environnementales avec une mauvaise cible.
2. Utiliser des colonnes disponibles seulement côté train, comme `aircraft_delivery_year/month`.
3. Valider par lignes aléatoires alors que les lignes d'un même avion sont dépendantes.

## Graphiques créés dans le notebook

Le notebook affiche:

- distribution de `total_parking_minutes`;
- distribution de `metar_relative_humidity`;
- comparaison `cum_wetness` par label;
- comparaison `months_since_first_env` par label.

Ces graphiques servent deux objectifs:

- vérifier que les données ont du sens;
- préparer des visuels simples pour le pitch business.

## Défense orale

Phrase simple à utiliser:

> Avant de modéliser, nous avons vérifié la granularité, les clés, les valeurs manquantes et la disponibilité des colonnes côté test. Cela nous a évité deux fuites classiques: utiliser l'identifiant avion comme feature et utiliser des informations de livraison qui ne sont pas disponibles dans `environment_test.csv`.
