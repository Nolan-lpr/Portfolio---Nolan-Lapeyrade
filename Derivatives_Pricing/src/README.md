# src - Code de la librairie de pricing

Ce dossier contient les **quatre modules Python** de la librairie. Les notebooks des sous-dossiers `1_` à `4_` les importent directement : le code n'est écrit qu'une seule fois, et les notebooks ne servent qu'à l'analyse et aux graphiques.

Convention commune à toutes les fonctions : `S` spot, `K` strike, `r` taux sans risque, `q` dividende continu, `sigma` volatilité, `T` maturité en années, `kind` = `"call"` ou `"put"`. Les pricers Monte Carlo renvoient toujours le couple **(prix, erreur standard)**.

***

## `black_scholes.py` - Formule fermée et Greeks analytiques

| Fonction | Rôle |
|---|---|
| `price(S, K, r, q, sigma, T, kind)` | Prix Black-Scholes d'un call ou d'un put européen |
| `delta`, `gamma`, `vega`, `theta`, `rho` | Greeks analytiques (theta par jour calendaire, vega par unité de volatilité) |
| `verif_parite_call_put(...)` | Contrôle de la parité call-put |

Fonctions **vectorisées** (broadcasting NumPy) et robustes aux cas limites (σ√T = 0 : on renvoie le payoff actualisé).

## `Monte_Carlo.py` - Monte Carlo sur la valeur terminale

| Fonction | Rôle |
|---|---|
| `simuler_terminal(...)` | Tire S_T en un seul pas (solution exacte du mouvement brownien géométrique), option antithétique |
| `prix_mc(...)` | Prix Monte Carlo et erreur standard |
| `etude_convergence(...)` | Prix et erreurs pour plusieurs tailles d'échantillon, comparés à Black-Scholes |
| `prix_mc_antithetique(...)` | Réduction de variance par variables antithétiques (Z et -Z) |
| `prix_mc_variable_controle(...)` | Réduction de variance avec S_T comme variable de contrôle (E[S_T] connue) |
| `delta_mc`, `gamma_mc`, `vega_mc`, `rho_mc`, `theta_mc` | Greeks par différences finies centrées, avec tirages communs |

## `barriere.py` - Options barrières sur trajectoires

| Fonction | Rôle |
|---|---|
| `simuler_chemins(...)` | Matrice de trajectoires [n_sims x (n_pas + 1)] |
| `prix_barriere_mc(...)` | Prix des 4 barrières : down-and-in, down-and-out, up-and-in, up-and-out |
| `prix_barriere_ferme(...)` | Formule de Reiner-Rubinstein (1991) pour le put down-and-in (et down-and-out par parité), cas B ≤ K |
| `etude_biais_monitoring(...)` | Biais discret moins continu selon le nombre de dates d'observation |
| `correction_broadie(...)` | Barrière corrigée de Broadie-Glasserman-Kou : B·exp(±0,5826·σ·√(T/m)) |

## `autocall.py` - Autocall Phoenix

| Fonction | Rôle |
|---|---|
| `dates_observation(T, n_obs)` | Calendrier des dates d'observation |
| `prix_autocall_mc(...)` | Prix et métriques : probabilité de rappel par date, survie, durée de vie, probabilité et sévérité de perte |
| `delta_autocall(...)` | Delta par différences finies avec tirages communs, spot courant séparé du niveau de référence `S_ref` |
| `vega_autocall(...)` | Vega par différences finies avec tirages communs |
| `prix_autocall_mc_controle(...)` | Prix avec variable de contrôle (put vanille au niveau de la barrière de protection) |

Le pricer travaille entièrement sur des **masques booléens** (trajectoire encore vivante, coupon payé, rappel déclenché) : aucune boucle sur les trajectoires, seulement sur les 20 dates d'observation.

***

## Exemple rapide

```python
import black_scholes as bs
import Monte_Carlo as mc
import autocall as ac

print(bs.price(100, 100, 0.03, 0.01, 0.20, 1.0, "call"))           # 8.8273
print(mc.prix_mc(100, 100, 0.03, 0.01, 0.20, 1.0, seed=42))         # (8.805, 0.043)

res = ac.prix_autocall_mc(100, 0.03, 0.01, 0.20, 5.0, n_obs=20, coupon=0.02,
                          n_sims=200_000, seed=0)
print(res["prix"], res["duree_vie_moyenne"], res["proba_perte"])    # 101.94, 1.26, 0.057
```
