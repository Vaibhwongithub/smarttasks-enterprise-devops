pipeline {
    agent any

    environment {
        ACR_NAME = "youracrname"
        IMAGE = "smarttasks"
    }

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/Vaibhawongithub/smarttasks-enterprise-devops.git'
            }
        }

        stage('Build Image') {
            steps {
                sh "docker build -t $ACR_NAME.azurecr.io/$IMAGE:latest ."
            }
        }

        stage('Login ACR') {
            steps {
                sh "az acr login --name $ACR_NAME"
            }
        }

        stage('Push Image') {
            steps {
                sh "docker push $ACR_NAME.azurecr.io/$IMAGE:latest"
            }
        }

        stage('Deploy') {
            steps {
                sh "kubectl apply -f k8s/"
            }
        }
    }
}