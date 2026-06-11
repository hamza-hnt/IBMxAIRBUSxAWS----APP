# 03 - Feature engineering

## Principe général

Le modèle ne reçoit pas seulement les variables brutes du mois. Il reçoit aussi des indicateurs construits pour représenter l'exposition corrosive accumulée avant la date considérée.

La logique métier:

```text
corrosion = fonction non linéaire du temps au sol + humidité + sels + pollution + température + exposition cumulée
```

Le notebook construit les features sur le concaténat train/test:

```python
full_env = concat(environment_training, environment_test)
```

Ce choix garantit les mêmes colonnes et transformations des deux côtés. Aucune cible n'est utilisée pendant cette étape.

## Features temporelles

Features créées:

```text
date
year
month
month_idx_global
month_sin
month_cos
months_since_first_env
months_since_first_env_log
```

Pourquoi:

- `year` et `month_idx_global` capturent le vieillissement et les tendances temporelles;
- `month_sin/month_cos` capturent la saisonnalité sans rupture entre décembre et janvier;
- `months_since_first_env` est un proxy d'âge opérationnel, disponible pour train et test;
- `months_since_first_env_log` réduit l'effet des grandes valeurs.

Limite:

- ce proxy n'est pas l'âge réel de livraison. Il est choisi car les colonnes de livraison ne sont pas disponibles côté test.

## Features parking / ground-to-flight

Features créées:

```text
month_minutes
parking_ratio
flight_ratio
ground_to_flight_ratio
log_ground_to_flight_ratio
```

Formules:

```text
month_minutes = days_in_month * 1440
parking_ratio = total_parking_minutes / month_minutes
flight_ratio = 1 - parking_ratio
ground_to_flight_ratio = total_parking_minutes / (flight_minutes + 1)
```

Pourquoi:

- la corrosion se développe surtout au sol;
- un même niveau d'humidité n'a pas la même signification si l'avion est garé presque tout le mois ou seulement quelques jours;
- `log_ground_to_flight_ratio` stabilise les valeurs extrêmes.

## Agrégats aérosols et polluants

Les fichiers contiennent plusieurs granulométries ou familles chimiques. Le notebook crée des sommes interprétables:

```text
sea_salt_total
dust_total
organic_total
black_carbon_total
nox_total
acid_pollution
oxidants
```

Exemples:

```text
sea_salt_total =
    sea_salt_aerosol_003_05_mixing_ratio
  + sea_salt_aerosol_05_5_mixing_ratio
  + sea_salt_aerosol_5_20_mixing_ratio

acid_pollution =
    sulphur_dioxide_mass_mixing_ratio
  + sulphate_aerosol_mixing_ratio
  + nitrogen_dioxide_mass_mixing_ratio
  + hno3
```

Pourquoi:

- les arbres peuvent utiliser les colonnes fines;
- les agrégats donnent au modèle des signaux plus stables;
- les agrégats sont plus faciles à expliquer au jury.

## Humidité, condensation et wetness

Features créées:

```text
rh_frac
dewpoint_spread
temp_positive
wetness
tow_60
tow_70
tow_80
tow_90
```

Formules:

```text
rh_frac = metar_relative_humidity / 100
dewpoint_spread = metar_temperature_c - metar_dew_point_c
wetness = parking_ratio * rh_frac * (metar_temperature_c > 0)
tow_80 = parking_ratio * (RH >= 80) * (temperature > 0)
```

Pourquoi:

- une humidité forte est plus corrosive si l'avion est au sol;
- un petit écart température - point de rosée indique un air proche de la condensation;
- les seuils `tow_*` approximent un "time of wetness", concept classique en corrosion atmosphérique;
- `temperature > 0` évite de traiter des conditions gelées comme une humidité liquide équivalente.

## Interactions physiques

Features créées:

```text
salt_wet
salt_parking
acid_wet
pollution_wet
dust_wet
warm_wet
precip_parking
humidity_dewpoint_interaction
```

Exemples:

```text
salt_wet = sea_salt_total * wetness
acid_wet = acid_pollution * wetness
pollution_wet = (acid_pollution + organic_total + black_carbon_total) * wetness
```

Pourquoi:

- le sel seul ne suffit pas: il devient plus agressif en présence d'humidité;
- la pollution acide est plus pertinente lorsque l'avion est exposé à des conditions humides;
- les interactions aident les modèles simples à capter une non-linéarité physique.

## Transformations logarithmiques

Les colonnes pollution/aérosols sont très asymétriques, souvent en valeurs très petites.

Le notebook ajoute:

```text
log1p_scaled_col = log1p(col / median_positive_col_train)
```

Le scale est calculé sur les lignes train seulement.

Pourquoi:

- garder les valeurs brutes aide les arbres;
- les versions log aident la régression logistique;
- l'échelle devient plus lisible et moins dominée par quelques extrêmes.

## Features cumulées et rolling

Le notebook trie par:

```text
aircraft_id, date
```

Puis il décale chaque série d'un mois avec `shift(1)` avant les cumuls:

```python
prev_wetness = groupby(aircraft_id).wetness.shift(1)
cum_wetness = cumsum(prev_wetness)
roll12_mean_wetness = rolling(12).mean(prev_wetness)
```

Pourquoi `shift(1)`:

- Kaggle parle d'exposition avant la date;
- cela évite d'utiliser l'information du mois à prédire comme si elle était déjà entièrement connue avant inspection;
- cela rend les features plus cohérentes avec une décision opérationnelle.

Fenêtres utilisées:

```text
3, 6, 12, 24 mois
```

Interprétation:

- 3 mois: exposition récente;
- 6 mois: saison récente;
- 12 mois: cycle annuel;
- 24 mois: période explicitement liée à la convention Kaggle `T-24`.

## Nombre de features

Le notebook génère plus de 300 features numériques. Ce volume est acceptable car:

- le dataset labellisé final a 1 270 lignes, donc les modèles sont régularisés ou robustes;
- la validation OOF détecte l'overfit;
- les modèles finaux ne sont pas des réseaux profonds ou des systèmes opaques très lourds.

## Top features observées

Diagnostic `ExtraTrees` top 15:

| Feature | Importance |
| --- | ---: |
| `month_idx_global` | 0.051840 |
| `year` | 0.050400 |
| `cum_parking_ratio` | 0.038678 |
| `months_since_first_env_log` | 0.036501 |
| `months_since_first_env` | 0.034485 |
| `cum_parking_minutes` | 0.031320 |
| `flight_ratio` | 0.031018 |
| `parking_ratio` | 0.029727 |
| `total_parking_minutes` | 0.029676 |
| `cum_metar_relative_humidity` | 0.027370 |
| `cum_wetness` | 0.023286 |
| `wetness` | 0.020531 |
| `tow_70` | 0.018908 |
| `tow_60` | 0.018628 |
| `cum_tow_70` | 0.018101 |

Lecture métier:

- le temps et le vieillissement sont très forts;
- le parking est central;
- l'humidité cumulée et le wetness ressortent bien;
- les signaux sont cohérents avec l'hypothèse "corrosion surtout au sol".

## Défense orale

Phrase simple à utiliser:

> Nous n'avons pas donné au modèle seulement des colonnes météo brutes. Nous avons construit des indicateurs d'exposition corrosive: parking, humidité, condensation, sels, pollution, puis leurs cumuls et fenêtres glissantes. Cela rend le modèle plus proche de la physique du problème et plus facile à défendre.
