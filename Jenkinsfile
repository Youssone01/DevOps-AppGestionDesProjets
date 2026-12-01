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
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "$DOCKER_USER/gestion-backend:latest"
                        docker push "$DOCKER_USER/gestion-frontend:latest"
                        docker logout
                    '''
                }
            }
        }
    }
}
