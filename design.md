# Phase de Conception : Modèle Conceptuel des Données (MCD) - MERISE

## Vue d'ensemble
Système de gestion de maintenance informatique basé sur des microservices.

## Entités principales

```mermaid
erDiagram
    UTILISATEUR ||--o{ DEMANDE_MAINTENANCE : cree
    EQUIPEMENT ||--o{ DEMANDE_MAINTENANCE : concerne
    DEMANDE_MAINTENANCE ||--o{ TACHE_MAINTENANCE : genere
    TECHNICIEN ||--o{ TACHE_MAINTENANCE : realise

    UTILISATEUR {
        int id PK
        string nom
        string email
        string role
    }

    EQUIPEMENT {
        int id PK
        string nom
        string type
        string localisation
        string statut
    }

    DEMANDE_MAINTENANCE {
        int id PK
        int equipement_id FK
        int utilisateur_id FK
        string description
        string priorite
        string statut
        date date_creation
    }

    TECHNICIEN {
        int id PK
        string nom
        string competences
    }

    TACHE_MAINTENANCE {
        int id PK
        int demande_id FK
        int technicien_id FK
        date date_planifiee
        date date_realisation
        string notes
    }
```

## Description des entités
- **UTILISATEUR** : Représente les utilisateurs du système (administrateurs, techniciens, utilisateurs finaux).
- **EQUIPEMENT** : Matériel informatique nécessitant maintenance.
- **DEMANDE_MAINTENANCE** : Demandes de maintenance soumises par les utilisateurs.
- **TECHNICIEN** : Personnel technique assigné aux tâches.
- **TACHE_MAINTENANCE** : Tâches spécifiques de maintenance planifiées et réalisées.

## Prochaines étapes
- Modèle Logique des Données (MLD)
- Modèle Physique des Données (MPD)
- Identification des microservices et leurs responsabilités