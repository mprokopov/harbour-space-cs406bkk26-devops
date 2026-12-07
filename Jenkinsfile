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
                ssh -i "$KEYFILE" \
                            -o StrictHostKeyChecking=accept-new \
                            -o IdentitiesOnly=yes \
                            "$SSH_USER@target" '
                                sudo systemctl stop app.service || true
                            ' &&
                scp -i "$KEYFILE" \
                    -o StrictHostKeyChecking=accept-new \
                    -o IdentitiesOnly=yes \
                    ./main "$SSH_USER@target:" &&
                
                scp -i "$KEYFILE" \
                    -o StrictHostKeyChecking=accept-new \
                    -o IdentitiesOnly=yes \
                    ./app.service "$SSH_USER@target:/tmp/app.service"
                '''                  
             }
            }
        }
        stage('Run') {
            steps {
                withCredentials([
                    sshUserPrivateKey(credentialsId: 'my-ssh-key-id',
                                      keyFileVariable: 'KEYFILE',
                                      usernameVariable: 'SSH_USER')
                ]) {
                    sh '''
                        ssh -i "$KEYFILE" \
                            -o StrictHostKeyChecking=accept-new \
                            -o IdentitiesOnly=yes \
                            "$SSH_USER@target" '
                                sudo cp /tmp/app.service /etc/systemd/system/app.service &&
                                sudo systemctl daemon-reload &&
                                sudo systemctl enable app.service &&
                                sudo systemctl restart app.service &&
                                sudo systemctl status app.service
                            '
                    '''
                }
            }
        }
    }
}
