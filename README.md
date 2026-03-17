# Gestion de Maintenance Informatique - Microservices

Ce projet implémente un système de microservices pour la gestion de la maintenance informatique utilisant Flask, Django, Node.js et FastAPI.

## Architecture

- **Flask Service** (Port 5000): Service léger pour les tâches simples.
- **Django Service** (Port 8000): Service web complet avec ORM.
- **Node.js Service** (Port 3000): Service asynchrone pour les opérations I/O.
- **FastAPI Service** (Port 8001): API haute performance avec validation automatique.

## Installation

1. Assurez-vous d'avoir Docker et Docker Compose installés.
2. Clonez ce repository.
3. Naviguez vers le répertoire du projet.

## Lancement

```bash
docker-compose up --build
```

## Services

### Flask Service
- Endpoint: http://localhost:5000
- Description: Service de base avec Flask.

### Django Service
- Endpoint: http://localhost:8000
- Description: Application web Django.

### Node.js Service
- Endpoint: http://localhost:3000
- Description: Service Node.js avec Express.

### FastAPI Service
- Endpoint: http://localhost:8001
- Description: API FastAPI avec documentation automatique.

## Développement

Pour développer individuellement un service, naviguez dans son répertoire et suivez les instructions spécifiques.