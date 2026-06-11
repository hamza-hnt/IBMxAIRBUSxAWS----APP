# Resultats et soumission finale

## Fichier final

Le fichier defendu est:

```text
outputs/submission_v7_suggestion_pseudoneg_blend_shrink_070.csv
```

Il est genere par [src.ipynb](../../src.ipynb).

## Controle de format

Checks passes:

```text
14 303 lignes
14 303 IDs uniques
ordre identique a data/sample_submission-3.csv
aucun NaN
probabilites dans [0, 1]
```

Profil de distribution apres regeneration:

```text
mean ~= 0.43137
std  ~= 0.22176
min  ~= 0.16264
q05  ~= 0.18334
q50  ~= 0.35968
q95  ~= 0.82528
max  ~= 0.83747
```

## Pourquoi cette version

Les essais precedents ont montre deux choses:

- les modeles mensuels classiques contenaient du signal, mais etaient trop confiants ou mal calibres;
- les hypotheses evenementielles trop agressives etaient fragiles.

La version finale garde une approche ML tabulaire robuste, mais enrichit le signal avec des pseudo-negatifs ponderes. Elle apprend mieux ce qu'est un mois sain tout en restant calibree sur la cible officielle `T/T-24`.

## Message de defense

La solution ne pretend pas observer directement la corrosion. Elle estime une probabilite actionnable a partir de l'exposition environnementale mensuelle et cumulative:

- temps de parking;
- humidite et point de rosee;
- sels marins;
- pollution acide;
- acceleration recente des conditions corrosives;
- dose cumulee de corrosion.

Ce score permet de prioriser les inspections et de preparer la maintenance avant la decouverte tardive.
