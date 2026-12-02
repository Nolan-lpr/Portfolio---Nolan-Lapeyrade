# Fashion MNIST Classification - Deep Learning avec PyTorch

##  Description

Projet de Machine Learning implémentant un réseau de neurones profond (Deep Neural Network) pour la classification d'images de vêtements issues du dataset Fashion MNIST de Zalando. Ce projet démontre l'utilisation de PyTorch pour résoudre un problème de classification multi-classes sur des images en niveaux de gris, avec une boucle d'entraînement écrite à la main, de la régularisation par Dropout et un mécanisme d'early stopping.

## Objectif

Développer un classificateur capable de reconnaître automatiquement 10 catégories différentes de vêtements et accessoires à partir d'images 28×28 pixels. Le projet illustre les étapes complètes d'un pipeline de Deep Learning en PyTorch : chargement des données, construction du modèle, écriture des boucles d'entraînement et d'évaluation, early stopping et évaluation finale sur le jeu de test.

## Dataset : Fashion MNIST

**Fashion MNIST** est un dataset de référence pour le Machine Learning, alternative moderne au MNIST classique. Il est téléchargé directement via `torchvision.datasets`.

### Caractéristiques
- **Images** : 70,000 images en niveaux de gris (28×28 pixels)
- **Entraînement** : 60,000 images
- **Test** : 10,000 images
- **Classes** : 10 catégories de vêtements

### Classes de vêtements
0. T-shirt/top
1. Trouser (Pantalon)
2. Pullover
3. Dress (Robe)
4. Coat (Manteau)
5. Sandal (Sandale)
6. Shirt (Chemise)
7. Sneaker (Basket)
8. Bag (Sac)
9. Ankle boot (Bottine)

## Architecture du modèle

### Réseau de neurones fully-connected avec Dropout

Le modèle est défini comme une sous-classe de `nn.Module` :

```python
class NeuralNetwork(nn.Module):
    def __init__(self):
        super().__init__()
        self.flatten = nn.Flatten()                  # Aplatissement 28×28 → 784
        self.linear_relu_stack = nn.Sequential(
            nn.Linear(28*28, 512),                   # Couche cachée 1 : 512 neurones
            nn.ReLU(),
            nn.Dropout(0.2),                         # Désactive 20% des neurones à l'entraînement
            nn.Linear(512, 512),                     # Couche cachée 2 : 512 neurones
            nn.ReLU(),
            nn.Dropout(0.2),
            nn.Linear(512, 10),                      # Couche de sortie : 10 logits
        )

    def forward(self, x):
        x = self.flatten(x)
        logits = self.linear_relu_stack(x)
        return logits
```

### Détail des couches

1. **Flatten** : Transforme les images 2D (1×28×28) en vecteurs 1D de 784 éléments
2. **Linear(512) + ReLU + Dropout(0.2)** : Première couche cachée avec 401,920 paramètres
3. **Linear(512) + ReLU + Dropout(0.2)** : Deuxième couche cachée avec 262,656 paramètres
4. **Linear(10)** : Couche de sortie produisant 10 logits (un par classe) avec 5,130 paramètres

**Total** : 669,706 paramètres entraînables (2.55 MB)

### Fonctions d'activation et régularisation
- **ReLU** (Rectified Linear Unit) : Pour les couches cachées, introduit la non-linéarité
- **Dropout (p=0.2)** : Désactive aléatoirement 20% des neurones pendant l'entraînement pour limiter l'overfitting
- **Pas de Softmax en sortie** : Le modèle renvoie des logits bruts, la fonction `nn.CrossEntropyLoss` applique elle-même le log-softmax

## Prétraitement des données

### Normalisation
Les images sont converties en tenseurs `float32` et les valeurs des pixels (0-255) sont ramenées dans l'intervalle [0, 1] via les transforms v2 de torchvision :

```python
transform = v2.Compose([v2.ToImage(), v2.ToDtype(torch.float32, scale=True)])

training_data = datasets.FashionMNIST(root="data", train=True, download=True, transform=transform)
test_data = datasets.FashionMNIST(root="data", train=False, download=True, transform=transform)
```

### Split des données
- **Entraînement** : 55,000 images (mélangées à chaque epoch)
- **Validation** : 5,000 images
- **Test** : 10,000 images

Le découpage est fait avec `random_split` et une graine fixée (42) pour qu'il soit reproductible :

```python
train_set, valid_set = random_split(training_data, [55000, 5000],
                                    generator=torch.Generator().manual_seed(42))

train_dataloader = DataLoader(train_set, batch_size=64, shuffle=True)
valid_dataloader = DataLoader(valid_set, batch_size=64)
test_dataloader = DataLoader(test_data, batch_size=64)
```

## Compilation et entraînement

### Accélérateur matériel

Le notebook utilise automatiquement le meilleur accélérateur disponible :

```python
device = ("cuda" if torch.cuda.is_available()
          else "mps" if torch.backends.mps.is_available()
          else "cpu")
```

### Hyperparamètres

```python
learning_rate = 1e-3   # Valeur recommandée par la documentation d'Adam
batch_size = 64        # Taille des mini-batchs
epochs = 30            # Nombre maximal d'epochs
patience = 5           # Patience de l'early stopping

loss_fn = nn.CrossEntropyLoss()                                      # Fonction de perte
optimizer = torch.optim.Adam(model.parameters(), lr=learning_rate)   # Optimiseur Adam
```

**Loss** : Cross Entropy (labels entiers, pas one-hot)
**Optimizer** : Adam
**Métrique** : Accuracy (précision de classification)

### Entraînement

Deux fonctions structurent le pipeline :
- **`train_loop`** : Entraîne le modèle sur une epoch (forward, backward, mise à jour des poids) et renvoie la loss et l'accuracy moyennes
- **`test_loop`** : Évalue le modèle en mode `eval()` sans calcul de gradient, sur la validation ou le test

La boucle principale enregistre l'historique et applique l'early stopping sur la loss de validation :

```python
for epoch in range(1, epochs + 1):
    loss, acc = train_loop(train_dataloader, model, loss_fn, optimizer)
    val_loss, val_acc = test_loop(valid_dataloader, model, loss_fn)

    # Early stopping
    if val_loss < best_val_loss:
        best_val_loss = val_loss
        best_epoch = epoch
        best_state = copy.deepcopy(model.state_dict())   # Sauvegarde des meilleurs poids
        epochs_without_improvement = 0
    else:
        epochs_without_improvement += 1
        if epochs_without_improvement >= patience:
            break

model.load_state_dict(best_state)   # On recharge les poids de la meilleure epoch
```

## Résultats

Le projet génère :
- **Logs d'entraînement** : Loss par batch et métriques (loss, accuracy, val_loss, val_accuracy) à chaque epoch
- **Courbes d'apprentissage** : Évolution de la loss et de l'accuracy sur les sets d'entraînement et validation, avec la meilleure epoch repérée par une ligne verticale
- **Évaluation finale** : Loss et accuracy sur le jeu de test avec les poids de la meilleure epoch

### Performances obtenues
- **Early stopping** : Déclenché à l'epoch 18, meilleur modèle à l'epoch 13
- **Accuracy entraînement** (epoch 13) : 90.7%
- **Accuracy validation** (epoch 13) : 88.8% (val_loss = 0.3150)
- **Accuracy test** : 89.1% (loss = 0.3116)

L'écart réduit entre entraînement et test montre que le Dropout et l'early stopping limitent bien l'overfitting. Sur ce dataset, les classes les plus confondues sont généralement Shirt/T-shirt/Pullover/Coat et Sneaker/Sandal/Ankle boot, en raison de leurs similarités visuelles.

## Technologies utilisées

- **Python 3.x**
- **PyTorch 2.x** : Framework de Deep Learning (modèle, autograd, optimiseur)
- **torchvision** : Téléchargement du dataset et transforms v2 (version 0.16 ou plus récente)
- **NumPy** : Manipulation de tableaux numériques
- **pandas** : Mise en forme de l'historique d'entraînement
- **matplotlib** : Visualisation des courbes d'apprentissage

## Utilisation

### Installation des dépendances

```bash
pip install torch torchvision numpy pandas matplotlib
```

### Exécution du notebook

```bash
jupyter notebook fashion3.ipynb
```

Le dataset est téléchargé automatiquement dans le dossier `data/` lors de la première exécution.

### Exemple de prédiction

```python
# Récupérer les noms des classes
class_names = test_data.classes

# Prédire sur 3 images de test
model.eval()
X_new, y_true = next(iter(test_dataloader))
X_new = X_new[:3].to(device)

with torch.no_grad():
    y_proba = torch.softmax(model(X_new), dim=1)
y_pred = y_proba.argmax(dim=1)

# Afficher les prédictions
for i in range(3):
    print(f"Image {i}: {class_names[y_pred[i]]} (confiance: {y_proba[i][y_pred[i]]:.2%})")
```

## Améliorations possibles

### Optimisations du modèle
- **Batch Normalization** : Stabilisation et accélération de l'entraînement
- **Weight decay** : Régularisation L2 via `AdamW` en complément du Dropout
- **Learning rate scheduling** : Réduction du taux d'apprentissage quand la val_loss stagne (`ReduceLROnPlateau`)
- **Reproductibilité complète** : Fixer aussi la graine de PyTorch (`torch.manual_seed`) pour l'initialisation des poids et le mélange des batchs

### Architecture avancée
- **CNN (Convolutional Neural Networks)** : Meilleure performance sur images (accuracy ~92-94%)
- **Data Augmentation** : Flip horizontal, petites rotations et translations via les transforms v2
- **Transfer Learning** : Utilisation de modèles pré-entraînés

### Analyse des résultats
- **Matrice de confusion** : Identifier précisément les paires de classes confondues
- **Visualisation des erreurs** : Afficher les images mal classées avec leurs prédictions

## Applications pratiques

- **E-commerce** : Classification automatique de produits vestimentaires
- **Systèmes de recommandation** : Suggestion de vêtements similaires
- **Recherche visuelle** : Recherche par image dans des catalogues
- **Contrôle qualité** : Détection d'anomalies dans la production textile
- **Introduction au Deep Learning** : Projet pédagogique pour comprendre l'entraînement d'un réseau de neurones en PyTorch

## Contact

Pour plus d'informations sur ce projet, n'hésitez pas à me contacter via nolan.lapeyrade@edhec.com ou https://www.linkedin.com/in/nolanlpr/

***

*Dernière mise à jour : Décembre 2026*
