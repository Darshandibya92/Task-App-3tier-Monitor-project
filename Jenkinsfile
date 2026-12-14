pipeline {
    agent any

    tools {
        git 'Default'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Images') {
            steps {
                sh 'docker compose build backend frontend'
            }
        }

        stage('Deploy Stack') {
            steps {
                sh 'docker compose up -d --remove-orphans'
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                  sleep 5
                  curl -sf http://localhost/api/health | grep -q "healthy"
                '''
            }
        }
    }

    post {
        success {
            echo "3-tier deployment and health check succeeded."
        }
        failure {
            echo "Deployment failed. Check container logs with: docker compose logs -f"
        }
    }
}
