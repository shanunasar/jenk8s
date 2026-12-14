pipeline {
    agent any

    environment {
        DOCKER_USER = 'shanu24'
        IMAGE_NAME = 'jenk8s'
    }

    stages {
        stage('Build Docker Image') {
            steps {
                bat '''
                    docker build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        echo(%DOCKER_TOKEN%| docker login -u "%DOCKER_USERNAME%" --password-stdin
                        if errorlevel 1 exit /b 1

                        docker push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([file(
                    credentialsId: 'kubeconfig',
                    variable: 'KUBECONFIG'
                )]) {
                    bat '''
                        kubectl get nodes
                        if errorlevel 1 exit /b 1

                        kubectl set image deployment/jenkins-demo1 nginx=%DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1

                        kubectl rollout status deployment/jenkins-demo1 --timeout=180s
                    '''
                }
            }
        }
    }

    post {
        always {
            bat returnStatus: true, script: 'docker logout'
        }
    }
}
