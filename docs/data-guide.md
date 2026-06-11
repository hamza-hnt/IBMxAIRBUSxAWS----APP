# Guide des données

## Fichiers locaux

| Fichier | Lignes de données | Rôle |
| --- | ---: | --- |
| `data/environment_training.csv` | 63 524 | Historique environnemental mensuel des avions de train |
| `data/corrosions_training.csv` | 790 | Première date d'observation de corrosion et livraison avion |
| `data/environment_test.csv` | 14 303 | Historique environnemental mensuel des avions à prédire |
| `data/sample_submission-3.csv` | 14 303 | Exemple de soumission locale |

Kaggle nomme l'exemple `sample_submission.csv`; dans le repo local, le fichier équivalent est `sample_submission-3.csv`.

## Granularité et clés

`environment_training.csv` et `environment_test.csv` ont une ligne par couple:

- `aircraft_id`
- `year_month`

La clé `(aircraft_id, year_month)` est unique dans les deux fichiers environnementaux locaux. Le format de soumission concatène ces deux champs:

```text
id = aircraft_id + "_" + year_month
```

Exemple:

```text
74b7d1_2020-01
```

## Volumes et périodes

En local:

- train environnement: 758 avions, mois de `2014-04` à `2026-05`;
- test environnement: 142 avions, mois de `2014-03` à `2026-05`;
- corrosion train: 790 avions, une observation par avion, dates de `2016-10-19` à `2026-05-22`;
- chevauchement `corrosions_training` / `environment_training`: 758 avions.

Kaggle précise que les 142 avions test sont des avions livrés en 2014. Le fichier test local ne contient pas de colonnes de livraison avion.

## Colonnes environnementales

Colonnes de structure:

- `aircraft_id`
- `year_month`
- `month_start_date`
- `total_parking_minutes`

Météo METAR:

- `metar_temperature_c`
- `metar_relative_humidity`
- `metar_dew_point_c`
- `metar_wind_speed_kn`
- `metar_visibility_mi`
- `metar_hour_precipitation`

Aérosols:

- sels marins: `sea_salt_aerosol_003_05_mixing_ratio`, `sea_salt_aerosol_05_5_mixing_ratio`, `sea_salt_aerosol_5_20_mixing_ratio`
- poussières: `dust_aerosol_003_055_mixing_ratio`, `dust_aerosol_055_09_mixing_ratio`, `dust_aerosol_09_20_mixing_ratio`
- matière organique, carbone noir et sulfates: `hydrophilic_organic_matter_aerosol_mixing_ratio`, `hydrophobic_organic_matter_aerosol_mixing_ratio`, `hydrophilic_black_carbon_aerosol_mixing_ratio`, `hydrophobic_black_carbon_aerosol_mixing_ratio`, `sulphate_aerosol_mixing_ratio`

Gaz et chimie atmosphérique:

- hydrocarbures et composés organiques: `ethane`, `c3h8`, `isoprene`, `formaldehyde`, `organic_nitrates`
- oxydants et polluants: `carbon_monoxide_mass_mixing_ratio`, `ozone_mass_mixing_ratio`, `h2o2`, `hno3`, `nitrogen_monoxide_mass_mixing_ratio`, `nitrogen_dioxide_mass_mixing_ratio`, `oh`, `sulphur_dioxide_mass_mixing_ratio`
- humidité/température Copernicus: `specific_humidity`, `temperature`

## Valeurs manquantes

`environment_training.csv`:

- `metar_relative_humidity`: 37 valeurs manquantes
- `metar_dew_point_c`: 37
- `metar_temperature_c`: 36
- `metar_hour_precipitation`: 8

`environment_test.csv`:

- `metar_temperature_c`: 7 valeurs manquantes
- `metar_relative_humidity`: 7
- `metar_dew_point_c`: 7
- `metar_wind_speed_kn`: 7
- `metar_visibility_mi`: 1
- `metar_hour_precipitation`: 1

Recommandation: imputer par médiane train, idéalement par mois/calendrier ou fallback global, et ajouter des indicateurs `is_missing` pour les variables METAR manquantes.

## Cible officielle Kaggle

La cible d'entraînement doit être reconstruite depuis `corrosions_training.csv`.

Pour chaque avion:

- mois de `observation_date`: label `1`;
- mois exactement 24 mois avant `observation_date`: label `0`.

Cette convention reflète l'hypothèse Airbus: deux ans avant la première observation, l'avion est considéré non corrodé, et le phénomène peut ensuite accélérer de manière non linéaire.

Attention: tous les points théoriques ne sont pas présents dans `environment_training.csv` localement.

En local:

- points théoriques: `790 * 2 = 1 580`;
- points présents dans `environment_training.csv`: 1 270;
- labels présents: 616 positifs et 654 négatifs;
- avions avec deux points présents: 571;
- avions avec un seul point présent: 128;
- avions avec aucun point présent: 91.

Un premier dataset d'entraînement doit donc faire un inner join entre ces points de référence et l'environnement disponible.

## Soumission

Le fichier de soumission doit contenir une prédiction pour chaque ligne de `environment_test.csv`:

```csv
id,corrosion_risk
74b7d1_2020-01,0.5
```

`corrosion_risk` est une probabilité entre 0 et 1.

Kaggle précise que toutes les lignes sont requises pour le format, mais que le score est calculé seulement sur les points de référence cachés: le mois réel de corrosion du test et le mois 24 mois avant.

## Limites à ne pas oublier

- Les slides mentionnent des dates de C-check, mais aucun fichier C-check n'est visible dans les CSV locaux.
- Le fichier test ne contient pas `aircraft_delivery_year` ni `aircraft_delivery_month`; l'âge test doit donc utiliser l'information Kaggle "livré en 2014" ou un proxy d'âge depuis l'historique disponible.
- Les mois non scorés du test doivent tout de même recevoir une probabilité. Ils peuvent être utilisés pour produire une trajectoire de risque lisible dans le pitch.
