# Volatility Forecasting - Prévision de la volatilité réalisée du S&P 500

## Description

Mini-projet d'**apprentissage profond appliqué à la finance**, réalisé en binôme avec Ilyas. Il compare des **baselines économétriques classiques** à plusieurs **architectures de deep learning** pour prévoir la volatilité réalisée du S&P 500 à court terme.

La question centrale : **les réseaux de neurones apportent-ils un vrai gain** face à des références simples, et le classement des modèles dépend-il de la métrique choisie ?

## Objectif

Prévoir la **volatilité réalisée annualisée du S&P 500**, calculée sur 21 jours, à un jour d'horizon ($RV_{t+1}$), puis comparer les modèles sur trois métriques (RMSE, MAE, QLIKE).

## Contexte théorique

### Volatilité réalisée

À partir des rendements logarithmiques journaliers $r_t = \ln(P_t / P_{t-1})$, la volatilité réalisée annualisée sur 21 jours de bourse est :

$$RV_t = \sqrt{\frac{252}{21} \sum_{i=0}^{20} r_{t-i}^2}$$

### Clustering de volatilité

La volatilité est fortement **persistante** : un jour agité est souvent suivi d'un autre jour agité. L'autocorrélation de la volatilité réalisée décroît lentement, alors que celle des rendements est quasi nulle. C'est ce qui rend la **baseline naïve** étonnamment difficile à battre.

![Autocorrélations des rendements et de la volatilité réalisée](images/autocorrelations.png)

### Modèles comparés

**Baselines**
- **Naïve** : $\widehat{RV}_{t+1} = RV_t$
- **HAR-RV** (Corsi, 2009) : régression linéaire sur la volatilité d'hier, la moyenne sur 5 jours et la moyenne sur 21 jours, qui capte la mémoire longue de la volatilité (composantes journalière, hebdomadaire, mensuelle)
- **GARCH(1,1)** : $\sigma_t^2 = \omega + \alpha\, \varepsilon_{t-1}^2 + \beta\, \sigma_{t-1}^2$, avec $\alpha + \beta < 1$, **réestimé chaque jour** du jeu de test

**Deep learning** (TensorFlow / Keras)
- **MLP** : plusieurs variantes (1 à 3 couches cachées, avec ou sans dropout)
- **1D-CNN** : convolutions causales sur une fenêtre de 60 jours, pour détecter des motifs locaux (pics, retournements)
- **LSTM** et **GRU** : réseaux récurrents sur la même fenêtre de 60 jours

## Données

**Source** : Yahoo Finance via `yfinance`, téléchargement automatique au premier lancement.

| Série | Ticker | Période |
|---|---|---|
| S&P 500 (cours et volume) | `^GSPC` | 01/01/2005 au 31/12/2024 |
| Indice de volatilité implicite (« indice de la peur ») | `^VIX` | même période |

**Features** : volatilité réalisée d'hier, moyennes sur 5 et 21 jours (décalées d'un jour), rendement log et sa valeur absolue, VIX, volume en log.
**Cible** : la volatilité réalisée du lendemain.

![Cours du S&P 500, rendements log et volatilité réalisée](images/sp500_rendements_vol.png)

## Méthodologie

1. **Construction des features** et de la cible, toutes décalées pour n'utiliser que l'information disponible à la date t.
2. **Split temporel** 70 % train / 15 % validation / 15 % test, découpé par date (le test couvre les données les plus récentes) pour éviter toute fuite du futur.
3. **Normalisation** par `StandardScaler`, ajusté **uniquement sur le train** puis appliqué à la validation et au test.
4. **Fenêtres glissantes de 60 jours** pour les modèles séquentiels (1D-CNN, LSTM, GRU).
5. **Entraînement** : Adam (lr = 1e-3), perte MSE, early stopping (patience = 10), 80 epochs maximum.
6. **Moyenne sur 5 runs** pour les MLP et le 1D-CNN, afin de lisser la variance due à l'initialisation aléatoire (LSTM et GRU : un seul run pour l'instant).
7. **GARCH(1,1)** réestimé chaque jour du test sur tout l'historique disponible jusqu'à cette date, puis prévision annualisée.

## Métriques

| Métrique | Formule | Ce qu'elle mesure |
|---|---|---|
| RMSE | $\sqrt{\frac{1}{n}\sum (y - \hat{y})^2}$ | Erreur quadratique moyenne, dans l'unité de la cible |
| MAE | $\frac{1}{n}\sum \lvert y - \hat{y} \rvert$ | Erreur absolue moyenne, plus robuste aux valeurs extrêmes |
| QLIKE | $\frac{1}{n}\sum \left( \ln \hat{\sigma}^2 + \frac{\sigma^2}{\hat{\sigma}^2} \right)$ | Perte de référence en prévision de volatilité, qui **pénalise fortement la sous-estimation** |

## Résultats

Jeu de test : du 05/01/2022 au 27/12/2024 (plus la valeur est basse, meilleur est le modèle).

| Modèle | RMSE | MAE | QLIKE |
|---|---|---|---|
| Naïve | **0,0093** | **0,0055** | -2,7740 |
| MLP20 (3 couches, sans dropout) | 0,0095 | 0,0063 | -2,7743 |
| MLP30 (3 couches de 64, sans dropout) | 0,0096 | 0,0061 | -2,7740 |
| MLP0 (2 couches, sans dropout) | 0,0097 | 0,0064 | -2,7736 |
| MLP (2 couches + dropout) | 0,0099 | 0,0067 | -2,7736 |
| Régression HAR-RV | 0,0130 | 0,0087 | -2,7668 |
| LSTM | 0,0133 | 0,0093 | -2,8163 |
| GRU | 0,0136 | 0,0095 | **-2,8173** |
| GARCH(1,1) | 0,0276 | 0,0226 | -2,7193 |
| 1D-CNN | 0,0301 | 0,0224 | -2,7644 |

### Observations clés

| Constat | Explication |
|---|---|
| La **baseline naïve** est la meilleure en RMSE et MAE | Le fort clustering de la volatilité rend « demain = aujourd'hui » très difficile à battre à un jour |
| **LSTM et GRU dominent nettement en QLIKE**, naïve incluse | La métrique la plus pertinente pour la volatilité récompense les modèles qui ne sous-estiment pas les pics |
| Le **GARCH(1,1)** est le moins bon sur les trois métriques | Réestimé sur un historique qui grandit sans cesse, il réagit lentement aux ruptures récentes, contrairement aux modèles à fenêtre fixe |
| Le **1D-CNN** surestime la volatilité | Biais plutôt conservateur, qui l'empêche de se distinguer une fois LSTM et GRU dans la comparaison |
| Le **dropout** dégrade légèrement les MLP | Sur un problème aussi bruité et peu dimensionnel, la régularisation supplémentaire n'aide pas |

**Conclusion** : le classement dépend fortement de la métrique. Pour un usage en gestion des risques, où sous-estimer la volatilité coûte cher, **QLIKE est la métrique à privilégier**, et les réseaux récurrents y apportent un vrai gain.

## Technologies utilisées

- **Python 3.x**
- **yfinance** : données de marché
- **pandas, NumPy** : construction des features
- **scikit-learn** : normalisation, régression HAR-RV
- **arch** : modèle GARCH(1,1)
- **TensorFlow / Keras** : MLP, 1D-CNN, LSTM, GRU
- **matplotlib, seaborn** : visualisations

## Utilisation

```bash
# Installer les dépendances
pip install yfinance arch tensorflow scikit-learn matplotlib seaborn pandas numpy

# Exécuter le notebook cellule par cellule
jupyter notebook Volatility_Forecasting.ipynb
```

### Exemple de code

```python
import numpy as np
import yfinance as yf

# Données
spx = yf.download("^GSPC", start="2005-01-01", end="2024-12-31")
ret = np.log(spx["Close"] / spx["Close"].shift(1)).squeeze()

# Volatilité réalisée annualisée sur 21 jours
vol = np.sqrt(252 * (ret**2).rolling(21).mean())

# Features HAR-RV, décalées d'un jour, et cible du lendemain
vol_hier = vol.shift(1)
vol_5j = vol.rolling(5).mean().shift(1)
vol_21j = vol.rolling(21).mean().shift(1)
cible = vol.shift(-1)

# Baseline naïve : la volatilité de demain est celle d'aujourd'hui
prevision_naive = vol
```

## Applications pratiques

- **Gestion des risques** : calcul de VaR et dimensionnement des positions selon la volatilité prévue
- **Trading de volatilité** : comparer la volatilité prévue à la volatilité implicite (VIX)
- **Pricing d'options** : choix de la volatilité d'entrée d'un pricer

## Pistes d'amélioration

- Tester un **Transformer** léger
- Ajouter des **features exogènes** (spreads de crédit, taux, indicateurs macro)
- Étendre l'évaluation à d'autres **horizons** (5 et 10 jours)
- Moyenner **LSTM et GRU sur plusieurs runs**, comme les MLP et le 1D-CNN
- Ajouter un **test de Diebold-Mariano** pour vérifier que les écarts de performance sont statistiquement significatifs

## Auteurs

- Nolan Lapeyrade ([@Nolan-lpr](https://github.com/Nolan-lpr))
- Ilyas (co-auteur du mini-projet)

***

*Dernière mise à jour : Novembre 2026*
