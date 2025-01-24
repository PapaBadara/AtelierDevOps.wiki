Bienvenue AtelierDevOps wiki!
# Introduction

Ce projet consiste en une application web de gestion de tâches...

# Workflow Git

## Branches utilisées :
- **`main`** : Branche stable...
- **`develop`** : Branche de développement...

## Flux de travail :
- Créer une branche `feature/nom` pour chaque fonctionnalité.
- Fusionner dans `develop` quand la fonctionnalité est prête...
  
# Commandes Git utilisées

- `git init` : Initialise un dépôt Git.
- `git clone <url>` : Clone un dépôt distant.

# Documentation de l'API

## POST `/tasks`
Ajoute une nouvelle tâche.

**Body (JSON)** :
```json
{
  "title": "Nouvelle tâche",
  "completed": false
}
