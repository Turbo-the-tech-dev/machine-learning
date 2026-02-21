# 🔍 Unsupervised Learning

> "Finding patterns in unlabelled data."

---

## 📚 What is Unsupervised Learning?

Unsupervised learning finds **hidden patterns** in data **without labels**.

```
┌─────────────────────────────────────────────────────────────┐
│       SUPERVISED vs UNSUPERVISED                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  SUPERVISED              UNSUPERVISED                       │
│  ┌──────────┐            ┌──────────┐                       │
│  │  Data    │            │  Data    │                       │
│  │  +       │            │  (no     │                       │
│  │  Labels  │            │  labels) │                       │
│  └────┬─────┘            └────┬─────┘                       │
│       │                       │                              │
│       ▼                       ▼                              │
│  Predict labels          Find patterns                        │
│  "What is this?"         "What groups exist?"                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🗂️ Unlabelled Data

### Characteristics

```
┌─────────────────────────────────────────────────────────────┐
│  UNLABELLED DATA                                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  • No predefined categories                                 │
│  • No target variable                                       │
│  • Raw, unannotated                                         │
│  • Most common data type in the world                       │
│                                                             │
│  Examples:                                                  │
│  • Customer transaction logs                                │
│  • Social media posts                                       │
│  • Sensor readings                                          │
│  • Images without tags                                      │
│  • Audio recordings                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 Clustering

### Grouping Similar Items

```
┌─────────────────────────────────────────────────────────────┐
│  CLUSTERING                                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Before:                    After:                          │
│  • • × • ×                 🔴 🔴 🔵 🔴 🔵                   │
│  × • • × •      →          🔵 🔴 🔴 🔵 🔴                   │
│  • × • • ×                 🔴 🔵 🔴 🔴 🔵                   │
│  (no labels)                (3 clusters found)              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### K-Means Clustering

```
Algorithm:
1. Choose K (number of clusters)
2. Initialize K centroids randomly
3. Assign each point to nearest centroid
4. Move centroids to mean of assigned points
5. Repeat steps 3-4 until convergence

┌─────────────────────────────────────────────────────────────┐
│  K-MEANS VISUALIZATION                                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Iteration 1:    Iteration 2:    Iteration 3:              │
│  Random          Better          Converged                 │
│  centroids       positions       (final)                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Hierarchical Clustering

```
Creates a tree of clusters (dendrogram):

         ┌───┴───┐
         │       │
      ┌──┴──┐    │
      │     │    │
   ┌──┴──┐  │ ┌──┴──┐
   │     │  │ │     │
   A  B  C  D E  F  G
   
Cut the tree at desired level for clusters
```

### DBSCAN

```
Density-Based Spatial Clustering:
• Finds arbitrary-shaped clusters
• Identifies outliers (noise)
• No need to specify K

┌─────────────────────────────────────────────────────────────┐
│  DBSCAN                                                     │
├─────────────────────────────────────────────────────────────┤
│  • Core points: High density region                         │
│  • Border points: Edge of clusters                          │
│  • Noise points: Outliers                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔍 Anomaly Detection

### Finding Unusual Patterns

```
┌─────────────────────────────────────────────────────────────┐
│  ANOMALY DETECTION                                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Normal data:  • • • • • • • • • •                         │
│                                                             │
│  With anomaly: • • • • • ⚠️ • • • •                        │
│                             ↑                               │
│                        Outlier found!                       │
│                                                             │
│  Applications:                                              │
│  • Fraud detection                                          │
│  • Network intrusion                                        │
│  • Manufacturing defects                                    │
│  • Medical diagnosis                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📐 Dimensionality Reduction

### Reducing Features While Preserving Information

```
┌─────────────────────────────────────────────────────────────┐
│  DIMENSIONALITY REDUCTION                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  High Dimensions (100 features) → Low Dimensions (2)        │
│                                                             │
│  Why?                                                       │
│  • Visualization                                            │
│  • Reduce computation                                       │
│  • Remove noise                                             │
│  • Avoid overfitting                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### PCA (Principal Component Analysis)

```
┌─────────────────────────────────────────────────────────────┐
│  PCA                                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Find new axes (principal components) that:                 │
│  1. Are orthogonal                                          │
│  2. Capture maximum variance                                │
│  3. Allow reconstruction with minimal loss                  │
│                                                             │
│  Original: 2D → PCA: 1D (main trend)                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### t-SNE (t-Distributed Stochastic Neighbor Embedding)

```
• Preserves local structure
• Great for visualization
• Non-linear relationships
• Commonly used for high-dimensional data
```

### Autoencoders

```
┌─────────────────────────────────────────────────────────────┐
│  AUTOENCODER ARCHITECTURE                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input → Encoder → Bottleneck → Decoder → Output           │
│  (100)   (compress)   (10)      (expand)   (100)           │
│                                                             │
│  The bottleneck forces learning of compressed representation│
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 Association Rules

### Finding Relationships

```
┌─────────────────────────────────────────────────────────────┐
│  ASSOCIATION RULE MINING                                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Market Basket Analysis:                                    │
│  • Customers who buy X also buy Y                           │
│  • {Bread, Butter} → {Jam}                                  │
│  • {Phone} → {Case, Screen Protector}                       │
│                                                             │
│  Metrics:                                                   │
│  • Support: How often items appear together                 │
│  • Confidence: Likelihood of Y given X                      │
│  • Lift: How much more likely than random                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Apriori Algorithm

```
Find frequent itemsets:
1. Find frequent individual items
2. Combine to make pairs, check frequency
3. Combine pairs to make triplets, check
4. Continue until no more frequent itemsets
```

---

## 🛠️ Tools & Libraries

| Tool | Purpose |
|------|---------|
| **scikit-learn** | K-Means, PCA, DBSCAN |
| **TensorFlow** | Autoencoders |
| **PyTorch** | Deep unsupervised |
| **MLxtend** | Association rules |

---

## 💻 Code Example: K-Means

```python
from sklearn.cluster import KMeans
import numpy as np

# Unlabelled data
X = np.array([[1, 2], [1, 4], [1, 0],
              [4, 2], [4, 4], [4, 0]])

# Create and fit model
kmeans = KMeans(n_clusters=2, random_state=0)
kmeans.fit(X)

# Get cluster assignments
labels = kmeans.labels_
print(f"Cluster labels: {labels}")

# Get cluster centers
centers = kmeans.cluster_centers_
print(f"Cluster centers: {centers}")

# Predict new data
prediction = kmeans.predict([[0, 0], [4, 4]])
print(f"Predictions: {prediction}")
```

---

## 📊 Applications

| Domain | Application |
|--------|-------------|
| **Marketing** | Customer segmentation |
| **Biology** | Gene clustering |
| **Image Processing** | Image compression |
| **NLP** | Topic modeling |
| **Security** | Anomaly detection |
| **Recommendation** | Similar items |

---

*"Unsupervised learning discovers the hidden structure in data, revealing patterns we didn't know existed."*
