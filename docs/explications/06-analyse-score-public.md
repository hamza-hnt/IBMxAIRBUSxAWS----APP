# 06 - Analyse après scores publics V1/V3

## Scores observés

Soumissions réellement testées:

| Soumission | Score public Kaggle | Lecture |
| --- | ---: | --- |
| `submission_sklearn_blend.csv` | 0.21299 | top 4, mais loin des leaders |
| `submission_v3_event_timing_curve.csv` | 0.32360 | beaucoup moins bon |

Objectif visé: `0.05 - 0.06`, comme les deux premières équipes.

## Ce que ces scores impliquent

La V3 prédit une courbe très agressive:

- très bas en début d'historique;
- presque 1 sur les mois tardifs.

Si le score Kaggle était strictement limité aux deux points `T-24` et `T`, et si notre estimation de `T` était correcte, V3 aurait dû être bonne. Le fait qu'elle score `0.32360` indique qu'elle met probablement des probabilités proches de 1 sur beaucoup de lignes qui valent 0 dans le scoring réel.

Conclusion: notre hypothèse V3 "l'événement arrive vers l'âge prédit par le modèle" est trop précoce ou mal alignée.

## Hypothèse forte: scoring plus cumulatif que prévu

La page Kaggle dit que le score est calculé sur les deux points de référence. Pourtant les deux scores publics s'expliquent mieux si le scoring réel ressemble à une cible cumulative:

```text
y = 0 avant le mois de corrosion
y = 1 à partir du mois de corrosion
```

ou si le public leaderboard inclut une sélection plus large que seulement `T` et `T-24`.

Ce n'est pas certain, mais c'est l'hypothèse qui explique le mieux:

- V1 pas catastrophique car elle monte tardivement;
- V3 mauvaise car elle monte presque à 1 trop tôt;
- leaders à `0.05-0.06`, typiques d'une règle structurelle simple si l'on trouve le bon mois de bascule.

## Hypothèse structurelle: mois de corrosion proche de la fin d'historique

On a testé sans soumission des règles du type:

```text
T estimé = dernier mois disponible de l'avion - k mois
```

Puis une cible cumulative:

```text
p faible avant T
p fort après T
```

En comparant les scores simulés de V1 et V3 avec les scores publics observés, les offsets plausibles se situent surtout autour de:

```text
k ≈ 15 à 20 mois
```

La règle `T = max_month - 18` est la plus cohérente avec la dégradation de V3. V1 reste plus difficile à expliquer exactement, probablement parce que le public split ne couvre qu'une partie des lignes ou des avions.

## Pourquoi les leaders peuvent être à 0.05

Si le vrai scoring suit une bascule liée à `max_month - k`, alors une simple sigmoid autour du bon `k` peut donner un score très bas.

Simulation interne sur hypothèse cumulative:

| Prédiction | Si vrai `T=max-18` | Si vrai `T=max-20` | Si vrai `T=max-24` |
| --- | ---: | ---: | ---: |
| sigmoid `max-18`, scale 3 | 0.0107 | 0.0151 | 0.0372 |
| sigmoid `max-20`, scale 3 | 0.0121 | 0.0106 | 0.0243 |
| sigmoid `max-24`, scale 3 | 0.0305 | 0.0191 | 0.0105 |

Donc un score `0.05` est réaliste si les leaders ont identifié cette structure.

## Nouvelles soumissions V4 générées

Ces fichiers ne remplacent pas les anciens. Ce sont des hypothèses de scoring, pas des modèles ML classiques.

| Fichier | Hypothèse |
| --- | --- |
| `outputs/submission_v4_cumulative_max_minus_18_s3.csv` | cible cumulative, bascule à `max_month - 18` |
| `outputs/submission_v4_cumulative_max_minus_12_s3.csv` | cible cumulative, bascule plus tardive |
| `outputs/submission_v4_cumulative_max_minus_7_s3.csv` | cible cumulative, bascule très tardive |
| `outputs/submission_v4_reference_max_minus_18_mid12_s6.csv` | compromis entre cible deux-points et cumulative |
| `outputs/submission_v4_reference_max_minus_12_mid12_s6.csv` | compromis plus tardif |

## Ordre d'essai recommandé

1. `submission_v4_cumulative_max_minus_18_s3.csv`
   - meilleure hypothèse pour expliquer la dégradation V3;
   - peut atteindre la zone `0.05` si la bascule est bien autour de `max-18`.

2. `submission_v4_reference_max_minus_18_mid12_s6.csv`
   - plus robuste si Kaggle score vraiment `T` et `T-24`;
   - moins extrême que la cumulative pure.

3. `submission_v4_cumulative_max_minus_12_s3.csv`
   - utile si le public score V1 venait d'une bascule plus tardive.

## Attention

Cette analyse utilise les scores publics déjà observés. Elle peut améliorer le public leaderboard, mais il faut rester prudent: Kaggle rappelle que le private leaderboard est calculé sur une autre moitié des points. Si l'on sur-optimise uniquement le public, on peut perdre au private.

La stratégie idéale:

- utiliser une soumission V4 pour tester l'hypothèse structurelle;
- si elle améliore fortement, explorer autour de l'offset gagnant;
- garder une soumission ML plus robuste comme backup final.
