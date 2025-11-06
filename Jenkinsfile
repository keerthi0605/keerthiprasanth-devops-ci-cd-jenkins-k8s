pipeline {
  agent any
  environment {
    REGISTRY = 'YOUR_REGISTRY/demo-app'
    IMAGE_TAG = "${env.BUILD_NUMBER}"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build') {
      steps { sh 'docker build -t $REGISTRY:$IMAGE_TAG ./docker' }
    }
    stage('Test') {
      steps { sh 'python3 -m pyflakes docker/app.py || true' }
    }
    stage('Push') {
      steps {
        sh 'echo "docker login ..."'
        sh 'docker push $REGISTRY:$IMAGE_TAG || true'
      }
    }
    stage('Deploy - Helm') {
      steps {
        sh '''helm upgrade --install demo-app ./helm -n demo --create-namespace                       --set image.repository=$REGISTRY                       --set image.tag=$IMAGE_TAG'''
      }
    }
  }
}
