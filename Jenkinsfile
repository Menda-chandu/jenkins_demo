pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Running build step...'
                sh 'echo Build executed'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'echo Tests executed'
            }
        }
    }
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
