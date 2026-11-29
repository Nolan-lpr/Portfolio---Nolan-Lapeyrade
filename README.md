# Portfolio - Nolan Lapeyrade

Ce portfolio regroupe mes projets de **finance quantitative** et de **machine learning appliqué à la finance**, allant du pricing d'options vanilles en formule fermée jusqu'au pricing Monte Carlo d'un produit structuré (autocall Phoenix), en passant par la prévision de volatilité par deep learning.

Étudiant en double diplôme **École Centrale de Lille** (cycle ingénieur) et **EDHEC Business School** (Programme Grande École), je m'intéresse particulièrement à la structuration et au trading de dérivés.

***

## Objet du repository

Ce repo a pour but de présenter, dans un seul endroit, l'ensemble de mes projets autour :
- du **pricing de produits dérivés** (Black-Scholes, Monte Carlo, options barrières, produits structurés)
- de la **gestion des risques** (Greeks, sensibilités, réduction de variance, biais numériques)
- de la **prévision de volatilité** (modèles économétriques et réseaux de neurones)
- de la **validation rigoureuse du code** (280 tests unitaires, comparaison systématique aux formules fermées)

Chaque dossier correspond à un projet autonome, avec son propre notebook, ses graphiques et un README détaillé.

***

## Arborescence

```
Portfolio---Nolan-Lapeyrade/
├── Derivatives_Pricing/            Librairie de pricing de dérivés (projets 1 à 4)
│   ├── src/                        Les 4 modules Python (code partagé par les notebooks)
│   ├── tests/                      280 tests unitaires (pytest)
│   ├── 1_Black_Scholes_Greeks/     Formule fermée et Greeks analytiques
│   ├── 2_Monte_Carlo/              Monte Carlo, réduction de variance, Greeks par différences finies
│   ├── 3_Options_Barrieres/        Options barrières, biais de monitoring, correction de Broadie-Glasserman-Kou
│   └── 4_Autocall_Phoenix/         Pricing et analyse de risque d'un autocall Phoenix
├── Volatility_Forecasting/         Prévision de la volatilité réalisée du S&P 500 (projet 5)
├── requirements.txt
└── README.md
```

***

## Structure des projets

### Bloc 1 : Derivatives Pricing (projets 1 à 4)

Une **librairie de pricing construite de façon progressive** : chaque module s'appuie sur le précédent, de la formule de Black-Scholes jusqu'à un autocall Phoenix. Chaque étape est validée contre la précédente (formule fermée, parité, cas dégénérés). [Voir le README du bloc](Derivatives_Pricing/README.md)

#### 1. Black-Scholes et Greeks

Pricing **en formule fermée** des calls et puts européens avec dividende continu, et calcul **analytique des cinq Greeks** (Delta, Gamma, Vega, Theta, Rho).
- Fonctions vectorisées NumPy (on peut pricer une grille de spots ou de maturités en un appel)
- Gestion des cas limites (volatilité ou maturité nulle)
- Étude graphique de chaque Greek selon le spot et la maturité

[Voir le projet](Derivatives_Pricing/1_Black_Scholes_Greeks/README.md)

***

#### 2. Monte Carlo et réduction de variance

Pricer **Monte Carlo** d'options européennes sous dynamique de Black-Scholes, comparé à la formule fermée.
- Convergence de l'erreur standard en N^(-1/2) (pente mesurée -0,491)
- **Variables antithétiques** et **variable de contrôle** : facteurs de réduction de variance mesurés et comparés à la théorie 1/(1-ρ²)
- Greeks par **différences finies** avec **tirages communs** (variance du delta divisée par environ 274)
- Vérification de l'**EDP de Black-Scholes** avec les Greeks simulés

[Voir le projet](Derivatives_Pricing/2_Monte_Carlo/README.md)

***

#### 3. Options barrières

Pricing Monte Carlo des **quatre types de barrières** (down/up, in/out) sur trajectoires simulées.
- Référence en formule fermée de **Reiner-Rubinstein (1991)** pour le put down-and-in
- Mise en évidence et mesure du **biais de monitoring discret** (convergence lente en m^(-1/2))
- **Correction de Broadie-Glasserman-Kou** : 12 dates corrigées font mieux que 1000 dates sans correction

[Voir le projet](Derivatives_Pricing/3_Options_Barrieres/README.md)

***

#### 4. Autocall Phoenix

Pricing Monte Carlo d'un **autocall Phoenix** (note 5 ans, 20 dates trimestrielles), un produit structuré actions très répandu auprès des investisseurs.
- Coupons à **mémoire**, protection du capital **européenne ou continue**
- Métriques de distribution : probabilité de rappel par date, durée de vie espérée, probabilité et sévérité de perte
- **Delta et vega** par différences finies avec tirages communs
- **Variable de contrôle** dédiée (put vanille au niveau de la barrière de protection)

Résultat clé : une maturité de 5 ans mais une **durée de vie espérée de 15 mois**, un porteur **short volatilité** (vega de -42) et un **delta qui devient négatif** autour du niveau de rappel.

[Voir le projet](Derivatives_Pricing/4_Autocall_Phoenix/README.md)

***

### Bloc 2 : Volatility Forecasting (projet 5)

#### 5. Prévision de la volatilité réalisée du S&P 500

Projet réalisé en binôme (avec Ilyas) : comparaison de **baselines économétriques** et de **modèles de deep learning** pour prévoir la volatilité réalisée du S&P 500 à un jour.
- Baselines : naïve, régression HAR-RV (Corsi, 2009), GARCH(1,1) réestimé chaque jour
- Deep learning : plusieurs MLP, 1D-CNN, LSTM, GRU (TensorFlow / Keras)
- Split temporel strict (aucune fuite du futur), évaluation en RMSE, MAE et **QLIKE**

Résultat clé : la baseline naïve reste la meilleure en RMSE/MAE, mais **LSTM et GRU dominent nettement sur QLIKE**, la métrique de référence en prévision de volatilité.

[Voir le projet](Volatility_Forecasting/README.md)

***

## Résultats clés en un coup d'œil

| Projet | Résultat marquant |
|---|---|
| Monte Carlo | Réduction de variance mesurée égale à la théorie 1/(1-ρ²) : x5,5 à la monnaie, x149 463 très dans la monnaie |
| Monte Carlo | Les 5 Greeks simulés tombent à moins de 1,3 écart-type de leur valeur analytique |
| Options barrières | Correction BGK : 12 pas corrigés battent 1000 pas bruts (et évitent 4 Go de mémoire) |
| Autocall Phoenix | Prix 101,94 ± 0,03 ; durée de vie espérée 1,26 an ; probabilité de perte 5,7 % pour une perte moyenne de 52,5 % du nominal |
| Volatility Forecasting | LSTM et GRU meilleurs en QLIKE ; GARCH(1,1) réestimé quotidiennement en dernière position |

***

## Stack technique globale

Sur l'ensemble du repo, les technologies principales sont :
- **Python 3.x**
- **Calcul scientifique** : NumPy, SciPy, pandas
- **Tests** : pytest (280 tests sur la librairie de pricing)
- **Économétrie** : arch (GARCH), scikit-learn (régression, normalisation)
- **Deep learning** : TensorFlow / Keras (MLP, 1D-CNN, LSTM, GRU)
- **Visualisation** : matplotlib, seaborn
- **Données de marché** : yfinance

***

## Comment utiliser ce repo

1. Cloner le repo :
   ```bash
   git clone <url-du-repo>
   cd Portfolio---Nolan-Lapeyrade
   ```
2. Créer un environnement et installer les dépendances :
   ```bash
   pip install -r requirements.txt
   ```
3. Lancer les tests de la librairie de pricing :
   ```bash
   cd Derivatives_Pricing
   pytest -v tests/
   ```
4. Pour chaque projet, ouvrir le notebook correspondant (par ex. `notebook_autocall.ipynb` dans `4_Autocall_Phoenix/`, ou `Volatility_Forecasting.ipynb`) et suivre les étapes décrites dans son README dédié.

***

## Contact

GitHub : https://github.com/Nolan-lpr

Mail : *(à compléter)*

LinkedIn : *(à compléter)*
