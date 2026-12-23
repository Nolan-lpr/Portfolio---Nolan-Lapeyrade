# Faire confiance, ou parier contre ?

## Prédiction des performances d'allocations d'actifs

### 1. Contexte

Dans le monde du trading systématique, les allocations d'actifs sont omniprésentes, mais la qualité des signaux fait toute la différence.

Chaque jour, les traders sont confrontés à de nombreuses allocations candidates : des constructions de portefeuille fondées sur des signaux prédictifs récents, des flux de liquidité ou des schémas historiques.

Certaines de ces allocations de portefeuille seront profitables lors de la prochaine session de trading. D'autres sous-performeront, voire seront perdantes de manière suffisamment consistante pour qu'il soit plus profitable de parier contre elles.

Ce challenge se concentre donc autour d'une question simple mais cruciale :

**Pouvez-vous prédire si une allocation d'actifs donnée mérite d'être suivie, ou si, à l'inverse, il vaut mieux parier contre ?**

---

### 2. Qu'est-ce qu'une allocation d'actifs ?

Une allocation d'actifs peut être définie comme une méthode systématique de construction de portefeuille utilisant des signaux ou des règles prédéfinies.

Dans ce challenge, chaque allocation est définie par un vecteur de poids, positifs ou négatifs, déterminés chaque jour et conservés pendant toute une session de trading.

D'un jour à l'autre, une allocation peut rééquilibrer ses poids selon une certaine proportion, appelée **turnover**, en fonction des règles utilisées pour les calculer.

Les performances journalières d'une allocation d'actifs représentent les performances agrégées des positions pondérées et rééquilibrées chaque jour.

---

### 3. Définition mathématique

Pour un jour `t`, une allocation `S`, et `M` actifs dans un univers de trading, soient :

- Les poids de l'allocation `S` au jour `t` :
    

$$  
\mathbf{w}_{S,t} = (w_{S,t,1}, w_{S,t,2}, \ldots, w_{S,t,M})  
$$

- Le rendement de l'actif `i` entre les jours `t` et `t+1` :
    

$$  
r_{i,t+1}  
$$

Le **rendement réalisé** d'une allocation `S` au jour `t+1` est donné par :

$$  
r_{S,t+1} = \sum_{i=1}^{M} w_{S,t,i} \times r_{i,t+1}  
$$

---

### 4. Objectif du challenge

Chaque ligne du dataset représente **une journée et une allocation d'actifs**, matérialisée par son portefeuille de poids construit et rééquilibré ce jour-là.

Pour chaque ligne, les données représentent **le comportement historique de l'allocation correspondante sur les 20 jours précédents** :

- Ses performances historiques journalières.
    
- Son comportement en liquidité, résumé en « volumes pondérés ».
    
- Son turnover médian.
    

L'objectif est d'utiliser cette empreinte historique pour prédire le **signe du rendement futur** de cette allocation d'actifs.

Deux décisions sont alors possibles :

- **Si le modèle prédit une performance positive :** faire confiance à l'allocation et conserver ses poids pour la prochaine session.
    
- **Si le modèle prédit une performance négative :** parier contre l'allocation et jouer l'inverse de ses poids.
    

---

### 5. Métrique d'évaluation

La métrique choisie est l'**Accuracy**, qui mesure la capacité d'un modèle à prédire correctement la direction (signe) de la performance future d'une allocation.

Pour chaque ligne `i`, indexée par un timestamp `t` et une allocation `S`, une prédiction du **signe du rendement futur** `r_i` est attendue :

- `1` si la prédiction est positive.
    
- `0` si la prédiction est négative ou nulle.
    

Seule la capacité à prédire le **signe** est évaluée, et non la magnitude du rendement.

La formule de l'Accuracy est :

$$  
\mathrm{Accuracy} = \frac{1}{N} \sum_{i=1}^{N} \mathbb{1}\left[\mathrm{sign}(\hat{r}_i) = \mathrm{sign}(r_i)\right]  
$$

Elle peut également être exprimée sous la forme :

$$  
\mathrm{Accuracy} = \frac{1}{T \times M} \sum_{t=1}^{T} \sum_{S=1}^{M} \mathbb{1}\left[\mathrm{sign}(\hat{r}_{S,t+1}) = \mathrm{sign}(r_{S,t+1})\right]  
$$

Avec :

- `N` : le nombre de lignes du dataset.
    
- `T` : le nombre de timestamps.
    
- `M` : le nombre d'allocations.
    
- `sign(x) = 1` si `x > 0`, sinon `0`.
    
- `1[A]` : la fonction indicatrice, qui vaut 1 si la condition `A` est vraie et 0 sinon.
    
- `r_i = r_{S,t+1}` : le véritable rendement futur de l'allocation `S` au jour `t`.
    
- `r_hat_i = r_hat_{S,t+1}` : le rendement futur prédit par le modèle pour cette allocation.
    

---

### 6. Description des données

Le dataset est organisé sous forme de série temporelle avec un multi-index :

`(date, allocation)`

Chaque ligne contient :

- L'historique des performances sur les 20 derniers jours d'une allocation.
    
- Le comportement de liquidité des 20 derniers jours de cette même allocation.
    
- Son turnover médian sur les 20 derniers jours.
    
- Un groupe d'appartenance anonymisé.
    
- Son rendement futur : la performance de l'allocation sur la prochaine session.
    

Les véritables performances futures sont fournies pour les données d'entraînement. En revanche, l'évaluation sur le jeu de test porte uniquement sur la capacité à prédire leur signe.

#### 6.1. Description des colonnes

|Colonne|Description|
|---|---|
|`TS`|Timestamp du snapshot. Les dates ont été anonymisées : il n'y a aucune garantie de continuité, même si les labels sont `DATE_0001`, `DATE_0002`, `DATE_0003`, etc.|
|`ALLOCATION`|Nom de l'allocation. `ALLOCATION_01` désigne la même allocation à travers les différentes dates.|
|`RET_{i}`|Rendement de l'allocation au dernier jour `i`, avec `i` allant de 1 à 20.|
|`SIGNED_VOLUME_{i}`|Volume signé de l'allocation au dernier jour `i`, avec `i` allant de 1 à 20.|
|`MEDIAN_DAILY_TURNOVER`|Turnover médian de l'allocation.|
|`GROUP`|Groupe anonymisé auquel appartient l'allocation.|
|`TARGET`|Rendement futur de l'allocation, correspondant à la prochaine session de trading.|

---

### 7. Détails sur les volumes, les poids et le turnover

#### 7.1. Normalisation des poids

Chaque jour `t`, chaque allocation `S` respecte la propriété suivante dans un univers de `M` instruments de trading :

$$  
\forall t,\ \forall S,\quad \sum_{i=1}^{M} |w_{S,i,t}| = 1  
$$

La somme des valeurs absolues des poids est donc toujours égale à 1.

#### 7.2. Volume signé (`SIGNED_VOLUME`)

Le **volume signé** d'une allocation `S` au jour `t` est donné par :

$$  
V_{S,t} = \sum_{i=1}^{M} w_{S,i,t} \times V_{i,t}  
$$

Où :

- `w_{S,i,t}` représente le poids de l'instrument `i` dans l'allocation `S` au jour `t`.
    
- `V_{i,t}` représente le volume total échangé sur le marché de l'instrument `i` lors de la session de trading au timestamp `t`.
    

Pour homogénéiser les données, les volumes signés `V_{S,t}` ont été **rescalés de manière roulante** afin d'assurer leur comparabilité entre différents styles d'allocations.

#### 7.3. Turnover médian (`MEDIAN_DAILY_TURNOVER`)

Le turnover d'une allocation `S` au jour `t` est défini par :

$$  
TO_{S,t} = \sum_{i=1}^{M} \left|w_{S,i,t} - w_{S,i,t-1}\right|  
$$

Le **turnover médian journalier** (`MEDIAN_DAILY_TURNOVER`) correspond à la médiane des turnovers observés sur les 20 derniers jours :

$$  
MDT_{S,t} = \mathrm{median}\left(TO_{S,t}, TO_{S,t-1}, \ldots, TO_{S,t-20}\right)  
$$

---

### 8. Fichiers disponibles

Tous les fichiers sont indexés par un identifiant unique `ROW_ID`, faisant référence à un unique tuple `(date, allocation)`. Cet identifiant permet de faire correspondre les données de `X_train` avec les labels de `y_train`.

Les fichiers fournis sont les suivants :

|Fichier|Description|
|---|---|
|`X_train.csv`|Données d'entraînement (features).|
|`y_train.csv`|Targets d'entraînement.|
|`X_test.csv`|Données de test (features).|
|`sample_submission.csv`|Exemple de soumission aléatoire, au format attendu.|
|`benchmark_submission.ipynb`|Notebook benchmark permettant de générer une soumission de référence pour le leaderboard.|

#### Taille des datasets

|Dataset|Nombre d'observations|
|---|---|
|Train|527 073|
|Test|31 870|

---

### 9. Description du benchmark

Un notebook benchmark est fourni dans la section _Data_ afin de générer la soumission de référence visible sur le leaderboard.

Ce notebook permet également de comprendre comment générer un fichier de soumission respectant le format attendu.

Il contient plusieurs parties :

#### 9.1. Feature engineering

Construction de features additionnelles représentant :

- La moyenne journalière des performances passées des allocations à différents horizons.
    
- La moyenne journalière des performances passées de l'ensemble des allocations à différents horizons.
    
- La volatilité passée des allocations sur les 20 derniers jours.
    
- La moyenne des volatilités passées des allocations sur les 20 derniers jours.
    

#### 9.2. Modélisation

Deux modèles sont ensuite entraînés sur l'ensemble des features (features de base et features additionnelles) :

- **Ridge Regression** : un modèle Ridge calibré sur toutes les features.
    
- **LightGBM** : un modèle LightGBM calibré sur toutes les features, avec une section de cross-validation dont les prédictions sont utilisées pour générer la soumission benchmark.
    

#### 9.3. Résultat de référence

Le score public obtenu par le modèle LightGBM sur le leaderboard est de :

$$  
\mathrm{Accuracy} = 0.5079  
$$

Ce score constitue le benchmark à dépasser pour améliorer les performances du modèle.