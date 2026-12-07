pipeline {
    agent any

    stages {
        stage('Clone & Verify') {
            steps {
                echo 'Code pulled from GitHub successfully!'
                sh 'ls -la'
            }
        }
        stage('Build') {
            steps {
                echo 'Building project from GitHub...'
                sh 'sleep 2'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deployment complete!'
            }
        }
    }
}
