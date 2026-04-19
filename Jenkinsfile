pipeline {
    agent any

    environment {
        PROJECT_ID = "my-gcp-project"
        IMAGE_NAME = "sync-service"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/yourrepo.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build Docker') {
            steps {
                sh 'docker build -t gcr.io/$PROJECT_ID/$IMAGE_NAME:$BUILD_NUMBER .'
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push gcr.io/$PROJECT_ID/$IMAGE_NAME:$BUILD_NUMBER'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                kubectl set image deployment/sync-service \
                sync-service=gcr.io/$PROJECT_ID/$IMAGE_NAME:$BUILD_NUMBER
                '''
            }
        }
    }

    post {
        failure {
            sh 'kubectl rollout undo deployment/sync-service'
        }
    }
}
