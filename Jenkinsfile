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
                bat 'call npx playwright test'
            }
        }
    }

    post {

    always {

        echo 'Pipeline execution completed.'

        archiveArtifacts artifacts: 'playwright-report/**', fingerprint: true

        archiveArtifacts artifacts: 'test-results/**', fingerprint: true
           publishHTML([
            allowMissing: false,
            alwaysLinkToLastBuild: true,
            keepAll: true,
            reportDir: 'playwright-report',
            reportFiles: 'index.html',
            reportName: 'Playwright Report'
        ])
   
   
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