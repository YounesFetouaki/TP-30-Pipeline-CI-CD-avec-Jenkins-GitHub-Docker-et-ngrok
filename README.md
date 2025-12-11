# TP 30: CI/CD avec Jenkins, GitHub, Docker et Ngrok

## Objectif
Mettre en place un pipeline CI/CD complet pour l'application `POV-JAVA`.

## Prérequis
- Docker & Docker Compose
- Compte GitHub
- Ngrok (optionnel pour les Webhooks locaux)

## Structure du Projet
- `POV-JAVA/`: Application Spring Boot.
- `Jenkinsfile`: Définition du pipeline (Build, Test, Docker).
- `docker-compose.yml`: Configuration pour lancer Jenkins.

## Démarrage Rapide

1.  **Lancer Jenkins** :
    ```bash
    docker-compose up -d
    ```

2.  **Récupérer le mot de passe initial** :
    ```bash
    docker exec jenkins-server cat /var/jenkins_home/secrets/initialAdminPassword
    ```

3.  **Accéder à Jenkins** :
    - URL : [http://localhost:8080](http://localhost:8080)
    - Suivre l'assistant d'installation (Installer les plugins recommandés).

4.  **Créer le Pipeline** :
    - Nouveau Item -> Pipeline.
    - Definition: `Pipeline script from SCM`.
    - Git Repo: (Chemin local ou URL GitHub).
    - Script Path: `Jenkinsfile`.

## Pipeline
Le pipeline exécute les étapes suivantes :
1.  **Build Maven** : Compile l'application.
2.  **Test** : Exécute les tests unitaires via Maven.
3.  **Build Docker** : Construit l'image Docker de l'application.
