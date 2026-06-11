# Documentation Hackathon Airbus x IBM x AWS

Cette documentation presente la version finale defendue pour le use case Airbus Wing Corrosion.

## Lecture rapide

1. [problem-framing.md](problem-framing.md) - probleme Airbus, impact MRO/airlines et angle pitch.
2. [data-guide.md](data-guide.md) - fichiers CSV, granularite, cles et limites.
3. [modeling-and-action-plan.md](modeling-and-action-plan.md) - plan final de reproduction et defense.
4. [explications/README.md](explications/README.md) - details techniques du notebook final.
5. [pitch-synthetique.md](pitch-synthetique.md) - version courte pour presentation jury.

Source brute locale:

- [Airbus Corrosion Use Case.pptx.pdf](<Airbus Corrosion Use Case.pptx.pdf>)

Source officielle Kaggle:

- [HAKS - Airbus x IBM x AWS (2026)](https://www.kaggle.com/competitions/haks-airbus-x-ibm-x-aws-2026/overview)

## Version finale

Notebook canonique:

```text
src.ipynb
```

Soumission conservee:

```text
outputs/submission_v7_suggestion_pseudoneg_blend_shrink_070.csv
```

Le repo a ete nettoye pour ne garder qu'un seul CSV de soumission dans `outputs/`.

## Resume du challenge

Pour chaque ligne mensuelle du test, il faut predire une probabilite `corrosion_risk` entre 0 et 1.

La cible officielle Kaggle/Airbus est definie par deux points:

- mois de premiere observation de corrosion: `1`;
- mois exactement 24 mois avant observation: `0`.

Le score est un Brier score: plus il est bas, plus les probabilites sont justes.

## Notre choix final

La version finale ajoute des pseudo-negatifs ponderes:

```text
T-48 a T-30 mois avant observation -> label 0, poids 0.30
```

Ces mois sont utilises pour enrichir l'apprentissage des situations saines, tout en gardant la calibration sur les vrais points officiels `T/T-24`.

Le modele final est un blend de modeles tabulaires calibre puis shrinke:

```text
p_final = 0.70 * p_pseudoneg_blend + 0.30 * prior_train
```

Cette version est celle que l'equipe defend.
