pipeline {

    agent any

    stages {

        stage('Install Dependencies') {
            steps {
                bat 'call npm install'
            }
        }

        stage('Run Playwright Tests') {
            steps {
                bat 'call npx playwright test-invalid'
            }
        }
    }

    post {

        always {
            echo 'Pipeline execution completed.'
        }

        success {
            echo 'All Playwright tests passed successfully!'
        }

        failure {
            echo 'Playwright tests failed. Please check the console output.'
        }

        cleanup {
            echo 'Cleanup completed.'
        }
    }
}