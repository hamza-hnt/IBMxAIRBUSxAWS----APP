# Plan d'action ML et pitch

## Objectif immédiat

Produire vite une soumission valide et défendable:

- prédire `corrosion_risk` pour chaque ligne de `environment_test.csv`;
- battre la baseline constante `0.5`, qui donne un Brier score de 0.25;
- préparer une histoire claire pour le jury: maintenance prédictive, priorisation MRO, réduction de coûts et usage d'IBM Bob.

## Plan en 90 minutes

1. Construire le dataset cible officiel.
   - Lire `corrosions_training.csv`.
   - Créer deux lignes par avion: `observation_month -> 1`, `observation_month - 24 months -> 0`.
   - Faire un inner join sur `(aircraft_id, year_month)` avec `environment_training.csv`.
   - Garder en log le nombre de paires présentes: 1 270 lignes attendues avec les CSV locaux.

2. Construire une baseline robuste.
   - Features minimales: variables environnementales du mois, `total_parking_minutes`, mois calendrier, âge/proxy d'âge.
   - Imputation simple des METAR manquants par médiane train.
   - Modèle probabiliste simple: logistic regression, random forest calibrée, gradient boosting, ou modèle proposé par IBM Bob si disponible.
   - Split de validation par `aircraft_id`, jamais par ligne, pour ne pas mettre les deux points d'un même avion dans train et validation.

3. Générer la première soumission.
   - Appliquer exactement les mêmes transformations à `environment_test.csv`.
   - Sortir toutes les lignes au format `id,corrosion_risk`.
   - Clipper les probabilités dans `[0, 1]`.
   - Vérifier que le nombre de lignes et les IDs correspondent à `sample_submission-3.csv`.

4. Améliorer le score.
   - Ajouter des expositions cumulées jusqu'au mois courant.
   - Ajouter des fenêtres glissantes 3, 6, 12 et 24 mois.
   - Donner plus de poids aux familles de variables physiquement plausibles: humidité, point de rosée, sels marins, SO2, NOx, ozone, précipitations, durée de parking.
   - Calibrer les probabilités avec validation, car le Brier score pénalise les probabilités trop confiantes.

5. Préparer le pitch en parallèle.
   - Montrer une trajectoire de risque mensuelle pour quelques avions test.
   - Montrer les drivers environnementaux agrégés: humidité, sel marin, pollution, temps au sol.
   - Relier les sorties modèle aux décisions MRO: inspecter plus tôt, grouper les activités, préparer les pièces.

## Features recommandées

Features de base:

- variables brutes du mois;
- `total_parking_minutes`;
- mois de l'année en encodage cyclique;
- index temporel depuis le premier mois observé;
- âge avion: `aircraft_delivery_year/month` côté train, proxy depuis 2014 ou depuis premier mois disponible côté test.

Features cumulées:

- somme cumulée de `total_parking_minutes`;
- moyennes et sommes glissantes de 3, 6, 12 et 24 mois;
- expositions pondérées par parking: par exemple `humidity * parking_minutes`, `sea_salt * parking_minutes`, `SO2 * parking_minutes`;
- indicateurs de conditions agressives: humidité élevée, point de rosée proche de la température, précipitations positives, fortes concentrations de sels/polluants.

Features de robustesse:

- indicateurs de valeurs manquantes METAR;
- rang percentile par mois pour réduire les différences d'échelle entre polluants;
- transformations `log1p` sur les concentrations très petites et asymétriques.

## Validation

La validation doit imiter le test Kaggle:

- split par avion;
- les points `T-24` et `T` d'un même avion restent dans le même fold;
- métrique principale: Brier score;
- suivre aussi le Brier par label pour détecter un modèle qui prédit toujours proche de 0.5.

Ne pas optimiser uniquement le public leaderboard. Kaggle indique que le public score est calculé sur une moitié des points de référence, puis le private leaderboard sur l'autre moitié.

## Modèles à tester

Ordre recommandé:

1. Baseline constante ou fréquence train, pour vérifier le pipeline.
2. Logistic regression calibrée, utile comme modèle explicable.
3. Gradient boosting tabulaire, souvent meilleur sur variables non linéaires.
4. Ensemble simple de 2 ou 3 modèles, moyenné puis recalibré.

Le risque est probablement non linéaire. Les modèles doivent pouvoir apprendre des seuils et interactions: humidité + sel + parking long, pollution + température, exposition cumulée.

## Règles et contraintes pratiques

Points Kaggle lus sur la page officielle:

- maximum 5 soumissions par jour;
- jusqu'à 2 soumissions finales sélectionnables;
- taille d'équipe maximum: 5;
- données et solution gagnante sous logique Apache 2.0;
- external data et outils externes possibles si raisonnablement accessibles, mais garder le pipeline reproductible;
- la solution doit utiliser IBM Bob selon l'overview Kaggle.

Pour le hackathon, garder une trace des prompts IBM Bob, notebooks générés, choix de features et résultats de validation. Cela servira au critère jury "tool proficiency".

## Checklist soumission

Avant upload:

- le CSV a exactement deux colonnes: `id`, `corrosion_risk`;
- le nombre de lignes est 14 303 avec les CSV locaux;
- les IDs correspondent à `sample_submission-3.csv`;
- aucune valeur manquante dans `corrosion_risk`;
- toutes les probabilités sont dans `[0, 1]`;
- le notebook peut régénérer le fichier sans manipulation manuelle.

## Checklist pitch

Slides minimum:

- problème Airbus et coût MRO;
- pourquoi l'environnement au sol explique la corrosion;
- convention cible Kaggle `T-24 = 0`, `T = 1`;
- features clés et pipeline;
- score Brier local/public;
- courbes de risque pour avions test;
- décisions actionnables pour Airbus: priorisation inspection, pièces, regroupement maintenance;
- rôle d'IBM Bob dans le développement.
