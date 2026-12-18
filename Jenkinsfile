pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh 'docker version'
                sh 'skaffold version'
            }
        }

        stage('Validate Skaffold') {
            steps {
                sh 'skaffold diagnose'
            }
        }
    }
}
