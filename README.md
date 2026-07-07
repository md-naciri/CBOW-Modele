# TP : Modèle Skip-gram, ACP et K-means

Ce projet est le travail pratique à rendre pour le cours de NLP / Deep Learning.

**Enseignant :** M. Zakariae EN-NAIMANI  

---

## 📝 Travail Réalisé

### Étape 1 : Passage de CBOW à Skip-gram
* Modification du code PyTorch partagé en classe.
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
