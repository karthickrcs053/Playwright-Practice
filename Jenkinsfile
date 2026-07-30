pipeline {

    agent any

    parameters {

    choice(
        name: 'BROWSER',
        choices: ['chromium', 'firefox', 'webkit'],
        description: 'Select the browser'
    )

}

    environment {

    

    TEST_ENV = "QA"

    TEAM = "Automation"

}



    stages {

        stage('Install Dependencies') {
            steps {
                bat 'call npm install'
            }
        }

        stage('Jenkins Environment') {

    steps {

        bat 'echo Build Number: %BUILD_NUMBER%'
        bat 'echo Job Name: %JOB_NAME%'
        bat 'echo Workspace: %WORKSPACE%'
        bat 'echo Node Name: %NODE_NAME%'

    }

}

stage('Custom Variables') {

    steps {

        bat 'echo Browser: %BROWSER%'
        bat 'echo Environment: %TEST_ENV%'
        bat 'echo Team: %TEAM%'

    }

}

stage('Run Playwright Tests') {
    steps {
        bat 'call npx playwright test --project=%BROWSER%'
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