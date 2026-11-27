pipeline {
    agent any

    environment {
        APP_IMAGE = 'python-jenkins-app'
        APP_TAG   = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Fetching source code from repository...'
                checkout scm
            }
        }

        stage('Unit Tests (Local Environment)') {
            steps {
                echo 'Installing dependencies and running pytest...'
                // Default is for Linux/Unix Jenkins Agents:
                sh '''
                    python3 -m venv venv || python -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                    pytest -v
                '''

                // NOTE FOR WINDOWS JENKINS AGENTS:
                // If your Jenkins runs on Windows without WSL/Bash, use 'bat' instead:
                /*
                bat '''
                    python -m venv venv
                    call venv\\Scripts\\activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                    pytest -v
                '''
                */
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image: ${APP_IMAGE}:${APP_TAG}..."
                sh "docker build -t ${APP_IMAGE}:${APP_TAG} -t ${APP_IMAGE}:latest ."

                // For Windows Jenkins:
                // bat "docker build -t %APP_IMAGE%:%APP_TAG% -t %APP_IMAGE%:latest ."
            }
        }

        stage('Test inside Container') {
            steps {
                echo 'Running unit tests inside the Docker container...'
                sh "docker run --rm ${APP_IMAGE}:${APP_TAG} pytest -v"

                // For Windows Jenkins:
                // bat "docker run --rm %APP_IMAGE%:%APP_TAG% pytest -v"
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                echo 'Deploying container using Docker Compose...'
                sh 'docker compose down || true'
                sh 'docker compose up -d'

                // For Windows Jenkins:
                // bat "docker compose down"
                // bat "docker compose up -d"
            }
        }

        stage('Health Check') {
            steps {
                echo 'Verifying application health check endpoint...'
                sh '''
                    sleep 3
                    curl -f http://localhost:5000/health || exit 1
                '''

                // For Windows Jenkins:
                // bat "curl -f http://localhost:5000/health"
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution finished.'
        }
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Please review the build console output for details.'
        }
    }
}
