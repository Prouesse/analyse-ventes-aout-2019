# Analyse Décisionnelle des Ventes - Août 2019

## Contexte et Problématique
Une entreprise américaine spécialisée dans la vente d'équipements électroniques souhaite optimiser sa stratégie commerciale, sa gestion des stocks et ses campagnes promotionnelles à partir de son historique de transactions d'août 2019.

**Problématique :** Comment évoluent les performances commerciales selon les produits, les périodes d'achat et les zones géographiques, et quels leviers actionner pour maximiser le chiffre d'affaires et le panier client ?

## Objectifs et Questions d'analyse
* **Performance Produits :** Quels articles dominent en volume et lesquels génèrent le plus de chiffre d'affaires ?
* **Comportement d'achat :** Quel est le panier moyen et médian par commande, et quels produits sont le plus souvent achetés en groupe ?
* **Temporalité :** Quelles sont les heures de pointe, les meilleurs jours de la semaine et les périodes de forte ou faible activité au fil du mois ?
* **Géographie :** Quelles villes portent l'activité commerciale ?

## Données et Méthodologie
Le jeu de données initial (`Sales_August_2019.csv`) contient **12 010 lignes** et 6 variables (`Order ID`, `Product`, `Quantity Ordered`, `Price Each`, `Order Date`, `Purchase Address`).

**Étapes de préparation et de nettoyage :**
1. Suppression des 28 lignes vides (`NaN`), des doublons et des 25 faux en-têtes répétés au milieu du fichier, aboutissant à **11 939 transactions valides**.
2. Conversion des quantités et prix unitaires au format numérique (`int` et `float`).
3. Uniformisation des dates au format américain (`Mois/Jour/Année`) et création de nouvelles variables analytiques : Chiffre d'affaires (`CA`), Heure (`Hour`), Jour de la semaine (`Day`), Numéro du jour (`Day_Num`) et Ville (`City`).
4. Analyse univariée, bivariée et visualisation graphique sous Python.

## Principaux Résultats
* **Chiffre d'affaires global :** L'activité génère un total de **2 241 027,80 $** sur **11 481 commandes uniques**.
* **Volume vs Valeur :** Les piles AAA (`2 017` unités) et AA (`1 826` unités) dominent en volume, mais le chiffre d'affaires est porté par les ordinateurs et smartphones, menés par le MacBook Pro (`506 600 $`) et l'iPhone (`306 600 $`).
* **Panier moyen vs Médiane :** Le panier moyen s'élève à **195,19 $**, alors que la médiane se situe à **14,95 $**. Cela révèle une forte proportion de clients achetant un seul petit accessoire, tandis que quelques commandes d'équipements coûteux (jusqu'à `2 300 $`) tirent la moyenne vers le haut.
* **Temporalité :** Deux pics d'achat se distinguent dans la journée à **12h** (`155 487 $`) et en soirée à **19h** (`157 381 $`) et **20h** (`151 492 $`). Sur la semaine, le **samedi** (`374 703 $`) et le **jeudi** (`362 921 $`) enregistrent les meilleures performances. Au fil du mois, l'activité atteint un sommet le **10 août** (`95 148 $`) avant un creux marqué entre le **18 et le 21 août** (`53 060 $`).
* **Géographie :** **San Francisco** (`538 690 $`), **Los Angeles** (`343 731 $`) et **New York City** (`302 375 $`) concentrent à elles seules plus de la moitié du chiffre d'affaires total.

## Recommandations Stratégiques
1. **Développer les ventes groupées (Cross-selling) :** Proposer des suggestions et packs promotionnels lors du passage en caisse (ex. câble de charge, piles ou écouteurs à tarif préférentiel) afin d'augmenter la **médiane du panier** (actuellement à `14,95 $`). Cibler la médiane plutôt que la moyenne permet de faire monter en gamme la moitié de la base clients quotidienne plutôt que de dépendre de quelques gros acheteurs isolés.
2. **Cibler les créneaux publicitaires :** Concentrer les campagnes promotionnelles entre **11h et 13h** puis entre **18h et 21h**, et lancer les offres de fin de semaine dès le **jeudi** pour capter le pic du samedi.
3. **Dynamiser la troisième semaine du mois :** Mettre en place une opération de ventes flash entre le **18 et le 21 du mois** pour compenser la baisse d'activité observée sur cette période.
4. **Optimiser les stocks par zone :** Prioriser l'approvisionnement en produits à forte valeur ajoutée (ordinateurs et téléphones) dans les entrepôts de **San Francisco, Los Angeles et New York City** afin d'éviter toute rupture de stock.

## Outils et Structure du dépôt
* **Outils :** Python 3, Jupyter Notebook, Pandas, Matplotlib.
* `Sales_August_2019.csv` : Jeu de données brut.
* `Analyse_Ventes_Aout.ipynb` : Notebook complet (contextualisation, nettoyage, analyses, graphiques et recommandations).
