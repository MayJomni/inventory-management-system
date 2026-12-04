pipeline {
    agent any

    environment {
        FRONTEND_IMAGE = 'mayjomni/inventory-frontend'
        BACKEND_IMAGE = 'mayjomni/inventory-backend'
        IMAGE_TAG = '1.0'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Frontend') {
            steps {
                echo 'Building Angular frontend'
                sh 'docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} ./frontend'
            }
        }

        stage('Build Backend') {
            steps {
                echo 'Building Spring Boot backend'
                sh 'docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} ./backend'
            }
        }

        stage('Push Images') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin
                        docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                        docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying with Docker Compose'
                sh 'docker compose -p inventory-management-system up -d'
            }
        }

        stage('Monitoring') {
            steps {
                echo 'Starting Prometheus and Grafana'
                sh 'docker compose -p inventory-management-system -f docker-compose.monitoring.yml up -d --build'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the logs.'
        }
    }
}
