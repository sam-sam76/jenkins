pipeline {
    agent any
    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('Build & test') {
            steps {
                echo 'Building app.py'
                bat 'python app.py'
            }
        }
        stage('Run application') {
            steps {
                bat '"%PYTHON%" app.py'
            }
        }
    }
    post {
        success { echo 'CI Pipeline completed successfully!' }
        failure { echo 'Pipeline failed' }
    }
}
