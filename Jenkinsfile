
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'anuraaag007/flask-mysql-notes'
        DOCKER_CREDENTIALS_ID = 'dockerhub-creds'
        SSH_CREDENTIALS_ID = 'flask-ec2-ssh'
        APP_SERVER_IP = '172.31.14.213'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKER_CREDENTIALS_ID}",
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Flask EC2') {
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: "${SSH_CREDENTIALS_ID}",
                    keyFileVariable: 'SSH_KEY',
                    usernameVariable: 'SSH_USER'
                )]) {
                    sh '''
                        ssh -i "$SSH_KEY" \
                            -o StrictHostKeyChecking=accept-new \
                            "$SSH_USER@${APP_SERVER_IP}" \
                            'cd /home/ubuntu/flask-mysql-project && sudo docker compose pull app && sudo docker compose up -d --no-build app && sudo docker compose ps'
                    '''
                }
            }
        }

        stage('Verify Application') {
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: "${SSH_CREDENTIALS_ID}",
                    keyFileVariable: 'SSH_KEY',
                    usernameVariable: 'SSH_USER'
                )]) {
                    sh '''
                        ssh -i "$SSH_KEY" \
                            -o StrictHostKeyChecking=accept-new \
                            "$SSH_USER@${APP_SERVER_IP}" \
                            'curl -fsS http://localhost:5000/health'
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Flask MySQL application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
