# Cadrage métier - Airbus Wing Corrosion

## Problème

Airbus fait face à des cas de corrosion d'ailes qui apparaissent trop tôt par rapport au cycle de maintenance attendu. Les checks lourds ont lieu typiquement tous les 6 ans, mais certains avions présentent des problèmes avant ces inspections planifiées.

Ce problème est coûteux et visible pour les airlines:

- immobilisation avion et temps passé en MRO;
- remplacements de pièces anticipés;
- difficulté à planifier équipes, inspections et stock;
- mécontentement client si la corrosion est découverte trop tard;
- besoin de maintenir l'airworthiness sans multiplier les inspections inutiles.

La corrosion dépend fortement de l'environnement subi au sol. Les avions passent beaucoup plus de temps garés qu'en vol, donc le signal utile est surtout l'exposition pendant le parking: humidité, température, sel marin, pollution, précipitations et durée de parking.

## Intuition physique

Le phénomène est progressif et non linéaire. Un avion peut rester longtemps avec un risque faible, puis entrer dans une zone d'accélération lorsque l'exposition cumulée devient défavorable. Les slides illustrent cette logique: risque faible au départ, hausse accélérée, puis probabilité proche de 1 avant inspection si les conditions sont mauvaises.

Il faut donc éviter une approche trop binaire. Une bonne solution doit produire une probabilité calibrée, pas seulement un classement ou une décision `corrosion / pas corrosion`.

## Données disponibles

Les sources décrites dans les slides et Kaggle couvrent:

- événements de corrosion issus de logbooks, TechRequests et maintenance records;
- environnement pendant les parkings, via METAR et Copernicus;
- activité au sol et durée de parking;
- données mensuelles anonymisées par avion.

Dans le repo local, ces sources sont déjà agrégées dans trois fichiers utiles au modèle: `environment_training.csv`, `corrosions_training.csv` et `environment_test.csv`.

## Objectif produit

L'objectif business est de construire une forme de jumeau numérique de corrosion: pour un avion donné et un mois donné, estimer la probabilité que l'inspection révèle une corrosion.

Ce jumeau numérique doit aider Airbus et les MRO à:

- prioriser les avions à haut risque avant les checks;
- regrouper les activités de maintenance;
- réduire les remplacements inutiles ou trop tardifs;
- mieux anticiper les besoins de pièces;
- justifier des changements de design ou de réparation avec des données.

## Angle pitch

Le pitch doit montrer que l'équipe ne fait pas juste un modèle Kaggle. La narration recommandée:

1. Airbus a un problème réel: corrosion précoce, coûts MRO, satisfaction airlines.
2. Le mécanisme est environnemental et cumulatif: l'avion "vieillit" surtout au sol.
3. La solution transforme des historiques météo/pollution/parking en probabilité d'inspection positive.
4. La probabilité est actionnable: elle aide à prioriser les inspections et le stock de pièces.
5. Le modèle reste calibré et explicable: le Brier score mesure la qualité des probabilités, et le jury veut aussi des insights business.

## Critères jury Kaggle

Après le classement par Brier score, les 8 meilleures équipes sont invitées à pitcher. Kaggle détaille 50 points de jury:

- business impact `/20`: problème adressé, insights actionnables, contraintes réelles;
- data processing & tool proficiency `/15`: rigueur des traitements, usage clair d'IBM Bob/outils, code lisible;
- presentation quality `/15`: visualisations claires, narration logique, présentation adaptée au public.

Conséquence: il faut préparer dès le début des graphiques simples et défendables, pas seulement une soumission CSV.
