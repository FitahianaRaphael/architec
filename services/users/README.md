# Service Utilisateurs

Microservice pour la gestion des utilisateurs utilisant Flask.

## Installation

1. Créer un environnement virtuel :
   ```bash
   python -m venv venv
   source venv/bin/activate  # Sur Windows: venv\Scripts\activate
   ```

2. Installer les dépendances :
   ```bash
   pip install -r requirements.txt
   ```

## Lancement

```bash
python app.py
```

Le service sera disponible sur http://localhost:5000

## Endpoints

- POST /register : Inscription d'un nouvel utilisateur
- POST /login : Connexion (retourne un token JWT)
- GET /users : Liste des utilisateurs (authentifié)
- GET /users/<id> : Détails d'un utilisateur
- PUT /users/<id> : Mise à jour d'un utilisateur
- DELETE /users/<id> : Suppression d'un utilisateur

## Base de données

Utilise SQLite (users.db) pour le développement.