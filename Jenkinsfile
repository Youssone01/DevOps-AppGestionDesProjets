pipeline {
    agent any

    environment {
        DOCKER_USER = 'yassine013'
    }

    stages {
        stage('Build Backend') {
            steps {
                sh 'mvn -f backend/pom.xml clean compile -DskipTests'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=DevOps-AppGestionDesProjets \
                            -Dsonar.projectName=DevOps-AppGestionDesProjets \
                            -Dsonar.sources=backend/src/main/java \
                            -Dsonar.java.binaries=backend/target/classes \
                            -Dsonar.sourceEncoding=UTF-8
                        """
                    }
                }
            }
        }

        stage('QualityGate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Frontend') {
            steps {
                sh 'docker build -t $DOCKER_USER/gestion-frontend:latest ./frontend'
            }
        }

        stage('Build Backend Docker') {
            steps {
                sh 'docker build -t $DOCKER_USER/gestion-backend:latest ./backend'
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
