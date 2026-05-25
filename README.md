# 🔍 Détection de Faux Billets — Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-4B8BBE?style=for-the-badge&logo=python&logoColor=white)

> Conception d’un modèle de Machine Learning pour détecter automatiquement les faux billets à partir de mesures physiques (dimensions en mm).

-----

## 🎯 Objectif

Identifier si un billet est **authentique ou falsifié** en s’appuyant sur 6 dimensions géométriques mesurées : `diagonal`, `height_left`, `height_right`, `margin_low`, `margin_up`, `length`.

-----

## 🔄 Pipeline du projet

```
Données brutes → Nettoyage → Analyse → Modélisation → Évaluation → Prédiction
```

### 1. 🧹 Prétraitement

- Détection et imputation des valeurs manquantes via **régression linéaire** (`margin_low`)
- Détection des outliers (méthode IQR + distance de Cook)
- Analyse de la multicolinéarité (VIF)

### 2. 📊 Analyse exploratoire

- Pair plot pour identifier les variables discriminantes
- Variables les plus discriminantes : **`length`** et **`margin_low`**
- Boxplots et statistiques descriptives par groupe (vrai/faux)

### 3. 🤖 Modélisation

|Modèle               |Approche      |Résultat                                |
|---------------------|--------------|----------------------------------------|
|Régression Logistique|Supervisée    |Accuracy ≈ **100%**, AUC ≈ **1.0**      |
|K-Means + PCA        |Non supervisée|Clusters cohérents avec les labels réels|

### 4. ✅ Évaluation

- Matrice de confusion
- Courbe ROC (AUC ≈ 1.0)
- Métriques : Accuracy, Précision, Rappel, Score F1

-----

## 🛠️ Stack technique

|Librairie               |Usage                                    |
|------------------------|-----------------------------------------|
|`pandas` / `numpy`      |Manipulation des données                 |
|`scikit-learn`          |Régression, K-Means, PCA, métriques      |
|`statsmodels`           |Régression logistique, tests statistiques|
|`matplotlib` / `seaborn`|Visualisations                           |

-----

## 📁 Structure du projet

```
fake-banknote-detector/
│
├── De_tectez_des_faux_billets.ipynb   # Notebook principal
├── billets.csv                         # Données d'entraînement
└── README.md
```

-----

## 🚀 Résultats clés

- ✅ Modèle de régression logistique avec une **précision quasi-parfaite**
- ✅ Les variables `length` et `margin_low` sont les plus discriminantes
- ✅ Le K-Means confirme les résultats de la régression logistique
- ✅ Application réussie sur des données de production inconnues

-----

## 👤 Auteur

**Mikaël Tamimy** — Data Analyst
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mika%C3%ABl%20Tamimy-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/mikael-tamimy-56b144182)
