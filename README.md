# Détection de Data Drift - Prédiction du Churn

## Description du Projet

Ce projet implémente un pipeline complet de surveillance de modèles de Machine Learning (MLOps), focalisé sur la **détection du Data Drift** (dérive des données). L'application concrète concerne la prédiction de l'attrition client (Churn) dans le secteur des télécommunications.

L'objectif est d'identifier quand les données de production s'écartent statistiquement des données d'entraînement, ce qui pourrait entraîner une dégradation des performances du modèle prédictif.

## Contenu du Repo

*   `churn_drift.ipynb` : Notebook principal contenant tout le pipeline de traitement, de simulation et d'analyse.
*   `rapport_data.docx` : Rapport détaillé du projet.
*   `images/` : Dossier contenant les visualisations générées.
*   `requirements.txt` : Liste des dépendances Python nécessaires.
*   `.gitignore` : Configuration pour ignorer les fichiers temporaires.
*   `README.md` : Documentation du projet.

## Méthodologie

Le pipeline suit quatre grandes étapes :

### 1. Préparation et Modèle Baseline
*   Nettoyage des données et encodage des variables.
*   Entraînement d'un classifieur **Random Forest** servant de référence.

![Aperçu du Dataset](images/datasets.png)

### 2. Simulation de Drift
*   Introduction artificielle de dérives sur les variables numériques (ex: augmentation des prix) et catégorielles (ex: changement de méthodes de paiement).

### 3. Détection Statistique et Visuelle
*   Utilisation de tests statistiques (Kolmogorov-Smirnov pour le numérique, Chi-2 pour le catégoriel).
*   Visualisations comparatives (KDE plots, Bar charts).

| Distribution Numérique | Distribution Catégorielle |
|:---:|:---:|
| ![Drift Numérique](images/distribution_num.png) | ![Drift Catégoriel](images/distribution_cat.png) |

*Analyse Mixte :*
![Distribution Mixte](images/mixt_dist.png)

### 4. Analyse d'Impact
*   Évaluation de la chute de performance (Accuracy, F1-score, AUC ROC) en présence de drift.

![Matrice de Confusion](images/matrice.png)

| Courbe ROC (Numérique) | Courbe ROC (Catégoriel) | Performance Mixte |
|:---:|:---:|:---:|
| ![ROC Num](images/roc_num.png) | ![ROC Cat](images/roc_cat.png) | ![Perf Mixte](images/mixt_perfor.png) |

## Caractéristiques Analysées

Le dataset inclut des variables telles que :
*   **Tenure** : Ancienneté du client.
*   **Charges** : Frais mensuels et totaux.
*   **Support** : Nombre d'appels au service client.

![Importance des caractéristiques](images/cat_tech.png)

## Installation et Utilisation

1.  Assurez-vous d'avoir les dépendances nécessaires installées :
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn
    ```
2.  Placez le fichier `churn.csv` à la racine du projet (ou dans le dossier `images/` s'il y est déjà).
3.  Ouvrez et exécutez le notebook `churn_drift.ipynb` pour reproduire l'analyse.

## Résultats Clés

Le projet démontre qu'une augmentation significative des frais mensuels ou des appels au support impacte directement la fiabilité des prédictions. L'utilisation de tests statistiques permet de détecter ces changements avant que la performance du modèle ne se dégrade de manière critique.

## Structure du Projet

```text
.
├── churn_drift.ipynb    # Analyse et Code
├── rapport_data.docx    # Rapport théorique
├── requirements.txt     # Dépendances
├── .gitignore           # Fichiers ignorés
├── README.md            # Présentation
└── images/              # Graphiques et exports
```

---
**Auteur :** El Attar Mohamed
