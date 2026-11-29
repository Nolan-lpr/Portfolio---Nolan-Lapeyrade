# Derivatives Pricing - De Black-Scholes à l'autocall Phoenix

## Description

Implémentation **progressive** de modèles de pricing de produits dérivés en Python. Le projet part de la formule fermée de Black-Scholes et monte en complexité, module par module, jusqu'au pricing Monte Carlo d'un **autocall Phoenix**, un produit structuré pour lequel aucune formule fermée n'existe.

## Objectif

Construire un moteur de pricing dont **chaque brique est validée par la précédente** :
- le Monte Carlo est validé contre la formule fermée de Black-Scholes,
- les options barrières sont validées contre le Monte Carlo et contre la formule de Reiner-Rubinstein,
- l'autocall, sans référence analytique, est validé par des **cas dégénérés** qui le ramènent à des produits connus (obligation zéro-coupon, put vanille, flux certain).

L'objectif n'est pas seulement d'obtenir un prix, mais de **comprendre et mesurer les erreurs numériques** (erreur statistique, biais de discrétisation, bruit des Greeks) et les **risques du produit** (vega, delta, queue de distribution).

## Organisation du dossier

```
Derivatives_Pricing/
├── src/                        Code de la librairie (4 modules)
├── tests/                      280 tests unitaires, un fichier par module
├── 1_Black_Scholes_Greeks/     Notebook + README : formule fermée et Greeks
├── 2_Monte_Carlo/              Notebook + README : Monte Carlo et réduction de variance
├── 3_Options_Barrieres/        Notebook + README : barrières et biais de monitoring
├── 4_Autocall_Phoenix/         Notebook + README : autocall Phoenix
├── conftest.py                 Ajoute src/ au chemin Python pour pytest
└── pyproject.toml              Configuration pytest
```

| Étape | Module (`src/`) | Notebook | Ce qu'il apporte |
|---|---|---|---|
| 1 | `black_scholes.py` | [1_Black_Scholes_Greeks](1_Black_Scholes_Greeks/README.md) | Prix et Greeks analytiques, référence de tout le projet |
| 2 | `Monte_Carlo.py` | [2_Monte_Carlo](2_Monte_Carlo/README.md) | Simulation, réduction de variance, Greeks par différences finies |
| 3 | `barriere.py` | [3_Options_Barrieres](3_Options_Barrieres/README.md) | Trajectoires complètes, dépendance au chemin, biais de monitoring |
| 4 | `autocall.py` | [4_Autocall_Phoenix](4_Autocall_Phoenix/README.md) | Produit structuré complet, métriques de risque, variable de contrôle |

Les dépendances suivent cette progression :

```
black_scholes.py     formule fermée, référence de tout le projet
       ▼
Monte_Carlo.py       importe black_scholes
       ▼
barriere.py          importe black_scholes, Monte_Carlo
       ▼
autocall.py          importe black_scholes, Monte_Carlo, barriere
```

Le détail de chaque module est dans [src/README.md](src/README.md), et la stratégie de validation dans [tests/README.md](tests/README.md).

## Paramètres de référence

Sauf mention contraire, tous les résultats utilisent les mêmes paramètres de marché :

| Paramètre | Valeur |
|---|---|
| Spot S | 100 |
| Strike K | 100 |
| Taux sans risque r | 3 % |
| Dividende continu q | 1 % |
| Volatilité σ | 20 % |
| Maturité T | 1 an (5 ans pour l'autocall) |

## Validation

La librairie est couverte par **280 tests unitaires** (pytest), tous au vert. Les tests ont été conçus avec l'aide de l'IA, puis débogués et étendus à la main.

```bash
pytest -v tests/
```

Principes de validation :
- **Identités exactes** : parité call-put, parité in-out des barrières, martingale E[S_T] = S·e^((r-q)T)
- **Comparaison à une formule fermée** avec une tolérance statistique (en nombre d'écarts-types)
- **Cas dégénérés** : barrière inatteignable ou franchie dès le départ, autocall ramené à un zéro-coupon
- **Monotonies et bornes** : sens de variation attendu des prix et des Greeks

## Technologies utilisées

- **Python 3.x**
- **NumPy** : simulation vectorisée (pas de boucle sur les trajectoires)
- **SciPy** : loi normale (`scipy.stats.norm`)
- **pytest** : tests unitaires
- **pandas, matplotlib** : notebooks d'analyse

## Utilisation

```bash
# Installer les dépendances
pip install numpy scipy pytest pandas matplotlib jupyter

# Lancer les tests
pytest -v tests/

# Ouvrir un notebook (depuis son dossier, pour que le chemin vers src/ soit trouvé)
cd 4_Autocall_Phoenix
jupyter notebook notebook_autocall.ipynb
```

Chaque notebook ajoute automatiquement `../src` au chemin Python : il suffit de le lancer depuis son propre dossier.

## Limites générales du modèle

- **Volatilité constante** : c'est la limite la plus importante pour l'autocall, dont le payoff dépend de la queue gauche de la distribution, là où le skew actions est le plus pentu.
- **Taux et dividendes constants**, ce qui n'est pas réaliste sur un produit de 5 ans.
- **Pas de sauts** : la diffusion est continue, alors que les gaps de marché comptent pour une barrière.

Les limites propres à chaque module sont détaillées dans le README de chaque sous-dossier.

## Pistes d'amélioration

- Volatilité locale ou stochastique (Heston) pour capter le skew
- Correction de Broadie-Glasserman-Kou sur la protection continue de l'autocall
- Pricing d'une note déjà émise (dates écoulées, compteur de coupons mémoire)
- Stockage du seul minimum courant au lieu de la trajectoire complète, pour lever la contrainte mémoire

## Contact

GitHub : https://github.com/Nolan-lpr

***

*Dernière mise à jour : Novembre 2026*
