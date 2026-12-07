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
        stage('Deploy') {
            steps {                
              withCredentials([
                sshUserPrivateKey(credentialsId: 'my-ssh-key-id',
                              keyFileVariable: 'KEYFILE',
                              usernameVariable: 'SSH_USER')
             ]) {
              sh '''
                ansible-playbook --inventory hosts.ini --private-key=$KEYFILE --user=$SSH_USER playbook.yml
                '''                  
             }
            }
        }
    }
}
