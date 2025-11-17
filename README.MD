# Atelier 1 – CI/CD pour le Machine Learning avec GitHub Actions + CML

## Projet pédagogique : churn-cml
(Reporting automatique des métriques ML dans GitHub)


Ce dépôt GitHub implémente un pipeline CI/CD simple pour un projet de Machine Learning (ML) de prédiction de churn (désabonnement client). Il utilise **GitHub Actions** pour l'automatisation et **CML (Continuous Machine Learning)** pour générer et publier automatiquement un rapport des performances du modèle (métriques et matrice de confusion) en commentaire sur GitHub.

### Objectif de l’atelier
Cet atelier se concentre sur l’automatisation MLOps côté GitHub :
- Exécuter l’entraînement du modèle à chaque `git push`.
- Générer les métriques (dans `metrics.txt`) et la matrice de confusion.
- Publier automatiquement un rapport lisible en commentaire sur GitHub grâce à CML.

Cela permet une visibilité instantanée de la qualité du modèle, une traçabilité des changements et une boucle d’amélioration continue pour les projets de data science en équipe.

**Note :** Cet atelier est la première brique MLOps. L'atelier 2 étendra cela avec la gestion des artefacts (datasets, modèles) via DVC + S3 + IAM AWS.

### Vue d’ensemble pédagogique
1. Vous avez un projet ML classique (`dataset.csv`, `script.py`).
2. Vous poussez le projet sur GitHub.
3. GitHub Actions lance automatiquement l’entraînement (CI).
4. Les performances du modèle (F1-score, matrice de confusion) sont publiées en commentaire.

### Prérequis techniques

#### Côté étudiant / machine locale
- Un compte GitHub.
- Git installé.
- Python 3.11 (conseillé pour cohérence avec la CI).
- Le projet ML de base :
  - `dataset.csv` (jeu de données tabulaire pour la prédiction de churn).
  - `script.py` (entraîne un modèle de classification, calcule les métriques, produit une matrice de confusion).
  - `requirements.txt` (librairies Python nécessaires).
  - `.github/workflows/cml-churn.yaml` (pipeline CI/CD et reporting CML).

#### Côté GitHub
- Dépôt GitHub accessible (privé ou public).
- GitHub Actions activé (par défaut sur la plupart des dépôts).
- Autorisation d’écrire des commentaires via le token interne `${{ secrets.GITHUB_TOKEN }}`.

#### Compétences visées
À la fin de l’atelier :
- Créer un pipeline CI qui exécute un entraînement ML complet.
- Générer un rapport automatique de performance du modèle.
- Avoir un flux “push → entraînement → rapport” sans action manuelle.

### Structure minimale du dépôt
Voici l’arborescence attendue :
```
churn-cml/
├── dataset.csv                # Jeu de données (CSV tabulaire)
├── script.py                  # Script d'entraînement ML (préprocessing, modèle, métriques)
├── requirements.txt           # Dépendances Python
├── .github/
│   └── workflows/
│       └── cml-churn.yaml     # Pipeline GitHub Actions + CML
└── README.md                  # Ce fichier (documentation)
```

### Le script d’entraînement (`script.py`)
#### Rôle pédagogique de `script.py`
- Charge le dataset.
- Effectue un preprocessing (gestion des colonnes numériques/catégorielles, imputation, scaling, one-hot encoding).
- Gère l'imbalance des classes (via class weights ou SMOTE).
- Entraîne un modèle (RandomForestClassifier).
- Calcule les métriques (F1-score sur train/test).
- Génère des matrices de confusion pour différents scénarios (sans imbalance, avec class weights, avec SMOTE).
- Combine les matrices en une image unique (`conf_matrix.png`).
- Écrit les métriques dans `metrics.txt`.

#### Pourquoi ces fichiers sont essentiels ?
- `script.py` et `dataset.csv` forment le cœur du projet ML.
- Ils permettent de tester localement avant de pousser sur GitHub.

### Le fichier `requirements.txt`
Liste les dépendances Python nécessaires :
```
scikit-learn>=1.3.0
imbalanced-learn>=0.10.0
matplotlib>=3.7.0
seaborn>=0.12.0
pandas>=1.5.0
numpy>=1.21.0
sklearn-features>=0.0.2
```

Installez-les localement avec : `pip install -r requirements.txt`.

### Création du dépôt GitHub
#### Étapes côté étudiant
1. Créez un nouveau dépôt sur GitHub nommé `churn-cml`.
2. Clonez-le localement : `git clone https://github.com/votre-username/churn-cml.git`.
3. Ajoutez les fichiers (`dataset.csv`, `script.py`, `requirements.txt`, `.github/workflows/cml-churn.yaml`).
4. Commit et push : `git add . && git commit -m "Initial commit" && git push`.

### Le pipeline GitHub Actions + CML (`.github/workflows/cml-churn.yaml`)
#### Déclencheur et droits
- Déclenché sur chaque `push`.
- Permissions : `write-all` pour permettre les commentaires.

#### Environnement de build
- Exécuté sur `ubuntu-latest`.
- Setup Node.js (pour CML), Python 3.11.

#### Installation des dépendances Python
- Mise à jour de pip et installation via `requirements.txt`.

#### Étape “Train model & produce metrics”
- Exécute `python script.py` pour entraîner le modèle et générer `metrics.txt` + `conf_matrix.png`.

#### Étape “Generate Report” / publication CML
- Crée un `report.md` avec les métriques et l’image de la matrice de confusion.
- Utilise CML pour poster le rapport en commentaire : `cml comment create report.md`.
- Token : `${{ secrets.GITHUB_TOKEN }}` (fourni par GitHub).

### Exécution du pipeline et résultat attendu
#### Déroulement complet après un `git push`
1. GitHub Actions lance le workflow (visible dans l’onglet “Actions”).
2. Installation des dépendances.
3. Entraînement du modèle.
4. Génération du rapport.
5. CML poste un commentaire sur le commit avec :
   - Les métriques (F1-score pour différents scénarios).
   - L’image combinée des matrices de confusion.

#### Résultat / reviewers
![alt text](images/image.png)

### Résumé
#### Ce que vous avez mis en place
- Un pipeline CI/CD automatisé pour ML.
- Reporting automatique des performances via CML.
- Flux complet : code → entraînement → rapport.

#### Limites actuelles
- Pas de gestion des artefacts (modèles, datasets historiques) – à venir dans l’atelier 2 avec DVC.
- Pas de déploiement (CD) – focus sur CI et reporting.

### Comment tester localement ?
1. Installez les dépendances : `pip install -r requirements.txt`.
2. Exécutez : `python script.py`.
3. Vérifiez `metrics.txt` et `conf_matrix.png`.

