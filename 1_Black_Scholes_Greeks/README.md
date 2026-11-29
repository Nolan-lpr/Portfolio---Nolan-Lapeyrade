# Black-Scholes et Greeks - Pricing analytique d'options européennes

## Description

Premier projet de la série : pricing **en formule fermée** des calls et puts européens dans le modèle de Black-Scholes avec dividende continu, et calcul **analytique** des cinq Greeks. Ce module sert de **référence exacte** pour valider tous les projets suivants (Monte Carlo, barrières, autocall).

## Objectif

- Implémenter un pricer Black-Scholes **vectorisé** et robuste aux cas limites
- Calculer les Greeks analytiques (Delta, Gamma, Vega, Theta, Rho)
- **Comprendre visuellement** le comportement de chaque Greek selon le spot et la maturité, et l'expliquer par la formule

## Contexte théorique

Sous la probabilité risque-neutre, le sous-jacent suit un mouvement brownien géométrique :

$$dS_t = (r - q)\, S_t\, dt + \sigma\, S_t\, dW_t$$

Le prix d'un call européen est alors :

$$C = S e^{-qT} N(d_1) - K e^{-rT} N(d_2)$$

$$d_1 = \frac{\ln(S/K) + (r - q + \sigma^2/2)\,T}{\sigma\sqrt{T}}, \qquad d_2 = d_1 - \sigma\sqrt{T}$$

et le put s'en déduit par la **parité call-put** : $C - P = S e^{-qT} - K e^{-rT}$.

### Les Greeks implémentés

| Greek | Définition | Formule (call) |
|---|---|---|
| Delta | ∂V/∂S | $e^{-qT} N(d_1)$ |
| Gamma | ∂²V/∂S² | $\frac{e^{-qT} N'(d_1)}{S \sigma \sqrt{T}}$ |
| Vega | ∂V/∂σ | $S e^{-qT} N'(d_1) \sqrt{T}$ |
| Theta | ∂V/∂t (par jour calendaire) | voir `black_scholes.py` |
| Rho | ∂V/∂r | $K T e^{-rT} N(d_2)$ |

## Méthodologie

- **Vectorisation** : toutes les fonctions acceptent des tableaux NumPy (broadcasting), ce qui permet de tracer un Greek sur une grille de 100 spots et 3 maturités en un seul appel.
- **Cas limites** : quand σ√T = 0, la formule n'est plus définie ; la fonction renvoie alors directement le payoff actualisé (Greeks nuls), ce qui évite toute division par zéro.
- **Conventions** : theta exprimé **par jour calendaire** (division par 365), vega **par unité de volatilité** (et non par point de volatilité).

## Résultats

Paramètres : S = K = 100, r = 3 %, q = 1 %, σ = 20 %, T = 1 an.

| Quantité | Valeur |
|---|---|
| Prix du call | 8,8273 |
| Prix du put | 6,8669 |
| Delta (call) | 0,5735 |
| Gamma | 0,0194 |
| Vega | 38,72 |
| Theta (call, par jour) | -0,0130 |
| Rho (call) | 48,52 |

![Greeks d'un call selon le spot, pour trois maturités](images/greeks_grille.png)

### Observations clés

**Delta**
- Le delta du call reste entre 0 et $e^{-qT}$, celui du put entre $-e^{-qT}$ et 0.
- Le spot qui donne un delta de 0,5 est **toujours inférieur au strike** : ici r > q, donc le forward est au-dessus du spot, et l'option est « à la monnaie forward » avant d'être à la monnaie spot. Le terme de convexité σ²T/2 accentue l'écart quand la maturité augmente.

**Gamma**
- Très grand et très resserré autour du strike pour les maturités courtes ($\sqrt{T}$ au dénominateur).
- Le spot de gamma maximal s'éloigne du strike quand T augmente : 99,5 à 1 mois, 96,2 à 6 mois, 85,1 à 2 ans.

**Vega**
- À l'inverse du gamma, le vega **augmente avec la maturité** et il est maximal autour du strike.

**Theta**
- Le theta est le plus négatif à la monnaie : c'est là que l'option perd le plus de valeur temps chaque jour.
- Le theta d'un **put très dans la monnaie peut être positif** : sa valeur est proche de $K e^{-rT} - S$, et l'actualisation du strike reçu à maturité l'emporte sur la perte de valeur temps. Un call peut de même avoir un theta positif si q est bien supérieur à r (exemple tracé dans le notebook avec r = 1 %, q = 6 %).
- Tout se résume par l'EDP de Black-Scholes, qui relie theta, delta et gamma :

$$\Theta + (r - q) S \Delta + \tfrac{1}{2} \sigma^2 S^2 \Gamma = r V$$

**Rho**
- Presque négligeable pour une option à 1 mois, il croît fortement avec la maturité.
- Toujours positif pour un call (le strike payé est actualisé plus fortement quand les taux montent), négatif pour un put.

<p align="center">
  <img src="images/theta_put.png" width="45%">
  <img src="images/rho_call.png" width="45%">
</p>

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `black_scholes.py` | Pricer Black-Scholes (`price`) et Greeks analytiques (`delta`, `gamma`, `vega`, `theta`, `rho`) |
| `test_black_scholes.py` | 158 tests unitaires (pytest) |
| `BS_greeks_notebook.ipynb` | Analyse graphique de chaque Greek selon le spot et la maturité |
| `images/` | Graphiques extraits du notebook |

Ce module n'a aucune dépendance interne : c'est la base sur laquelle s'appuient les dossiers 2 à 4.

## Validation

**158 tests unitaires**, tous au vert. Les tests ont été conçus avec l'aide de l'IA, puis débogués et étendus à la main.

- **Parité call-put** sur une grille de paramètres
- Greeks analytiques comparés à des **différences finies centrées** sur le prix
- **Monotonies et convexité** : croissance en spot et en volatilité, décroissance et convexité en strike
- **Cas dégénérés exacts** (volatilité ou maturité nulle) et volatilité très élevée
- **Propriétés des Greeks** : signes attendus, gamma et vega identiques pour le call et le put, écart des deltas call-put égal à e^(-qT)

## Technologies utilisées

- **Python 3.x**
- **NumPy** : calcul vectorisé
- **SciPy** : fonction de répartition et densité de la loi normale
- **pytest** : tests unitaires
- **matplotlib** : graphiques des Greeks

## Utilisation

```bash
# Depuis ce dossier
pytest -v test_black_scholes.py        # lancer les tests
jupyter notebook BS_greeks_notebook.ipynb   # ouvrir le notebook
```

### Exemple de code

```python
import numpy as np
import black_scholes as bs

S, K, r, q, sigma, T = 100, 100, 0.03, 0.01, 0.20, 1.0

prix_call = bs.price(S, K, r, q, sigma, T, kind="call")    # 8.8273
delta = bs.delta(S, K, r, q, sigma, T, kind="call")        # 0.5735

# Vectorisé : delta sur une grille de spots, en un seul appel
spots = np.linspace(50, 150, 100)
deltas = bs.delta(spots, K, r, q, sigma, T, kind="call")

# Contrôle de la parité call-put
bs.verif_parite_call_put(S, K, r, q, sigma, T)
```

## Limites

- **Volatilité constante** : pas de smile ni de skew. Cette hypothèse sera très coûteuse pour l'autocall, dont le payoff dépend de la queue gauche, là où le skew actions est le plus pentu.
- **Taux et dividendes constants**.
- **Pas de sauts** : trajectoires continues, ce qui sous-estime le risque de gap sur une barrière.
- Le **rho** suppose un déplacement parallèle de toute la courbe des taux, ce qui est une simplification.

## Applications pratiques

- **Référence de validation** pour les pricers numériques (Monte Carlo, barrières)
- **Couverture** : delta-hedging, gestion du gamma et du vega d'un book d'options
- **Variable de contrôle** dans les dossiers Monte Carlo et autocall

***

*Dernière mise à jour : Novembre 2026*
