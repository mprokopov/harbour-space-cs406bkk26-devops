pipeline {
    agent any

    tools {
        go '1.27.3'
    }

    triggers {
        pollSCM('H/1 * * * *')
    }

    environment {
      DOCKER_REGISTRY_CREDENTIALS = credentials('docker-registry-credentials')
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
                   sh '''
                    echo "$DOCKER_REGISTRY_CREDENTIALS_PSW" | docker login registry.iximiuz.com \
                        -u "$DOCKER_REGISTRY_CREDENTIALS_USR" --password-stdin
                   '''
                   sh 'docker build . --tag registry.iximiuz.com/myapp'
                   sh 'docker push registry.iximiuz.com/myapp'
            }
        }
        stage('Docker Deployment') {
    steps {
        withCredentials([sshUserPrivateKey(credentialsId: 'docker-ssh-credentials',
                                           keyFileVariable: 'SSH_KEY',
                                           usernameVariable: 'SSH_USER')]) {
            sh '''
                ssh -i "$SSH_KEY" \
                    -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
                    "$SSH_USER@docker" "

                        docker stop myapp || true
                        docker rm myapp || true
                        
                        echo $DOCKER_REGISTRY_CREDENTIALS_PSW | docker login registry.iximiuz.com \
                            -u $DOCKER_REGISTRY_CREDENTIALS_USR --password-stdin && \

                        && docker run --publish 4444:4444 -d --rm --name myapp registry.iximiuz.com/myapp
                    "
            '''
        }
    }
}
    }
}
