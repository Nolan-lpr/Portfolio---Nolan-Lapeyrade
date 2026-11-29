# Autocall Phoenix - Pricing Monte Carlo et analyse de risque d'un produit structuré

## Description

Dernier projet de la série, et aboutissement des trois précédents : pricing Monte Carlo d'un **autocall Phoenix**, un produit structuré actions très répandu auprès des investisseurs. Il n'existe **aucune formule fermée** pour ce produit : le pricer réutilise toutes les briques précédentes (trajectoires du dossier 3, Black-Scholes pour la variable de contrôle) et il est validé par des **cas dégénérés** qui le ramènent à des produits connus.

Au-delà du prix, ce projet analyse **le profil de risque du produit** : durée de vie réelle, probabilité et sévérité de perte, sensibilité à la volatilité, comportement du delta.

## Objectif

- Pricer un autocall Phoenix avec **coupons à mémoire** et protection du capital **européenne ou continue**
- Produire les **métriques de distribution** utiles à un structureur ou à un vendeur : probabilité de rappel par date, durée de vie espérée, probabilité et montant de perte
- Calculer le **delta** et le **vega** par différences finies, et comprendre leur signe
- Réduire la variance avec une **variable de contrôle** adaptée au produit

## Contexte : le produit

Un autocall Phoenix est une note dont le remboursement anticipé et les coupons dépendent du niveau d'un sous-jacent actions à des dates d'observation prédéfinies.

**Produit étudié** : note 5 ans, 20 dates d'observation trimestrielles, nominal 100.

| Caractéristique | Niveau | Règle à chaque date d'observation |
|---|---|---|
| Barrière de coupon | 70 % | Si le sous-jacent est au-dessus, le coupon de 2 % est payé (8 % par an) |
| Effet mémoire | | Les coupons manqués précédemment sont rattrapés dès qu'un coupon est payé |
| Niveau de rappel | 100 % | Si le sous-jacent est au-dessus, la note est remboursée par anticipation (nominal + coupon) |
| Protection du capital | 60 % (européenne) | À maturité, si le sous-jacent finit sous 60 %, l'investisseur reçoit nominal × S_T / S_ref |

**Décomposition** : l'investisseur achète une obligation et des coupons conditionnels, et **vend un put down-and-in** (strike 100 %, barrière 60 %). C'est ce put vendu qui finance le coupon élevé, et qui explique presque tout le profil de risque.

## Méthodologie

1. **Simulation** des trajectoires avec `barriere.simuler_chemins`, observées aux 20 dates du contrat.
2. **Boucle sur les dates seulement** : à chaque date, des **masques booléens** indiquent les trajectoires encore vivantes, celles qui touchent un coupon et celles qui sont rappelées. Aucune boucle sur les trajectoires.
3. **Compteur de mémoire** par trajectoire pour rattraper les coupons manqués.
4. **Maturité** : test de la protection (européenne sur S_T, ou continue sur le minimum de la trajectoire).
5. **Actualisation** de chaque flux à sa date, puis moyenne et erreur standard.
6. **Greeks** par différences finies avec **tirages communs**, en séparant le spot courant `S0` du niveau de référence contractuel `S_ref` (sinon, le produit étant invariant d'échelle, son delta serait identiquement nul).
7. **Variable de contrôle** : un put vanille de strike égal à la barrière de protection, évalué sur les mêmes trajectoires. Il ne dépend que de S_T, son espérance Black-Scholes est donc **exacte** (contrairement au put down-and-in fermé, qui est un prix en surveillance continue et injecterait le biais de monitoring dans le résultat).

## Résultats

Paramètres : S = 100, r = 3 %, q = 1 %, σ = 20 %, 200 000 trajectoires.

| Métrique | Valeur |
|---|---|
| Prix | **101,94 ± 0,03** |
| Durée de vie espérée | 1,26 an |
| Rappel à la première date | 49,9 % |
| Survie jusqu'à maturité | 12,9 % |
| Probabilité de perte | 5,7 % |
| Perte moyenne si perte | 52,5 % du nominal |

### 1. Une maturité de 5 ans, une durée de vie de 15 mois

La moitié des trajectoires est rappelée **dès la première date**, et chaque date suivante ne voit que les survivantes de la précédente. La probabilité de perte de 5,7 % paraît rassurante, mais quand la barrière de 60 % est franchie, le sous-jacent a déjà perdu près de la moitié de sa valeur : d'où une perte moyenne de 52,5 points. **Un risque rare mais sévère**, c'est le principe même du produit.

<p align="center">
  <img src="images/proba_rappel.png" width="48%">
  <img src="images/distribution_flux.png" width="45%">
</p>

La distribution des flux (échelle log) montre trois zones : un **pic à 101,24** (rappel à la première date, nominal + un coupon actualisé), un **peigne** de rappels plus tardifs avec plus de coupons, et une **bande continue de pertes** entre 18 et 87 quand la protection est cassée.

### 2. Le porteur est short volatilité

Le vega mesuré est de **-42 par unité de volatilité** (environ -0,42 par point de vol), à l'opposé d'une option vanille. En abaissant la barrière de protection à 20 %, il tombe à **-9** : l'exposition vient bien du **put down-and-in vendu**, et non de la jambe de coupons.

<p align="center"><img src="images/vega.png" width="55%"></p>

### 3. Un delta non monotone, qui devient négatif

Spot courant variant face à un niveau de référence contractuel fixé à 100 (tirages communs, h = 1 %) :

| Spot | 50 | 60 | 80 | 95 | 100 | 110 | 140 |
|---|---|---|---|---|---|---|---|
| Delta | 1,68 | 1,39 | 0,49 | 0,04 | -0,03 | -0,04 | 0,00 |

- **Loin sous la référence**, le put vendu domine et la note bouge **plus que le sous-jacent**.
- **Autour du niveau de rappel**, le delta passe **négatif** : une hausse supplémentaire rend le rappel plus probable, ce qui coupe les coupons restants.
- **Très au-dessus**, la note converge vers un remboursement quasi certain à la date suivante, qui vaut (nominal + un coupon)·e^(-rT/n_obs) = 101,24.

<p align="center"><img src="images/prix_delta_spot.png" width="55%"></p>

### 4. Les tirages communs ne sont plus un confort mais une nécessité

Le payoff est **discontinu** : une trajectoire qui franchit le niveau de rappel active ou supprime tout un bloc de flux. Réutiliser les tirages sur les deux jambes de la différence finie **divise la variance du delta par environ 90**. La pente log-log du bruit en fonction du pas h vaut **-1,00 sans tirages communs** (exactement la loi en 1/h) et **-0,49 avec** : réduire le pas dégrade l'estimation dans le premier cas et l'améliore dans le second.

<p align="center"><img src="images/tirages_communs.png" width="48%"></p>

### 5. Variable de contrôle

Au paramétrage de référence, la corrélation entre le flux de l'autocall et le put de contrôle est de -0,61, soit un facteur de réduction de variance de **1,58** (conforme à 1/(1-ρ²)). Il monte à **3,5** pour un niveau de rappel de 150 %.

Le gain est faible quand le rappel est facile : le contrôle ne voit que la valeur terminale, alors que ce qui différencie les trajectoires est alors **la date à laquelle la note s'arrête**, donc le nombre de coupons perçus. Le contrôle plafonne néanmoins l'erreur standard autour de 0,025, là où elle dépasse 0,04 sans lui pour des niveaux de rappel élevés.

<p align="center"><img src="images/variable_controle.png" width="55%"></p>

### 6. Autres analyses du notebook

- **Prix selon le niveau de rappel** : rendre le rappel plus difficile donne plus de coupons mais expose plus longtemps au put vendu. Avec un coupon de 2 %, le prix monte ; le coupon qui équilibre les deux effets est d'environ 1,26 % par trimestre.
- **Protection continue contre européenne** : la protection continue vaut systématiquement moins (environ 1 point de nominal), l'essentiel de l'écart apparaissant dans les 20 premiers pas par observation.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `autocall.py` | Pricer de l'autocall et métriques de risque, delta et vega par différences finies, variable de contrôle |
| `test_autocall.py` | 21 tests unitaires (pytest) |
| `notebook_autocall.ipynb` | Analyse complète du produit : distribution, vega, delta, tirages communs, variable de contrôle |
| `images/` | Graphiques extraits du notebook |

Ce dossier s'appuie sur `black_scholes.py`, `Monte_Carlo.py` et `barriere.py` (dossiers 1 à 3) : les imports vers les dossiers précédents sont gérés automatiquement, il suffit de cloner le repo en entier.

## Validation

**21 tests unitaires**, tous au vert. Les tests ont été conçus avec l'aide de l'IA, puis débogués et étendus à la main.

Aucune formule fermée n'existe pour un autocall Phoenix : les **cas dégénérés** remplacent la référence.
- Coupon nul et rappel impossible : le produit devient une **obligation zéro-coupon** (prix exact)
- Protection placée à 100 % : zéro-coupon **moins un put vanille** (vérifié contre `black_scholes.py`)
- Niveau de rappel nul : un **flux unique certain** à la première date
- Cohérence interne : probabilités de rappel + survie = 1, monotonies dans le bon sens (coupon, barrières, mémoire, type de protection), delta stable avec tirages communs

## Technologies utilisées

- **Python 3.x**
- **NumPy** : simulation vectorisée et masques booléens
- **SciPy** : Black-Scholes pour la variable de contrôle
- **pytest** : tests unitaires
- **pandas, matplotlib** : tableaux et graphiques

## Utilisation

```bash
# Depuis ce dossier
pytest -v test_autocall.py        # lancer les tests
jupyter notebook notebook_autocall.ipynb   # ouvrir le notebook
```

### Exemple de code

```python
import autocall as ac

marche = dict(r=0.03, q=0.01, sigma=0.20, T=5.0, n_obs=20, n_sims=200_000, seed=0)
produit = dict(coupon=0.02, niveau_rappel=1.0, barriere_coupon=0.7, barriere_protection=0.6)

res = ac.prix_autocall_mc(100.0, **produit, **marche)
print(f"Prix : {res['prix']:.2f} +/- {res['err_std']:.2f}")          # 101.94 +/- 0.03
print(f"Durée de vie : {res['duree_vie_moyenne']:.2f} ans")           # 1.26
print(f"Proba de perte : {res['proba_perte']:.1%}")                   # 5.7 %

# Sensibilités (tirages communs)
vega = ac.vega_autocall(100.0, **produit, **marche)                   # environ -42
delta = ac.delta_autocall(80.0, S_ref=100.0, **produit, **marche)     # spot 80, référence 100

# Avec variable de contrôle
res_vc = ac.prix_autocall_mc_controle(100.0, **produit, **marche)
print(res_vc["facteur_reduction"])                                    # environ 1.58
```

## Limites

- **Volatilité constante** : c'est ici que l'hypothèse coûte le plus cher. Le payoff dépend de la queue gauche, là où le skew actions est le plus pentu, et le put down-and-in vendu est valorisé sur une surface plate.
- **Pricing à l'émission uniquement** : le pricer suppose toutes les dates d'observation à venir. Une note déjà émise nécessiterait les dates écoulées et l'état du compteur de mémoire.
- **Biais de monitoring sur la protection continue** : les dates contractuelles n'ont pas de biais, mais la protection continue en a un, et la correction de Broadie-Glasserman-Kou n'y est pas encore appliquée.
- **Pin risk non mesuré** : le gamma au voisinage du niveau de rappel juste avant une date d'observation, risque important pour un desk, n'est pas encore étudié.

## Applications pratiques

- **Structuration** : calibrer le coupon ou les barrières pour atteindre un prix cible
- **Vente** : expliquer à un client la durée de vie réelle et le risque de perte du produit
- **Gestion des risques** : comprendre l'exposition vega et le delta non monotone d'un book d'autocalls

***

*Dernière mise à jour : Novembre 2026*
