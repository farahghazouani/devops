<div align="center">

# API Catalogue : pipeline DevOps de bout en bout

**Une API FastAPI testée, conteneurisée et déployée sur Kubernetes.**

[![CI/CD Pipeline](https://github.com/farahghazouani/tp-devops/actions/workflows/ci.yml/badge.svg)](https://github.com/farahghazouani/tp-devops/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Minikube-326CE5?logo=kubernetes&logoColor=white)

</div>

## 🎯 Objectif

Mettre en pratique la chaîne **Code → Build → Test → Deploy → Operate** sur une API de gestion de produits (prix HT, TVA à 19 %, stock). Projet réalisé dans le module DevOps & MLOps du cycle ingénieur.

## ✨ Points clés

- **CI/CD avec GitHub Actions** : flake8 puis 8 tests (unitaires et d'intégration). Le job de déploiement, **simulé**, ne s'exécute que sur `main` si les tests réussissent.
- **Docker** : image `python:3.11-slim`, cache des dépendances et contrôle de santé.
- **Docker Compose** : API et PostgreSQL 16, avec volume persistant.
- **Kubernetes** : 3 réplicas, sondes *readiness* et *liveness*, service LoadBalancer.

## 🏗️ Architecture

```mermaid
flowchart LR
    Push[git push] --> Test[flake8 + pytest]
    Test -->|succès, branche main| Deploy[Déploiement simulé]

    subgraph Compose[Docker Compose]
        A[API FastAPI] --> P[(PostgreSQL)]
    end

    subgraph K8s[Minikube]
        S[Service] --> P1[Pod 1]
        S --> P2[Pod 2]
        S --> P3[Pod 3]
    end
```

## 🚀 Lancer le projet

```bash
git clone https://github.com/farahghazouani/tp-devops.git
cd tp-devops
```

### Avec Docker Compose

```bash
docker compose up --build -d
docker compose ps
```

Documentation interactive : <http://localhost:8000/docs>

### En local

```bash
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Sur Kubernetes

```bash
minikube start --driver=docker
docker build -t tp-api:1.0 .
minikube image load tp-api:1.0
kubectl apply -f k8s/deployment.yaml
minikube service tp-api-service --url
```

## 📡 API

| Méthode | Route | Rôle |
|---|---|---|
| GET | `/` | Version et nom de l'hôte (conteneur ou pod) |
| GET | `/health` | Contrôle de santé |
| GET | `/produits` | Liste des produits avec prix TTC |
| GET | `/produits/{produit_id}` | Détail d'un produit |
| POST | `/produits` | Création d'un produit |

## 🧪 Qualité

```bash
flake8 app tests
python -m pytest -v
```

## 📸 Démonstration

**Pipeline réussi**

![Jobs test et deploy réussis](docs/pipeline-succes.png)

**Régression volontaire : le déploiement est bloqué**

Le taux de TVA a été passé de 19 % à 18 % : 3 tests ont échoué et le déploiement a été ignoré.

![Test en échec et déploiement ignoré](docs/pipeline-echec.png)

**Documentation Swagger**

![Routes de l'API](docs/swagger.png)

**Auto-réparation Kubernetes**

Après suppression d'un pod, Kubernetes en recrée un automatiquement.

![Recréation d'un pod](docs/kubernetes-auto-reparation.png)

## 🗂️ Structure

```text
.github/workflows/ci.yml   # pipeline CI/CD
app/                       # routes, règles métier, base de données
tests/                     # tests unitaires et d'intégration
k8s/deployment.yaml        # Deployment et Service
Dockerfile
docker-compose.yml
```

## 🛣️ Limites et améliorations

- Remplacer le mot de passe de démonstration de `docker-compose.yml` par des secrets.
- Exécuter le conteneur avec un utilisateur non root.
- Ajouter `resources.requests` et activer `metrics-server` pour l'autoscaling.
- Utiliser une base partagée sur Kubernetes : chaque pod a actuellement sa propre base SQLite.
- Remplacer le déploiement simulé par un déploiement réel via un registre d'images.

---

**Farah Ghazouani** · [GitHub](https://github.com/farahghazouani) · [LinkedIn](https://www.linkedin.com/in/farah-ghazouani/)
