pipeline {
  agent any

  stages {

    stage('Build Image') {
      steps {
        sh 'docker build -t aalokumar01/my-node-app:v1 .'
      }
    }

    stage('Push Image') {
      steps {
        sh 'docker push aalokumar01/my-node-app:v1'
      }
    }

    stage('Deploy') {
      steps {
        sh 'kubectl apply -f deployment.yaml'
      }
    }

  }
}