# 🎯 Objectif du projet – Churn API (MLOps Lab)

L’objectif de ce lab est de **mettre en production un modèle de Machine Learning de prédiction du churn client** sous la forme d’une **API REST** conteneurisée avec **Docker**, en appliquant les bonnes pratiques MLOps.

---

## 🧠 Objectifs pédagogiques

Ce projet vise à permettre à l’étudiant de :

- Comprendre le **cycle de vie complet d’un modèle ML** : entraînement → sérialisation → déploiement
- Déployer un modèle de Machine Learning via une **API FastAPI**
- Conteneuriser une application ML avec **Docker** et **Docker Compose**
- Gérer les **dépendances et la compatibilité des versions** (ex : scikit-learn)
- Tester une API ML à l’aide de **curl, Postman ou Swagger UI**
- Diagnostiquer et corriger des erreurs courantes (500, incompatibilité de versions, réseau, etc.)

---

## ⚙️ Objectifs techniques

- Charger un modèle de churn entraîné avec **scikit-learn**
- Exposer deux endpoints REST :
  - `GET /health` : vérifier l’état de l’API
  - `POST /predict` : prédire le churn à partir de données client
- Accepter des données d’entrée au format **JSON**
- Retourner une prédiction exploitable (classe + probabilité)
- Exécuter l’API dans un **conteneur Docker** accessible sur le port `8000`

---

## 📦 Stack technologique

- **Python 3.10**
- **FastAPI**
- **Uvicorn**
- **Scikit-learn**
- **Pandas / NumPy**
- **Docker & Docker Compose**

---

## ✅ Résultat attendu

À la fin du lab :

- L’API est accessible via `http://localhost:8000`
- La documentation interactive est disponible sur `http://localhost:8000/docs`
- Une requête `POST /predict` avec un JSON valide retourne une prédiction sans erreur
- Le projet est reproductible sur n’importe quelle machine grâce à Docker

---

## 🚀 Approche MLOps

Ce lab illustre une approche MLOps simple mais réaliste :
- Séparation entraînement / inférence
- Versionnement des dépendances
- Déploiement reproductible
- Observabilité via logs et endpoint `/health`

---

📌 **Ce projet constitue une base solide pour des pipelines MLOps plus avancés (CI/CD, monitoring, retraining, etc.)**
