pipeline {
    agent any

    tools {
        go '1.27.3'
    }

    triggers {
        pollSCM('H/1 * * * *')
    }

    stages {
        stage('Version') {
            steps {
                sh 'go version'
            }
        }
        stage('Unit testing') {
            steps {
                sh 'go test ./...'
            }
        }
        stage('Build') {
            steps {
                sh 'go build -o main main.go'
            }
        }
        stage('Docker Image Build and Push') {
            steps {     
                   sh 'docker build . --tag ttl.sh/myapp'
                   sh 'docker push ttl.sh/myapp'
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
              withKubeConfig([credentialsId: 'kubernetes-token', serverUrl: 'https://kubernetes:6443']) {
               sh 'kubectl apply --overwrite=true -f pod.yaml'
             }
           }
       }
    }
}
