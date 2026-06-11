# Pitch synthetique - Airbus Corrosion

## Probleme

Airbus veut anticiper la corrosion des ailes avant qu'elle ne soit decouverte trop tard en maintenance. L'enjeu est concret: reduire le temps MRO, preparer les pieces, prioriser les inspections et ameliorer la satisfaction airlines.

La corrosion depend surtout de l'exposition au sol: humidite, sels marins, polluants, temperature et temps de parking.

## Cible Kaggle

Airbus definit deux points de reference par avion:

```text
T-24 mois avant observation -> corrosion_risk = 0
mois d'observation T        -> corrosion_risk = 1
```

Le fichier soumis contient tous les mois du test, mais le score Brier est calcule sur les points de reference caches.

## Notre approche finale

Nous avons enrichi la cible officielle avec des pseudo-negatifs ponderes:

```text
T-48 a T-30 mois -> label 0, poids 0.30
```

Raison metier: si l'avion est suppose sain a `T-24`, les mois encore plus anciens sont tres probablement sains. Le poids faible garde cette hypothese prudente.

## Features

Le modele transforme les donnees brutes en indicateurs de corrosion:

- temps de parking et `parking_ratio`;
- humidite, temperature, point de rosee;
- `wetness`;
- sels marins et pollution acide;
- interactions `salt_wet`, `acid_wet`, `pollution_wet`;
- expositions cumulees et fenetres glissantes;
- signaux d'acceleration recente;
- dose compacte `corrosion_dose`.

## Modele

La solution utilise un blend de modeles tabulaires:

- LightGBM;
- HistGradientBoosting;
- ExtraTrees;
- LogisticRegression.

Les probabilites sont calibrees puis shrinkees:

```text
p_final = 0.70 * p_blend + 0.30 * prior_train
```

## Soumission defendue

```text
outputs/submission_v7_suggestion_pseudoneg_blend_shrink_070.csv
```

Checks:

```text
14 303 lignes
0 NaN
probabilites dans [0, 1]
ordre identique au sample submission
```

## Message jury

Notre solution transforme l'historique meteo, pollution et parking en probabilite mensuelle actionnable. Elle aide Airbus a prioriser les inspections, anticiper les pieces et reduire les couts lies aux decouvertes tardives de corrosion.
