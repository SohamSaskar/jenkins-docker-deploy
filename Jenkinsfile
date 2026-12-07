pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t myapp:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker stop myapp-container || true
                    docker rm myapp-container || true
                    docker run -d --name myapp-container -p 8082:80 myapp:latest
                '''
            }
        }
    }
}
