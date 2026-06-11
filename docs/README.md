# Documentation Hackathon Airbus x IBM x AWS

Cette documentation consolide les slides, les notes métier, les CSV locaux et les informations lues sur Kaggle pour cadrer rapidement le use case de corrosion des ailes Airbus.

## Lecture rapide

1. [problem-framing.md](problem-framing.md) - comprendre le problème Airbus, l'impact MRO/airlines, et l'angle pitch.
2. [data-guide.md](data-guide.md) - comprendre les fichiers CSV, les clés, les volumes, les valeurs manquantes et la cible officielle.
3. [modeling-and-action-plan.md](modeling-and-action-plan.md) - exécuter un plan ML priorisé pour sortir une soumission et un pitch solide.
4. [explications/README.md](explications/README.md) - défendre en détail la démarche du notebook, choix techniques, modèles et résultats.
5. [pitch-synthetique.md](pitch-synthetique.md) - version courte orientée présentation jury.

Source brute locale:

- [Airbus Corrosion Use Case.pptx.pdf](Airbus%20Corrosion%20Use%20Case.pptx.pdf)

Source officielle Kaggle:

- [HAKS - Airbus x IBM x AWS (2026)](https://www.kaggle.com/competitions/haks-airbus-x-ibm-x-aws-2026/overview)

## Résumé du challenge

Le but est de prédire un `corrosion_risk` entre 0 et 1 pour chaque ligne mensuelle du fichier test, au format `aircraft_id_YYYY-MM`. Kaggle score les soumissions avec le Brier score: plus le score est bas, mieux les probabilités sont calibrées.

Le point le plus important du règlement Kaggle: la cible d'entraînement officielle ne consiste pas à labelliser tous les mois avant/après corrosion. Pour chaque avion de train, Airbus définit deux points de référence:

- mois de première observation de corrosion: `corrosion_risk = 1`
- mois exactement 24 mois avant cette observation: `corrosion_risk = 0`

Le fichier de soumission doit contenir toutes les lignes de `environment_test.csv`, mais Kaggle calcule le score seulement sur les points de référence cachés du test.

## Ce qu'il faut optimiser

- Score Kaggle: Brier score sur les probabilités, avec baseline constante `0.5 -> 0.25`.
- Pitch jury: les 8 meilleures équipes au classement sont invitées à pitcher.
- Critères jury vus sur Kaggle: business impact `/20`, data processing & tool proficiency `/15`, presentation quality `/15`.
- Contrainte outil: Kaggle indique que la solution doit utiliser IBM Bob.

## Sources et limites

Les CSV locaux sont la source de vérité opérationnelle pour le code. La page Kaggle a été consultée dans le Browser connecté le 2026-06-11 pour préciser la cible, le scoring, les règles et les critères jury.

Les slides mentionnent les C-checks et la maintenance lourde, mais les CSV locaux visibles ne fournissent pas de table de dates C-check. Le modèle doit donc s'appuyer sur les observations de corrosion et l'historique environnemental mensuel disponibles.
