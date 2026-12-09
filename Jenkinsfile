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
                script { 
                 docker.withRegistry('https://registry.iximiuz.com', 'docker-registry-credentials') {
                   sh 'docker build . --tag registry.iximiuz.com/myapp'
                   sh 'docker push registry.iximiuz.com/myapp'
                  }
                }
            }
        }
    }
}
