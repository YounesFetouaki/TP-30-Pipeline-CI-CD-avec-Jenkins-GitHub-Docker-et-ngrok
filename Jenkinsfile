pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'point-of-sale:latest'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Maven') {
            steps {
                dir('POV-JAVA') {
                    // Use mvnw wrapper if available, or just mvn
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
                }
            }
        }

        stage('Test') {
            steps {
                dir('POV-JAVA') {
                    sh './mvnw test'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('POV-JAVA') {
                    script {
                        docker.build("${DOCKER_IMAGE}")
                    }
                }
            }
        }
    }
}
