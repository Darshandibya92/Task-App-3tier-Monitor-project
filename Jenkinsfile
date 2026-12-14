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
                sh 'sudo docker compose build'
            } 
        }
    }
}
