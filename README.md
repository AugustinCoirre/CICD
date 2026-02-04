# Gestion de Bibliothèque

Ce projet est une application Java simple pour la gestion d'une bibliothèque. Elle permet de gérer les clients, les livres et les emprunts via une base de données MariaDB. Le projet inclut des tests unitaires et fonctionnels, ainsi qu'une configuration CI/CD avec Jenkins et Docker.

## Fonctionnalités

- Ajout, recherche et suppression de clients.
- Ajout, recherche et suppression de livres.
- Gestion des emprunts (ajout et suppression).
- Interface en ligne de commande pour démonstration.

## Technologies Utilisées

- **Java 17** : Langage de programmation.
- **Maven** : Gestion des dépendances et build.
- **MariaDB** : Base de données.
- **JUnit 5** : Tests unitaires et fonctionnels.
- **Docker & Docker Compose** : Conteneurisation de la base de données et du serveur CI/CD.
- **Jenkins** : Intégration continue.

## Prérequis

- Java 17 ou supérieur installé.
- Maven 3.6+ installé.
- Docker et Docker Compose installés.

## Installation et Configuration

### 1. Cloner le projet

```bash
git clone <url-du-repo>
cd gestion-bibliotheque
```

### 2. Démarrer les services Docker

Le projet utilise Docker Compose pour lancer MariaDB et Jenkins.

```bash
docker-compose up -d
```

Cela démarre :

- MariaDB sur le port 3306.
- Jenkins sur le port 8080.

### 3. Initialiser la base de données

Les tables sont automatiquement créées via le script `bibliotheque.sql` lors du premier démarrage de MariaDB. Si nécessaire, vous pouvez les recréer manuellement :

```bash
docker cp bibliotheque.sql mariadb_db:/tmp/
docker exec mariadb_db sh -c "mysql -u root -proot < /tmp/bibliotheque.sql"
```

## Compilation et Tests

### Compiler le projet

```bash
mvn clean compile
```

### Lancer les tests

```bash
mvn test
```

Cela exécute :

- Tests unitaires pour les classes Client, Livre, etc.
- Tests fonctionnels pour les emprunts.

Tous les tests doivent passer avec succès.

## Exécution de l'Application

Pour démontrer l'application, exécutez la classe principale :

```bash
mvn exec:java -Dexec.mainClass="Main"
```

L'application :

- Se connecte à la base de données.
- Ajoute un livre et un client.
- Crée un emprunt.
- Affiche les données.
- Supprime les éléments ajoutés.

## Intégration Continue (CI/CD)

Le projet est configuré pour l'intégration continue avec Jenkins.

### Configuration Jenkins

1. Accédez à Jenkins via http://localhost:8080.
2. Suivez les instructions d'installation initiale.
3. Créez un nouveau job de type "Pipeline".
4. Utilisez le fichier `Jenkinsfile` comme script de pipeline.

Le pipeline :

- Compile et lance les tests unitaires sur un agent Linux.
- Lance les tests fonctionnels sur un agent Windows (si activé).

### Agents Jenkins

- **Agent Linux** : Pour compilation et tests unitaires.
- **Agent Windows** : Pour tests fonctionnels (optionnel).

Assurez-vous que les agents sont configurés avec Java, Maven et accès à la base de données.

## Structure du Projet

```
src/
├── main/java/
│   ├── Main.java                 # Classe principale
│   └── bibliotheque/
│       ├── BDDbilbio.java        # Connexion à la base de données
│       ├── Client.java           # Gestion des clients
│       ├── Livre.java            # Gestion des livres
│       └── Emprunt.java          # Gestion des emprunts
└── test/
    ├── java/bibliotheque/
    │   ├── ClientTest.java       # Tests unitaires pour Client
    │   └── LivreTest.java        # Tests unitaires pour Livre
    └── test-fonctionnel/java/bibliotheque/
        └── EmpruntTest.java      # Tests fonctionnels pour Emprunt
```

## Dépannage

- **Erreur de connexion DB** : Vérifiez que Docker Compose est démarré et que les tables existent.
- **Tests échouent** : Assurez-vous que la base de données est accessible sur localhost:3306.
- **Jenkins ne démarre pas** : Vérifiez les ports 8080 et 50000.

## Contribution

1. Forkez le projet.
2. Créez une branche pour vos modifications.
3. Soumettez une pull request.

## Licence

Ce projet est sous licence MIT.
