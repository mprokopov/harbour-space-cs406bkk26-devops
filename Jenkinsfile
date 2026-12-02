pipeline {
    agent any

    tools {
        go '1.27.3'
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Version') {
            steps {
                sh 'go version'
            }
        }
        stage('Build') {
            steps {
                sh 'go build -o main main.go'
            }
        }
    }
}
