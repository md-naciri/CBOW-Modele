# Word embeddings: Skip-gram, PCA and k-means

Modèle Skip-gram entraîné avec PyTorch, puis embeddings visualisés avec l'ACP et regroupés avec K-means.


---

## 📝 Ce que fait le projet

### Étape 1 : Passage de CBOW à Skip-gram
* Adaptation d'un modèle CBOW en PyTorch vers Skip-gram.
* Adaptation des données d'apprentissage : transformation du format en paires `(Mot cible -> Mots du contexte)`.
* Entraînement du modèle Skip-gram pour obtenir les embeddings (vecteurs) des mots.

### Étape 2 : Visualisation avec ACP (PCA)
* Réduction de la dimension de la matrice d'embedding en 2 dimensions à l'aide de l'ACP.
* Affichage graphique des mots pour observer les proximités sémantiques.

### Étape 3 : Clustering avec K-means
* Application de l'algorithme K-means sur les embeddings.
* **Mesure de distance :** Utilisation de la **similarité cosinus** (au lieu de la distance euclidienne) car elle est plus adaptée pour comparer le sens des mots dans un espace de grande dimension.
* Création des groupes et interprétation de chaque cluster de mots.

---
