pipeline {
    agent any

    environment {
        DOCKER_USER = 'yassine013'
    }

    stages {
        stage('Build Backend') {
            steps {
                sh 'docker build -t $DOCKER_USER/gestion-backend:latest ./backend'
            }
        }

        stage('Build Frontend') {
            steps {
                sh 'docker build -t $DOCKER_USER/gestion-frontend:latest ./frontend'
            }
        }

        stage('Push Docker Hub') {
            steps {
                sh 'docker push $DOCKER_USER/gestion-backend:latest'
                sh 'docker push $DOCKER_USER/gestion-frontend:latest'
            }
        }
    }
}
