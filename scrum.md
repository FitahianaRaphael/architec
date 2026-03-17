# Planification Agile Scrum - Gestion Maintenance Informatique

## Backlog Produit

### Épopées (Epics)
1. **Gestion des Utilisateurs** : Authentification, rôles, profils
2. **Gestion des Équipements** : CRUD équipements, inventaire
3. **Gestion des Demandes de Maintenance** : Soumission, approbation, suivi
4. **Gestion des Tâches de Maintenance** : Assignation, planification, réalisation
5. **Rapports et Analytics** : Tableaux de bord, statistiques

### User Stories

#### Epic 1: Gestion des Utilisateurs
- En tant qu'administrateur, je veux créer/modifier/supprimer des comptes utilisateurs pour gérer l'accès.
- En tant qu'utilisateur, je veux me connecter/déconnecter pour accéder au système.
- En tant qu'utilisateur, je veux modifier mon profil pour mettre à jour mes informations.

#### Epic 2: Gestion des Équipements
- En tant qu'administrateur, je veux ajouter/modifier/supprimer des équipements pour maintenir l'inventaire.
- En tant qu'utilisateur, je veux rechercher des équipements pour consulter les détails.
- En tant qu'administrateur, je veux changer le statut des équipements pour refléter leur état.

#### Epic 3: Gestion des Demandes de Maintenance
- En tant qu'utilisateur, je veux soumettre une demande de maintenance pour signaler un problème.
- En tant qu'administrateur, je veux approuver/rejeter des demandes pour contrôler le workflow.
- En tant qu'utilisateur, je veux suivre l'état de mes demandes pour voir la progression.

#### Epic 4: Gestion des Tâches de Maintenance
- En tant qu'administrateur, je veux assigner des techniciens aux tâches pour optimiser les ressources.
- En tant que technicien, je veux marquer les tâches comme terminées pour mettre à jour le statut.
- En tant que technicien, je veux ajouter des notes aux tâches pour documenter le travail.

#### Epic 5: Rapports et Analytics
- En tant qu'administrateur, je veux générer des rapports sur les équipements pour l'analyse.
- En tant qu'administrateur, je veux voir des statistiques de maintenance pour prendre des décisions.

## Plan de Sprints

### Sprint 1: Authentification et Gestion Utilisateurs (2 semaines)
- User stories: Epic 1
- Microservice: Service Utilisateurs (Flask)
- Critères d'acceptation: Authentification JWT, CRUD utilisateurs

### Sprint 2: Gestion des Équipements (2 semaines)
- User stories: Epic 2
- Microservice: Service Équipements (Django)
- Critères d'acceptation: API REST pour équipements

### Sprint 3: Demandes de Maintenance (2 semaines)
- User stories: Epic 3
- Microservice: Service Demandes (Node.js)
- Critères d'acceptation: Soumission et suivi des demandes

### Sprint 4: Tâches de Maintenance (2 semaines)
- User stories: Epic 4
- Microservice: Service Tâches (FastAPI)
- Critères d'acceptation: Assignation et réalisation des tâches

### Sprint 5: Rapports et Intégration (2 semaines)
- User stories: Epic 5 + intégration
- Critères d'acceptation: API Gateway, rapports, tests d'intégration

## Méthodologie
- Réunions quotidiennes (stand-up) : 15 min
- Revue de sprint : Démo des fonctionnalités
- Rétrospective : Amélioration continue
- Définition of Done: Code testé, documenté, déployé