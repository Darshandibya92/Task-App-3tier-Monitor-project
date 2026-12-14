pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('Build & Start Containers') {
            steps {
                sh 'docker compose down --remove-orphans || true'
                sh 'docker compose build'
                sh 'docker compose up -d'
            } 
        }
        stage('Verify Containers') {
            steps {
                sh 'docker compose ps'
            }
        }
    }

    post {
        success {
            echo 'Deployment successful!'
        }
        failure {
            echo 'Deployment failed. Check console log.'
        }
    }
}
