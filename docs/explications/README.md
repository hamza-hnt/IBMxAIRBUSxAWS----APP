# Explications du notebook ML

Ce dossier documente précisément la démarche suivie dans [src.ipynb](../../src.ipynb): objectif, construction de la cible, feature engineering, validation, modèles, calibration, résultats et génération de soumission.

## Ordre de lecture

1. [01-cadrage-et-cible.md](01-cadrage-et-cible.md) - pourquoi le problème est une prédiction de probabilité calibrée, et comment la cible officielle Kaggle est reconstruite.
2. [02-audit-donnees.md](02-audit-donnees.md) - ce que les CSV contiennent, ce qu'ils ne contiennent pas, et les pièges de données.
3. [03-feature-engineering.md](03-feature-engineering.md) - toutes les familles de features construites et la logique physique derrière chacune.
4. [04-validation-modeles-calibration.md](04-validation-modeles-calibration.md) - protocole de validation, modèles scikit-learn, calibration et blend.
5. [05-resultats-et-soumission.md](05-resultats-et-soumission.md) - résultats OOF, fichiers générés, checks de soumission et limites.
6. [06-analyse-score-public.md](06-analyse-score-public.md) - lecture des premiers scores publics et hypothèses d'amélioration.
7. [07-audit-score-public-v5.md](07-audit-score-public-v5.md) - audit du meilleur score public, bug d'alignement HistGB, fichiers V5 et ordre de soumission.
8. [08-strategie-005-age-event.md](08-strategie-005-age-event.md) - nouvelle stratégie pour viser 0.05: prédire l'âge d'événement corrosion.

Version courte pour présentation:

- [../pitch-synthetique.md](../pitch-synthetique.md)

## Fichiers produits par le notebook

Le notebook génère les artefacts suivants dans `outputs/`:

- `submission_sklearn_blend.csv`: soumission principale.
- `submission_hist_gradient_boosting.csv`: meilleure soumission modèle seul.
- `submission_conservative_shrink.csv`: variante plus conservatrice.
- `model_report_with_blend.csv`: métriques OOF modèles + blend.
- `blend_weights.csv`: poids du blend optimisé.
- `feature_importance_extra_trees.csv`: diagnostic d'importance de variables.
- `reliability_blend.csv`: table de calibration du blend.

## Message clé

La décision la plus importante a été de respecter la cible officielle Kaggle: deux points de référence par avion, `T-24 = 0` et `T = 1`. Tout le notebook est construit autour de cette convention pour éviter de résoudre un problème différent de celui qui est scoré.
