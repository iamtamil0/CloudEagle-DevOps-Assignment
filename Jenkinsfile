pipeline {
  agent any

  environment {
    PROJECT_ID = "cloud-eagle-dev"
    IMAGE = "sync-service"
  }

  stages {

    stage('Checkout') {
      steps { git branch: 'main', url: 'https://github.com/iamtamil0/repo.git' }
    }

    stage('Build') {
      steps { sh 'mvn clean package' }
    }

    stage('Unit Test') {
      steps { sh 'mvn test' }
    }

    stage('Docker Build') {
      steps {
        sh '''
        docker build -t gcr.io/$PROJECT_ID/$IMAGE:$BUILD_NUMBER .
        '''
      }
    }

    stage('Push Image') {
      steps {
        sh '''
        docker push gcr.io/$PROJECT_ID/$IMAGE:$BUILD_NUMBER
        '''
      }
    }

    stage('Deploy QA') {
      when { branch 'qa' }
      steps {
        sh 'kubectl apply -f kubernetes/'
      }
    }

    stage('Deploy Production') {
      when { branch 'main' }

      steps {
        input message: 'Approve Production Deployment?'

        sh '''
        kubectl set image deployment/sync-service \
        sync-service=gcr.io/$PROJECT_ID/$IMAGE:$BUILD_NUMBER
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
