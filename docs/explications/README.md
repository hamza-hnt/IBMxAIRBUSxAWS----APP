# Explications du notebook ML final

Ce dossier documente la version que l'equipe defend: [src.ipynb](../../src.ipynb) genere la soumission finale [submission_v7_suggestion_pseudoneg_blend_shrink_070.csv](../../outputs/submission_v7_suggestion_pseudoneg_blend_shrink_070.csv).

## Ordre de lecture

1. [01-cadrage-et-cible.md](01-cadrage-et-cible.md) - cible officielle Kaggle: `T-24 = 0`, `T = 1`.
2. [02-audit-donnees.md](02-audit-donnees.md) - contenu des CSV, tailles, granularite et limites.
3. [03-feature-engineering.md](03-feature-engineering.md) - features physiques et ajouts V7.
4. [04-validation-modeles-calibration.md](04-validation-modeles-calibration.md) - validation, pseudo-negatifs, calibration et shrink.
5. [05-resultats-et-soumission.md](05-resultats-et-soumission.md) - fichier final, checks et interpretation.
6. [06-approche-finale-v7-pseudoneg.md](06-approche-finale-v7-pseudoneg.md) - defense courte de la strategie gagnante.

Version courte pour presentation:

- [../pitch-synthetique.md](../pitch-synthetique.md)

## Artefact final conserve

Le repo nettoye ne conserve qu'un fichier dans `outputs/`:

```text
outputs/submission_v7_suggestion_pseudoneg_blend_shrink_070.csv
```

Les autres fichiers generes pendant l'exploration ont ete retires pour eviter toute ambiguite pendant la defense.
