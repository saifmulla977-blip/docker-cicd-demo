pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/saifmulla977-blip/docker-cicd-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t docker-cicd-demo:v1 .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f docker-cicd-demo-container || true'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d --name docker-cicd-demo-container -p 8081:80 docker-cicd-demo:v1'
            }
        }
    }

    post {
        success {
            echo '🚀 Deployment Successful!'
        }

        failure {
            echo '❌ Deployment Failed!'
        }
    }
}
