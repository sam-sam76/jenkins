pipeline {
    agent any
    stages {
        stage('Checkout Source Code') {
            steps {
                echo 'Pulling code from Git repository...'
                checkout scm
            }
        }
        stage('Build & Execute Script') {
            steps {
                echo 'Running app.py'
                bat 'python app.py'
            }
        }
        stage('Code Stability Check') {
            steps {
                echo 'Verifying pipeline execution...'
                bat 'echo "Python script executed successfully!"'
            }
        }
    }
    post {
        success { echo 'CI Pipeline completed successfully!' }
        failure { echo 'Pipeline failed' }
    }
}
