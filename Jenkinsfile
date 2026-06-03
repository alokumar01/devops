pipeline {
  agent any

  stages {

    stage('Build Image') {
      steps {
        sh 'docker build -t aalokumar01/my-node-app:v1 .'
      }
    }

    stage('DockerHub Login') {
      steps {
          withCredentials([usernamePassword(
            credentialsId: 'dockerhub-creds',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
      )]) {
          sh '''
            echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
          '''
        }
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