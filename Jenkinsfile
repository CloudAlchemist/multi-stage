pipeline {
    agent any

    stages {
        stage('Dev') {
            steps {
                sh './scripts/dev.sh'
            }
        }
        stage('Test') {
            steps {
                sh './scripts/test.sh'
            }
        }
        stage('Prod') {
            steps {
                sh './scripts/prod.sh'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished (Dev → Test → Prod demo).'
        }
    }
}
