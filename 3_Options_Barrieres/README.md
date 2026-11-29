# Options barrières - Biais de monitoring et correction de Broadie-Glasserman-Kou

## Description

Troisième projet de la série : pricing Monte Carlo des **options barrières**, les premières options **dépendantes du chemin** du projet. Le simulateur ne tire plus seulement $S_T$ mais **toute la trajectoire**, ce qui fait apparaître un nouveau type d'erreur : le **biais de monitoring discret**. Ce projet le mesure, explique pourquoi il est si lent à disparaître, et le corrige.

C'est aussi la brique directement réutilisée par l'autocall, dont la protection du capital est un **put down-and-in vendu**.

## Objectif

- Pricer les **quatre types de barrières** (down-and-in, down-and-out, up-and-in, up-and-out)
- Valider le pricer contre la **formule fermée de Reiner-Rubinstein** (1991)
- Mesurer le **biais de monitoring discret** et sa vitesse de convergence
- Implémenter la **correction de Broadie-Glasserman-Kou** et quantifier son gain

## Contexte théorique

### Les options barrières

Une option barrière est une option vanille qui **s'active** (knock-in) ou **disparaît** (knock-out) si le sous-jacent touche un niveau B pendant sa vie.

| Type | Condition | Exemple d'usage |
|---|---|---|
| Down-and-in | s'active si le minimum passe sous B | protection d'un autocall (put vendu) |
| Down-and-out | disparaît si le minimum passe sous B | |
| Up-and-in | s'active si le maximum dépasse B | |
| Up-and-out | disparaît si le maximum dépasse B | |

Pour un même strike, on a la **parité in-out** : in + out = vanille.

### Le biais de monitoring discret

Le contrat est observé **en continu**, mais une simulation n'observe la trajectoire qu'à $m$ dates. Une trajectoire peut franchir la barrière entre deux dates et revenir sans être vue : les franchissements sont **manqués, jamais inventés**. L'erreur est donc toujours dans le même sens :
- les knock-in sont **sous-évaluées**,
- les knock-out sont **sur-évaluées**.

C'est un **biais**, pas du bruit : augmenter le nombre de trajectoires resserre l'intervalle de confiance autour d'une **mauvaise valeur**.

### La correction de Broadie-Glasserman-Kou

Pour reproduire le prix continu avec $m$ dates discrètes, on rapproche la barrière du spot :

$$B_{corrigée} = B \cdot \exp\left(\pm\, \beta\, \sigma \sqrt{T/m}\right), \qquad \beta = -\frac{\zeta(1/2)}{\sqrt{2\pi}} \approx 0{,}5826$$

(signe + pour une barrière basse, - pour une barrière haute).

## Méthodologie

1. **Simulation des trajectoires** : matrice de taille $n_{sims} \times (m+1)$, construite par somme cumulée des incréments log-normaux (aucune boucle Python).
2. **Détection du franchissement** : minimum (ou maximum) de chaque trajectoire comparé à B.
3. **Référence continue** : formule de Reiner-Rubinstein pour le put down-and-in (et down-and-out par parité), cas B ≤ K.
4. **Étude du biais** : prix discret moins prix continu, pour 4 à 1000 dates d'observation, puis ajustement log-log de la pente.
5. **Correction** : même étude avec la barrière corrigée.

## Résultats

Put down-and-in, S = K = 100, B = 80, r = 3 %, q = 1 %, σ = 20 %, T = 1 an. Prix continu de référence (Reiner-Rubinstein) : 5,046.

### 1. Trajectoires et parité in-out

Sur 30 trajectoires simulées, 7 franchissent la barrière (en rouge). La somme down-and-in + down-and-out retrouve exactement le put vanille, quel que soit le niveau de barrière.

<p align="center">
  <img src="images/trajectoires.png" width="52%">
  <img src="images/parite_in_out.png" width="40%">
</p>

### 2. Un biais qui converge lentement

Le biais décroît en $m^{-1/2}$ (pente mesurée **-0,458** sur 200 000 trajectoires, pour une pente théorique de -0,5) : il faut **100 fois plus de dates pour diviser le biais par 10**.

À 252 pas, soit une observation par jour de bourse sur un an, le biais vaut encore environ **-0,20 pour un prix de 5,05, soit près de 4 %** : la convention « un pas par jour de bourse » ne suffit pas.

<p align="center"><img src="images/convergence_biais.png" width="55%"></p>

### 3. La correction de Broadie-Glasserman-Kou

Avec la barrière corrigée, **12 dates d'observation font déjà mieux que 1000 dates sans correction** (biais de +0,06 contre -0,10). La correction dépasse légèrement la cible en dessous d'une douzaine de dates, là où son hypothèse asymptotique (pas de temps petit) n'est plus valable.

<p align="center"><img src="images/correction_broadie.png" width="55%"></p>

### 4. Pourquoi c'est important en pratique

Une matrice de trajectoires coûte $8 \cdot n_{sims} \cdot (m+1)$ octets : 100 000 trajectoires sur 5000 pas représentent **4 Go**. Atteindre par la force brute la précision que la correction donne avec 12 pas n'est tout simplement pas faisable en mémoire.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `barriere.py` | Simulation des trajectoires, pricer des 4 barrières, formule de Reiner-Rubinstein, étude du biais, correction de Broadie-Glasserman-Kou |
| `test_barriere.py` | 38 tests unitaires (pytest) |
| `notebook_barriere.ipynb` | Trajectoires, parité in-out, biais de monitoring, effet de la correction |
| `images/` | Graphiques extraits du notebook |

Ce dossier s'appuie sur `black_scholes.py` et `Monte_Carlo.py` (dossiers 1 et 2) : les imports vers les dossiers précédents sont gérés automatiquement, il suffit de cloner le repo en entier.

## Validation

**38 tests unitaires**, tous au vert. Les tests ont été conçus avec l'aide de l'IA, puis débogués et étendus à la main.

- La colonne terminale des trajectoires a **la même loi** que `Monte_Carlo.py`, quel que soit le nombre de pas
- **Parité in-out** (in + out = vanille) avec tirages communs
- Comparaison à la **formule fermée** de Reiner-Rubinstein
- **Cas dégénérés** : barrière inatteignable, ou franchie dès le départ
- Biais **négatif pour un knock-in, positif pour un knock-out**, décroissant en m^(-1/2), et réduit par la correction

## Technologies utilisées

- **Python 3.x**
- **NumPy** : simulation vectorisée des trajectoires
- **SciPy** : loi normale pour la formule de Reiner-Rubinstein
- **pytest** : tests unitaires
- **pandas, matplotlib** : analyse et graphiques

## Utilisation

```bash
# Depuis ce dossier
pytest -v test_barriere.py        # lancer les tests
jupyter notebook notebook_barriere.ipynb   # ouvrir le notebook
```

### Exemple de code

```python
import barriere as br

S, K, r, q, sigma, T, B = 100, 100, 0.03, 0.01, 0.20, 1.0, 80

# Référence continue (Reiner-Rubinstein)
prix_continu = br.prix_barriere_ferme(S, K, r, q, sigma, T, B, "down-and-in", "put")

# Monte Carlo avec 12 dates d'observation, sans puis avec correction
brut, _ = br.prix_barriere_mc(S, K, r, q, sigma, T, B, "down-and-in", "put", n_pas=12, seed=0)
B_corr = br.correction_broadie(B, sigma, T, n_pas=12, sens="down")
corrige, _ = br.prix_barriere_mc(S, K, r, q, sigma, T, B_corr, "down-and-in", "put", n_pas=12, seed=0)

print(f"continu : {prix_continu:.3f} | brut : {brut:.3f} | corrigé : {corrige:.3f}")
```

## Limites

- **Correction asymptotique** : valable pour des pas petits et un spot éloigné de la barrière. Elle se dégrade quand le spot est proche de B, précisément le régime où un autocall devient intéressant.
- **Contrainte mémoire** : seule la valeur du minimum courant compte pour une barrière, la trajectoire complète n'a donc pas besoin d'être stockée. L'implémentation actuelle ne l'exploite pas encore.
- **Formule fermée limitée** au put down-and-in (et down-and-out par parité) avec B ≤ K.

## Applications pratiques

- **Produits structurés** : beaucoup intègrent une barrière (autocalls, reverse convertibles)
- **Contrôle de modèle** : savoir distinguer un biais numérique d'un écart de modèle
- **Arbitrage précision / ressources** : la correction remplace des milliers de pas de simulation

***

*Dernière mise à jour : Novembre 2026*
