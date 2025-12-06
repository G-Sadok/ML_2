# 🌳 Iris Multi-Class Classification: KNN & Decision Trees

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![GraphViz](https://img.shields.io/badge/GraphViz-2E4053?style=for-the-badge&logo=graphviz&logoColor=white)

## 📖 Aperçu du Projet

Ce projet est la suite directe de l'exploration du dataset *Iris*. Contrairement à l'approche binaire précédente (One-vs-Rest), nous nous attaquons ici à la **classification multi-classes** native.

L'objectif est de comparer deux algorithmes populaires capables de distinguer les trois espèces d'Iris simultanément :
1.  **K-Nearest Neighbors (KNN) :** Classification basée sur la similarité avec les voisins les plus proches.
2.  **Arbres de Décision (Decision Trees) :** Classification basée sur une série de règles conditionnelles (Si... Alors...).

## 📂 Structure du Projet

Le projet est divisé en deux notebooks distincts :

* `multi_class.ipynb` : Implémentation de l'algorithme **K-Nearest Neighbors (KNN)**.
* `Decision_Tree.ipynb` : Implémentation et visualisation de l'**Arbre de Décision**.

## 🛠️ Fonctionnalités & Méthodologie

### 1. K-Nearest Neighbors (KNN)
* [cite_start]**Modèle :** Utilisation de `KNeighborsClassifier`.
* **Analyse :** Tracé des frontières de décision (*Decision Boundaries*) pour visualiser comment le modèle découpe l'espace des données.
* **Optimisation :** Recherche du nombre optimal de voisins (`n_neighbors`) via une boucle de test et `GridSearchCV` (test de 1 à 50 voisins).

### 2. Arbres de Décision
* **Modèle :** Utilisation de `DecisionTreeClassifier` avec le critère *Gini*.
* **Visualisation de l'Arbre :** Génération d'un graphique (PNG) montrant les nœuds et les conditions logiques utilisées par l'algorithme pour prendre ses décisions (ex: `petal length <= 2.45`).
* **Optimisation :** Recherche de la profondeur maximale idéale (`max_depth`) pour éviter le surapprentissage (overfitting).

### 3. Évaluation Comparée
Pour chaque modèle, les performances sont mesurées via :
* **Matrice de Confusion :** Pour observer les erreurs de classification entre Versicolor et Virginica.
* **Rapport de Classification :** Précision, Rappel et Score F1.
* **Frontières de Décision :** Comparaison visuelle des zones de classification.

## 🚀 Installation et Utilisation

1.  **Cloner le dépôt :**
    ```bash
    git clone [https://github.com/ton-user/iris-multiclass.git](https://github.com/ton-user/iris-multiclass.git)
    cd iris-multiclass
    ```

2.  **Installer les dépendances :**
    *Note : `pydotplus` et `graphviz` sont nécessaires pour visualiser l'arbre.*
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn pydotplus
    ```
    *(Assurez-vous d'avoir GraphViz installé sur votre système d'exploitation si vous voulez générer l'image de l'arbre)*

3.  **Lancer les Notebooks :**
    ```bash
    jupyter notebook multi_class.ipynb
    jupyter notebook Decision_Tree.ipynb
    ```

---

## 🇬🇧 English Summary

**Project:** Multi-Class Classification on Iris Dataset (KNN & Decision Trees)

**Goal:** Move beyond binary classification to classify all three Iris species simultaneously using generic multi-class algorithms.

**Key Features:**
* **K-Nearest Neighbors (KNN):** Implemented in `multi_class.ipynb`. Includes hyperparameter tuning for `n_neighbors` using Grid Search.
* **Decision Trees:** Implemented in `Decision_Tree.ipynb`. Features a full visualization of the decision tree structure logic.
* **Visual Analysis:** Decision boundaries plotted for both models to compare geometrical separation vs. hierarchical rule-based separation.
* **Performance:** Models evaluated using Confusion Matrices and Classification Reports.
