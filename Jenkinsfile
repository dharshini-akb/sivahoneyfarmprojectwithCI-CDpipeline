pipeline {
    agent any

    environment {
        COMPOSE_PROJECT_NAME = "honeyfarm"
    }

    stages {
        stage('Checkout') {
            steps {
                // Jenkins automatically handles scm checkout if using a Pipeline script from SCM
                checkout scm
            }
        }

        stage('Install Backend Dependencies') {
            steps {
                sh 'cd backend && npm install'
            }
        }

        stage('Install Frontend Dependencies') {
            steps {
                sh 'cd frontend && npm install'
            }
        }

        stage('Build Frontend') {
            steps {
                // This builds the React app before it gets copied into the Nginx Docker image
                sh 'cd frontend && npm run build'
            }
        }

        stage('Build Docker Images') {
            steps {
                echo 'Building Docker Images...'
                sh 'docker-compose build'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying containers...'
                // Using down and up -d ensures a clean restart with the new images
                sh 'docker-compose down'
                sh 'docker-compose up -d'
            }
        }

        stage('Health Check') {
            steps {
                echo 'Verifying deployment...'
                // Wait for services to be ready
                sh 'sleep 15'
                // Check if the health endpoint returns 200 OK
                sh 'curl -f http://localhost:5000/api/health || exit 1'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Completed Successfully!'
        }
        failure {
            echo 'Pipeline Failed. Check logs for details.'
            // Simple rollback strategy: try to restart the last known working state
            // In a more advanced setup, you would tag images with build numbers and roll back to the previous tag
        }
    }
}
