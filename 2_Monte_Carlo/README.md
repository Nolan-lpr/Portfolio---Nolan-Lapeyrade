# Monte Carlo - Pricing, réduction de variance et Greeks simulés

## Description

Deuxième projet de la série : pricer **Monte Carlo** d'options européennes sous dynamique de Black-Scholes. Comme la formule fermée est connue (dossier 1), ce cadre permet de **mesurer précisément** la qualité de l'estimateur : vitesse de convergence, efficacité des techniques de réduction de variance, précision des Greeks par différences finies.

C'est la brique indispensable pour la suite : ni l'autocall ni les barrières n'ont de formule fermée exploitable, il faudra donc les simuler.

## Objectif

- Construire un pricer Monte Carlo **vectorisé**, qui renvoie toujours le prix **et son erreur standard**
- Vérifier empiriquement la convergence en $N^{-1/2}$
- Comparer deux techniques de **réduction de variance** à leur efficacité théorique
- Calculer les cinq Greeks par **différences finies** et montrer pourquoi les **tirages communs** sont indispensables

## Contexte théorique

Le prix d'une option est l'espérance actualisée de son payoff sous la probabilité risque-neutre :

$$V_0 = e^{-rT}\, \mathbb{E}^{\mathbb{Q}}[\text{Payoff}(S_T)]$$

Pour une option européenne, le mouvement brownien géométrique a une **solution exacte**, on simule donc $S_T$ en un seul pas, sans biais de discrétisation :

$$S_T = S_0 \exp\left( (r - q - \tfrac{\sigma^2}{2})T + \sigma\sqrt{T}\, Z \right), \qquad Z \sim \mathcal{N}(0,1)$$

L'estimateur est la moyenne empirique des payoffs actualisés, et son erreur standard vaut $\hat{\sigma}/\sqrt{N}$.

## Méthodologie

### Réduction de variance

**Variables antithétiques** : on simule $Z$ et $-Z$ et on moyenne les deux payoffs. Efficace quand le payoff est presque linéaire en $Z$.

**Variable de contrôle** : on utilise $S_T$, dont l'espérance est connue exactement ($S e^{(r-q)T}$), pour corriger l'estimateur :

$$\hat{V}_{VC} = \overline{\text{Payoff}} - \beta\,(\overline{S_T} - S e^{(r-q)T}), \qquad \beta = \frac{\text{Cov}(\text{Payoff}, S_T)}{\text{Var}(S_T)}$$

Le facteur de réduction de variance attendu est $1/(1-\rho^2)$, où $\rho$ est la corrélation entre le payoff et $S_T$.

### Greeks par différences finies

Chaque Greek est estimé par une différence finie centrée, par exemple pour le delta :

$$\Delta \approx \frac{V(S+h) - V(S-h)}{2h}$$

Les deux prix sont calculés avec **les mêmes tirages aléatoires** (tirages communs), pour que le bruit statistique s'annule dans la différence.

## Résultats

Call européen, S = K = 100, r = 3 %, q = 1 %, σ = 20 %, T = 1 an, 100 000 trajectoires. Prix Black-Scholes de référence : 8,8273.

### 1. Convergence de l'erreur standard

Sur un ajustement log-log de $10^3$ à $10^6$ trajectoires, la pente mesurée est de **-0,491**, pour une valeur théorique de -0,5.

<p align="center"><img src="images/convergence_erreur_standard.png" width="55%"></p>

### 2. Réduction de variance

Les deux méthodes sont **sans biais**. Leur efficacité dépend entièrement de la corrélation entre le payoff et la variable de contrôle $S_T$ :

| Strike | Corrélation ρ | Facteur antithétique | Facteur variable de contrôle | Théorie 1/(1-ρ²) |
|---|---|---|---|---|
| 50 (très dans la monnaie) | 0,999997 | 24,9 | 149 463 | 149 463 |
| 100 (à la monnaie) | 0,9046 | 1,71 | 5,50 | 5,50 |
| 150 (très en dehors de la monnaie) | 0,3651 | 0,99 | 1,15 | 1,15 |

- Le facteur mesuré pour la variable de contrôle **coïncide avec la théorie**, ce qui est attendu puisque le β optimal est estimé sur les mêmes tirages.
- Les variables antithétiques passent **sous 1** en dehors de la monnaie : sur un payoff très tronqué, elles dégradent l'estimateur au lieu de l'améliorer.

### 3. Greeks Monte Carlo contre Black-Scholes

| Greek | Monte Carlo | Erreur standard | Black-Scholes | Écart (en erreurs standard) |
|---|---|---|---|---|
| Delta | 0,5719 | 0,0018 | 0,5735 | 0,86 |
| Gamma | 0,0189 | 0,0003 | 0,0194 | 1,27 |
| Vega | 38,97 | 0,23 | 38,72 | 1,07 |
| Rho | 48,36 | 0,15 | 48,52 | 1,06 |
| Theta | -0,0130 | 0,0001 | -0,0130 | 0,26 |

Les cinq Greeks tombent à **moins de 1,3 erreur standard** de leur valeur analytique.

### 4. Les tirages communs sont indispensables

Réutiliser les mêmes tirages pour les deux prix de la différence finie divise l'erreur standard du delta par environ **16,6**, soit une variance divisée par environ **274**. Sans tirages communs, **réduire le pas h dégrade l'estimation** au lieu de l'améliorer, car le bruit est divisé par un h de plus en plus petit.

<p align="center"><img src="images/delta_tirages_communs.png" width="55%"></p>

### 5. Vérification de l'EDP de Black-Scholes

Avec les Greeks simulés, la relation

$$\Theta + (r-q)\,S\,\Delta + \tfrac{1}{2}\sigma^2 S^2 \Gamma = r V$$

est vérifiée à **0,15 erreur standard** près (moyenne sur 20 graines). Le résidu vient surtout du gamma, dont l'erreur est amplifiée par le facteur $\sigma^2 S^2 / 2 = 200$ dans l'équation.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `Monte_Carlo.py` | Simulation de S_T, pricer Monte Carlo, variables antithétiques, variable de contrôle, Greeks par différences finies |
| `test_monte_carlo.py` | 63 tests unitaires (pytest) |
| `notebook_monte_carlo.ipynb` | Convergence, réduction de variance, tirages communs, vérification de l'EDP |
| `images/` | Graphiques extraits du notebook |

Ce dossier s'appuie sur `black_scholes.py` (dossier 1) : les imports vers les dossiers précédents sont gérés automatiquement, il suffit de cloner le repo en entier.

## Validation

**63 tests unitaires**, tous au vert. Les tests ont été conçus avec l'aide de l'IA, puis débogués et étendus à la main.

- Prix Monte Carlo comparé à **Black-Scholes** avec une tolérance en nombre d'erreurs standard
- **Identité de martingale** : E[S_T] = S·e^((r-q)T), et loi log-normale de S_T (variance, log-rendements gaussiens)
- Décroissance de l'erreur en **N^(-1/2)** (pente log-log proche de -0,5)
- Les méthodes de réduction de variance sont **sans biais**, réduisent effectivement la variance et donnent le même prix

## Technologies utilisées

- **Python 3.x**
- **NumPy** : génération de nombres aléatoires (`default_rng`) et calcul vectorisé
- **pytest** : tests unitaires
- **pandas** : tableaux de résultats
- **matplotlib** : graphiques de convergence

## Utilisation

```bash
# Depuis ce dossier
pytest -v test_monte_carlo.py        # lancer les tests
jupyter notebook notebook_monte_carlo.ipynb   # ouvrir le notebook
```

### Exemple de code

```python
import Monte_Carlo as mc
import black_scholes as bs

params = (100, 100, 0.03, 0.01, 0.20, 1.0)   # S, K, r, q, sigma, T

prix, err = mc.prix_mc(*params, kind="call", n_sims=100_000, seed=42)
prix_vc, err_vc = mc.prix_mc_variable_controle(*params, kind="call", seed=42)
print(f"MC simple : {prix:.4f} +/- {err:.4f}")
print(f"MC contrôle : {prix_vc:.4f} +/- {err_vc:.4f}")
print(f"Black-Scholes : {bs.price(*params):.4f}")

# Delta par différences finies, tirages communs
delta, err_delta = mc.delta_mc(*params, h=1.0, seed=0)
```

## Limites

- **Erreur statistique, pas d'erreur de modèle** : le prix est une estimation dont l'erreur standard décroît en $N^{-1/2}$.
- **Valeur terminale uniquement** : le simulateur ne renvoie que $S_T$. Une barrière ou un autocall ont besoin de toute la trajectoire, c'est la première extension du dossier suivant.
- **Volatilité constante obligatoire** : tirer $S_T$ en un seul pas n'est exact que parce que le mouvement brownien géométrique a une solution fermée. Un modèle à volatilité locale ou stochastique imposera de discrétiser la trajectoire, et donc d'ajouter un biais de discrétisation.

## Applications pratiques

- **Pricing de produits sans formule fermée** (exotiques, produits structurés)
- **Calcul de sensibilités** pour la couverture quand les Greeks analytiques n'existent pas
- **Arbitrage précision / temps de calcul** grâce à la réduction de variance

***

*Dernière mise à jour : Novembre 2026*
