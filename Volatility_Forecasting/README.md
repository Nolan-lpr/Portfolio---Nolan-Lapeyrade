# Volatility Forecasting - Prévision de la volatilité réalisée du S&P 500

## Description

Projet d'**apprentissage profond appliqué à la finance** qui compare des **baselines économétriques classiques** à plusieurs **architectures de deep learning** (PyTorch) pour prévoir la volatilité réalisée du S&P 500 sur le mois à venir.

La question centrale : **les réseaux de neurones apportent-ils un vrai gain** face à des références simples, et le classement des modèles dépend-il de la métrique choisie ?

## Objectif

Prévoir la **volatilité réalisée annualisée du S&P 500 sur les 21 prochains jours de bourse**, strictement dans le futur, puis comparer les modèles sur trois métriques (RMSE, MAE, QLIKE) en **walk-forward** de 2015 à 2026.

## Contexte théorique

### Variance journalière : estimateur de Parkinson

Le rendement au carré $r_t^2$, avec $r_t = \ln(P_t / P_{t-1})$, est une mesure très bruitée de la variance d'un jour : une journée agitée qui finit à plat donne $r_t^2 \approx 0$. On utilise donc le plus haut et le plus bas du jour avec l'**estimateur de Parkinson** :

$$v_t = \frac{1}{4 \ln 2} \left(\ln \frac{H'_t}{L'_t}\right)^2 \quad \text{avec} \quad H'_t = \max(H_t, C_{t-1}), \; L'_t = \min(L_t, C_{t-1})$$

Cet estimateur sous-estime la variance (le vrai extrême peut tomber entre deux cotations) : $v_t$ est donc **recalé sur la moyenne de $r_t^2$** (facteur de 1,42), mesurée uniquement avant 2015 pour éviter toute fuite d'information.

### Cible

$$y_t = \ln \left( \frac{252}{21} \sum_{i=1}^{21} v_{t+i} \right)$$

Travailler en log réduit l'effet des pics extrêmes. Pour repasser en variance, on applique la **correction de Duan** (car $E[e^{y}] > e^{E[y]}$) : $e^{\hat{y}}$ est multiplié par la moyenne de $e^{y - \hat{y}}$, mesurée sur le train ou la validation, jamais sur le test.

### Clustering de volatilité

La volatilité est fortement **persistante** : son autocorrélation décroît lentement, alors que celle des rendements est quasi nulle. C'est ce qui la rend prévisible, et les baselines simples difficiles à battre.

![Autocorrélations des rendements et de la volatilité réalisée](images/autocorrelations.png)

### Modèles comparés

**Baselines**
- **Naïve** : la variance des 21 prochains jours est égale à celle des 21 derniers jours
- **HAR-RV** (Corsi, 2009) : régression linéaire sur le log de la variance à 1, 5 et 21 jours (composantes journalière, hebdomadaire, mensuelle)
- **GARCH(1,1)** : $\sigma_t^2 = \omega + \alpha\, \varepsilon_{t-1}^2 + \beta\, \sigma_{t-1}^2$, réestimé chaque année ; la prévision est la moyenne des variances prévues sur 21 jours, annualisée

**Deep learning** (PyTorch)
- **MLP** : trois variantes (2 couches avec dropout, 2 couches sans dropout, 3 couches de 128, 64 et 32 neurones)
- **1D-CNN** : convolutions causales sur une fenêtre de 60 jours, pour détecter des motifs locaux (pics, retournements)
- **LSTM** et **GRU** : réseaux récurrents (64 unités) sur la même fenêtre, prévision à partir de l'état du dernier jour

## Données

**Source** : Yahoo Finance via `yfinance`, du 01/01/2005 au 30/11/2026 (5 427 jours exploitables).
- **^GSPC** : S&P 500 (plus haut, plus bas, clôture, volume)
- **^VIX** : indice de volatilité implicite (« indice de la peur »)

**Features** (toutes connues à la date t) :
- **var_1j, var_5j, var_21j** : log de la variance annualisée sur 1, 5 et 21 jours
- **rendement, rendement_abs** : rendement log du jour et sa valeur absolue
- **vix** : log de la variance implicite annualisée $(VIX/100)^2$
- **volume_log** : log du volume échangé

![Cours du S&P 500, rendements log et volatilité réalisée](images/sp500_rendements_vol.png)

## Méthodologie

1. **Walk-forward avec réentraînement annuel**, de 2015 à 2026 (10 ans d'historique dès la première année). Pour chaque année testée :
   - le passé est **purgé de ses 21 derniers jours**, dont la cible chevauche l'année testée ;
   - les 15 % les plus récents servent de **validation**, le reste de **train** (seconde purge de 21 jours entre les deux).
2. **Normalisation** par `StandardScaler`, réajusté chaque année **uniquement sur le train**.
3. **Fenêtres glissantes de 60 jours** pour le 1D-CNN, le LSTM et le GRU, d'un seul jour pour les MLP.
4. **Entraînement** : Adam (lr = 1e-3), perte MSE sur le log de la variance, batchs de 64, 80 epochs maximum, early stopping (patience = 10) avec restauration des meilleurs poids, graine fixe (42).
5. **Retour en variance** avec la correction de Duan, estimée sur le train (HAR-RV) ou la validation (réseaux).

## Métriques

| Métrique | Formule | Ce qu'elle mesure |
|---|---|---|
| RMSE | $\sqrt{\frac{1}{n}\sum (\sigma - \hat{\sigma})^2}$ | Erreur quadratique moyenne, en points de volatilité annualisée |
| MAE | $\frac{1}{n}\sum \lvert \sigma - \hat{\sigma} \rvert$ | Erreur absolue moyenne, plus robuste aux valeurs extrêmes |
| QLIKE | $\frac{1}{n}\sum \left( \ln \hat{\sigma}^2 + \frac{\sigma^2}{\hat{\sigma}^2} \right)$ | Perte de référence en prévision de volatilité, qui **pénalise fortement la sous-estimation** |

Les 21 derniers jours, dont la cible n'est pas encore connue, sont exclus de l'évaluation.

## Résultats

Période de test : de janvier 2015 à fin octobre 2026 (plus la valeur est basse, meilleur est le modèle ; en gras, le meilleur par métrique).

| Modèle | RMSE | MAE | QLIKE |
|---|---|---|---|
| Naïve | 0.0871 | 0.0519 | -2.4719 |
| Régression HAR-RV | **0.0735** | 0.0488 | **-2.6237** |
| GARCH(1,1) | 0.0762 | **0.0481** | -2.6088 |
| MLP (2 couches + dropout) | 0.0762 | 0.0495 | -2.6029 |
| MLP0 (2 couches, sans dropout) | 0.0762 | 0.0495 | -2.6029 |
| MLP20 (3 couches, sans dropout) | 0.0762 | 0.0495 | -2.6029 |
| 1D-CNN | 0.0881 | 0.0582 | -2.4221 |
| LSTM | 0.0804 | 0.0522 | -2.5892 |
| GRU | 0.0790 | 0.0530 | -2.5695 |

### Observations clés

- **HAR-RV en tête** : meilleure en RMSE et en QLIKE. Avec trois variables et un modèle linéaire, elle capte l'essentiel de la mémoire longue de la volatilité.
- **GARCH(1,1) juste derrière** : meilleur en MAE, alors qu'il n'utilise que les rendements de clôture, sans le plus haut et le plus bas ni le VIX.
- **MLP, meilleurs réseaux** : proches du GARCH en RMSE, mais derrière les deux références sur les trois métriques.
- **LSTM et GRU en retrait** : ils battent la naïve en RMSE et en QLIKE, mais pas en MAE.
- **1D-CNN dernier** : moins bon que la naïve sur les trois métriques ; avec la naïve, c'est lui qui sous-estime le plus les pics (QLIKE le plus élevé).

**Conclusion** : les réseaux de neurones n'apportent pas de gain face aux baselines. Avec 2 500 à 5 000 jours d'entraînement selon l'année, ils ont peu de données pour apprendre des non-linéarités utiles, et restent sensibles au surapprentissage et à la graine aléatoire. Le classement change peu d'une métrique à l'autre : HAR-RV et GARCH(1,1) restent les modèles à battre.

## Technologies utilisées

- **yfinance** : données de marché
- **pandas, NumPy** : construction des features
- **scikit-learn** : normalisation, régression HAR-RV, métriques
- **arch** : modèle GARCH(1,1)
- **PyTorch** : MLP, 1D-CNN, LSTM, GRU
- **matplotlib** : visualisations

## Utilisation

```bash
pip install yfinance arch torch scikit-learn matplotlib pandas numpy jinja2
jupyter notebook SP500_Volatility_Forecasting.ipynb
```

### Exemple de code

```python
import numpy as np
import yfinance as yf

spx = yf.download("^GSPC", start="2005-01-01", end="2026-11-30")
high, low, close = (spx[c].squeeze() for c in ["High", "Low", "Close"])

# Variance du jour : estimateur de Parkinson élargi à la clôture de la veille
plus_haut = np.maximum(high, close.shift(1))
plus_bas = np.minimum(low, close.shift(1))
var_jour = np.log(plus_haut / plus_bas)**2 / (4 * np.log(2))

# Cible : log de la variance annualisée des 21 jours suivants
cible = np.log(252 * var_jour.rolling(21).mean().shift(-21))
```

## Applications pratiques

- **Gestion des risques** : VaR et dimensionnement des positions selon la volatilité prévue
- **Trading de volatilité** : comparer la volatilité prévue à la volatilité implicite (VIX)
- **Pricing d'options** : choix de la volatilité d'entrée d'un pricer

## Pistes d'amélioration

- **Moyenner plusieurs graines** pour chaque réseau, afin de lisser la variance due à l'initialisation
- Ajouter un **test de Diebold-Mariano** pour vérifier que les écarts sont statistiquement significatifs
- Utiliser une **variance réalisée intraday** (rendements à 5 minutes), plus précise que Parkinson
- Tester un **HAR étendu avec le VIX** et un **Transformer** léger
- Étendre l'évaluation à d'autres **horizons** et à d'autres actifs

## Auteur

Nolan Lapeyrade ([@Nolan-lpr](https://github.com/Nolan-lpr))

***

*Dernière mise à jour : Décembre 2026*
