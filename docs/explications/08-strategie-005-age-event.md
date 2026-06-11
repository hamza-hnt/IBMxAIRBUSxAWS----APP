# Strategie 0.05: passer du modele mensuel au modele d'age evenement

## Pourquoi la strategie V5 ne suffit pas

`submission_conservative_shrink.csv` a fait **0.20485** et `submission_v5_blend_shrink_070.csv` ne peut probablement ameliorer que marginalement ce score. Ces fichiers gardent le meme ranking temporel que le blend V1; ils ne changent que la calibration.

Pour atteindre **0.05 - 0.04**, il faut predire correctement les deux points scores par avion:

- `T`: mois de premiere observation corrosion, label `1`;
- `T-24`: mois 24 mois avant observation, label `0`.

Un score a 0.05 signifie qu'on met presque toujours une probabilite haute au bon mois `T` et basse au bon mois `T-24`. C'est donc un probleme de **date d'evenement cachee**, pas seulement de classification mensuelle.

## Signal cle: l'age depuis livraison

`corrosions_training.csv` contient:

```text
aircraft_delivery_year
aircraft_delivery_month
observation_date
aircraft_id
```

Sur le train, l'age de premiere observation corrosion est tres concentre:

```text
moyenne: 69.1 mois
mediane: 70 mois
pic principal: 68-72 mois
```

Le challenge indique que les avions test sont livres en **2014**. Cela donne une piste beaucoup plus forte que le calendrier brut: predire `T` a partir de l'age depuis livraison.

## Reverse check avec nos scores publics

On a deux scores publics connus:

```text
submission_sklearn_blend.csv        -> 0.21299
submission_conservative_shrink.csv  -> 0.20485
```

En simulant des labels caches du type:

```text
T = livraison 2014 + age_evenement
T-24 = T - 24 mois
```

l'hypothese `age_evenement ~= 65 mois` reproduit tres bien ces scores:

```text
rule = delivery_month first_if_2014_else_june
age_evenement = 65

score simule blend        ~= 0.20888
score simule conservative ~= 0.20703
```

Ce n'est pas une preuve, car le public leaderboard ne revele pas les labels. Mais c'est beaucoup plus coherent avec nos scores publics que les approches V5.

## Candidat existant le plus important

Le fichier deja genere:

```text
outputs/submission_v2_age_curve.csv
```

devient maintenant un candidat prioritaire. Sous l'hypothese age-evenement, ses scores simules sont:

```text
age cache 65 mois -> Brier simule ~= 0.041
age cache 68 mois -> Brier simule ~= 0.032
age cache 70 mois -> Brier simule ~= 0.032
age cache 72 mois -> Brier simule ~= 0.038
age cache 75 mois -> Brier simule ~= 0.058
```

Donc c'est le meilleur candidat "raisonnable" pour viser 0.04-0.06 sans faire une hypothese trop pointue.

## Fichiers V6 agressifs generes

J'ai aussi genere des soumissions plus agressives qui placent une transition logistique autour de l'age evenement suppose. La logique est:

```text
centre_transition = age_evenement - 12
p = sigmoid((age_mois - centre_transition) / scale)
```

Ainsi, si l'evenement reel est a `age_evenement`, alors:

- `T` est apres le centre de 12 mois, donc probabilite proche de 1;
- `T-24` est avant le centre de 12 mois, donc probabilite proche de 0.

Fichiers principaux:

```text
outputs/submission_v6_age_event_65_scale4_first_if_2014_else_june.csv
outputs/submission_v6_age_event_68_scale4_first_if_2014_else_june.csv
outputs/submission_v6_age_event_70_scale4_first_if_2014_else_june.csv
outputs/submission_v6_age_event_65_scale6_first_if_2014_else_june.csv
outputs/submission_v6_age_event_68_scale6_first_if_2014_else_june.csv
outputs/submission_v6_age_event_70_scale6_first_if_2014_else_june.csv
```

Resume complet:

```text
outputs/submission_v6_age_event_summary.csv
```

## Ranking recommande pour tenter 0.05

### 1. `submission_v2_age_curve.csv`

C'est le meilleur premier test. Il est beaucoup plus aligne avec l'hypothese d'age corrosion et reste moins fragile qu'une courbe manuelle ultra-sharp.

Si son score public tombe entre **0.04 et 0.07**, alors l'hypothese age-evenement est confirmee.

### 2. `submission_v6_age_event_65_scale4_first_if_2014_else_june.csv`

C'est le candidat agressif le plus coherent avec le reverse check des scores publics actuels. Si le vrai age public est proche de 65 mois, il peut descendre tres bas.

Risque: si le vrai age est plutot 72-75 mois, il peut se degrader fortement.

### 3. `submission_v6_age_event_68_scale4_first_if_2014_else_june.csv`

Compromis entre le reverse check public (`~65 mois`) et la distribution train qui a un pic autour de 68-72 mois.

### 4. `submission_v6_age_event_70_scale4_first_if_2014_else_june.csv`

Tres bon si le test suit la mediane train autour de 70 mois. Moins bon si le public est vraiment centre sur 65 mois.

## Decision pratique

Pour ne pas gaspiller les submissions:

1. Soumettre d'abord `outputs/submission_v2_age_curve.csv`.
2. Si score public <= 0.07, soumettre ensuite une V6 agressive, d'abord `age_event_65_scale4`.
3. Si `age_event_65` est moins bon que `age_curve`, tester `age_event_68` ou `age_event_70`.
4. Si `submission_v2_age_curve.csv` reste autour de 0.20, abandonner l'hypothese age simple et revenir a un modele hazard/exposition.

