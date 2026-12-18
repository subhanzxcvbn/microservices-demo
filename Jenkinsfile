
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

        stage('Build and Push Images') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login \
                            --username "$DOCKERHUB_USER" \
                            --password-stdin

                        skaffold build \
                            --default-repo docker.io/$DOCKERHUB_USER \
                            --push

                        docker logout
                    '''
                }
            }
        }
    }
}
