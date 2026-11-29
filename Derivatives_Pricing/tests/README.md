# tests - Validation de la librairie

**280 tests unitaires** (pytest), un fichier par module, tous au vert. Les tests ont été conçus avec l'aide de l'IA, puis débogués et étendus à la main.

```bash
# Depuis le dossier Derivatives_Pricing/
pytest -v tests/
```

| Fichier | Nombre de tests | Module testé |
|---|---|---|
| `test_black_scholes.py` | 158 | `black_scholes.py` |
| `test_monte_carlo.py` | 63 | `Monte_Carlo.py` |
| `test_barriere.py` | 38 | `barriere.py` |
| `test_autocall.py` | 21 | `autocall.py` |
| **Total** | **280** | |

***

## Stratégie de validation par module

### `test_black_scholes.py`
- **Parité call-put** sur une grille de paramètres
- Greeks analytiques comparés à des **différences finies centrées** sur le prix
- **Monotonies et convexité** : croissance en spot et en volatilité, décroissance et convexité en strike
- **Cas dégénérés exacts** (volatilité ou maturité nulle) et volatilité très élevée
- **Propriétés des Greeks** : signes attendus, gamma et vega identiques pour le call et le put, écart des deltas call-put égal à e^(-qT)

### `test_monte_carlo.py`
- Prix Monte Carlo comparé à **Black-Scholes** avec une tolérance en nombre d'erreurs standard
- **Identité de martingale** : E[S_T] = S·e^((r-q)T), et loi log-normale de S_T (variance, log-rendements gaussiens)
- Décroissance de l'erreur en **N^(-1/2)** (pente log-log proche de -0,5)
- Les méthodes de réduction de variance sont **sans biais**, réduisent effectivement la variance et donnent le même prix

### `test_barriere.py`
- La colonne terminale des trajectoires a **la même loi** que `Monte_Carlo.py`, quel que soit le nombre de pas
- **Parité in-out** (in + out = vanille) avec tirages communs
- Comparaison à la **formule fermée** de Reiner-Rubinstein
- **Cas dégénérés** : barrière inatteignable, ou franchie dès le départ

### `test_autocall.py`
Aucune formule fermée n'existe pour un autocall Phoenix : les **cas dégénérés** remplacent la référence.
- Coupon nul et rappel impossible : le produit devient une **obligation zéro-coupon** (prix exact)
- Protection placée à 100 % : zéro-coupon **moins un put vanille** (vérifié contre `black_scholes.py`)
- Niveau de rappel nul : un **flux unique certain** à la première date
- Cohérence interne : probabilités de rappel + survie = 1, monotonies dans le bon sens (coupon, barrières, mémoire, type de protection)
