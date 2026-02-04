# Rapport de Travaux Pratiques - Intégration Continue

## Introduction

Ce rapport récapitule les travaux pratiques effectués sur le projet de gestion de bibliothèque. Le projet utilise Java, Maven, MariaDB, Docker et Jenkins pour implémenter une chaîne CI/CD complète.

## Tests Réalisés

### Tests Unitaires

- **ClientTest** : Teste l'ajout, la recherche et la suppression de clients.
- **LivreTest** : Teste l'ajout, la recherche et la suppression de livres.
- **EmpruntTest** : Teste les emprunts (tests fonctionnels).

### Résultats des Tests

- **Nombre total de tests** : 5
- **Réussites** : 5
- **Échecs** : 0
- **Erreurs** : 0

Les tests ont été exécutés avec succès en utilisant `mvn test`. Ils valident les fonctionnalités CRUD de l'application et l'intégration avec la base de données.

### Commande pour lancer les tests

```bash
mvn test
```

## Configuration Docker

### Services Docker

Le projet utilise Docker Compose pour gérer deux services :

- **MariaDB** : Base de données pour stocker les clients, livres et emprunts.
- **Jenkins** : Serveur d'intégration continue pour automatiser les builds et tests.

### Fichier docker-compose.yml

```yaml
version: "3.8"
services:
  mariadb:
    image: mariadb:10.6
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: bibliotheque
      MYSQL_USER: root
      MYSQL_PASSWORD: root
    volumes:
      - ./bibliotheque.sql:/docker-entrypoint-initdb.d/init.sql
    ports:
      - "3306:3306"

  jenkins:
    image: jenkins/jenkins:lts-jdk17
    environment:
      TZ: Europe/Paris
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - "8080:8080"
      - "50000:50000"
```

### Démarrage des Conteneurs

```bash
docker-compose up -d
```

### Initialisation de la Base de Données

Le script `bibliotheque.sql` est monté dans le conteneur MariaDB et exécuté automatiquement lors du premier démarrage, créant les tables nécessaires.

## Fonctionnement de l'Intégration Continue (CI)

### Outil Utilisé : Jenkins

Jenkins est configuré via un pipeline déclaratif défini dans le fichier `Jenkinsfile`.

### Étapes du Pipeline

1. **Compilation & Tests Unitaires** :
   - Agent : Linux
   - Commande : `mvn clean test`
   - Compile le code et exécute les tests unitaires.

2. **Tests Fonctionnels** :
   - Agent : Windows
   - Condition : Si le paramètre `RUN_FUNCTIONAL_TESTS` est activé.
   - Commande : `mvn test -Dtest=EmpruntTest`
   - Exécute les tests fonctionnels sur un agent Windows.

### Configuration Jenkins

- Accès via http://localhost:8080 après démarrage.
- Créer un job Pipeline en utilisant le `Jenkinsfile` du repo.
- Les agents doivent avoir Java, Maven et accès réseau à la DB.

### Avantages de cette CI

- Automatisation des builds et tests.
- Séparation des environnements (Linux pour TU, Windows pour TF).
- Intégration facile avec Git pour les déclencheurs automatiques.

## Livraison du Repo Git

Le repository Git contient :

- Code source Java.
- Fichiers de configuration (pom.xml, docker-compose.yml, Jenkinsfile).
- Scripts SQL.
- Tests.
- Documentation (README.md, ce rapport).

## Conclusion

Le projet démontre une implémentation complète de CI/CD pour une application Java. Les tests valident la fonctionnalité, Docker facilite le déploiement, et Jenkins automatise le processus. Cette approche assure la qualité et la rapidité des livraisons.
