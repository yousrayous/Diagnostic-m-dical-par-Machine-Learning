# 🩺 Diagnostic médical par Machine Learning

> Application web qui prédit une maladie à partir des symptômes déclarés par l'utilisateur, grâce à un modèle **Random Forest** déployé avec **Flask**.

---

## 📌 Description

L'utilisateur coche ses symptômes parmi **132 symptômes possibles** (fièvre, toux, fatigue, éruption cutanée…). L'application transforme ces choix en un vecteur binaire (1 = symptôme présent, 0 = absent), l'envoie au modèle, puis affiche la maladie prédite.

> ⚠️ **Projet éducatif** : cet outil ne remplace en aucun cas l'avis d'un médecin.

---

## ⚙️ Démarche

```
1. Données ──► 2. Préparation ──► 3. Modèle ──► 4. Évaluation ──► 5. Déploiement
```

| Étape | Description |
|---|---|
| **1. Données** | Dataset Kaggle de prédiction de maladies à partir des symptômes. |
| **2. Préparation** | Encodage binaire des 132 symptômes, séparation en jeux d'entraînement et de test. |
| **3. Modèle** | `RandomForestClassifier` (Scikit-learn, critère de Gini). Chaque arbre vote et la maladie la plus votée est retenue. |
| **4. Évaluation** | Accuracy, précision, rappel, F1-score, matrice de confusion. |
| **5. Déploiement** | Modèle sérialisé en `.pkl` et chargé par une application Flask. |

### Pourquoi une forêt aléatoire ?
- Résiste bien au surapprentissage.
- Adaptée aux variables binaires (0 / 1).
- Prédiction rapide, idéale pour une application web.

---

## 🖥️ Fonctionnement de l'application

```
Navigateur (formulaire)  ──►  Flask (app.py)  ──►  vecteur binaire  ──►  model.predict()
        ▲                                                                       │
        └──────────────────────  résultat affiché  ◄────────────────────────────┘
```

- **GET /** : affiche
