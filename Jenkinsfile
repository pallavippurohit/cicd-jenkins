
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'cicd-jenkins'
        DOCKERHUB_USER = 'pallavippurohit'
        CONTAINER_NAME = 'cicd-jenkins'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/pallavippurohit/cicd-jenkins.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $DOCKERHUB_USER/$IMAGE_NAME:$BUILD_NUMBER .
                    docker tag $DOCKERHUB_USER/$IMAGE_NAME:$BUILD_NUMBER \
                        $DOCKERHUB_USER/$IMAGE_NAME:latest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login \
                            -u "$DH_USER" --password-stdin

                        docker push $DOCKERHUB_USER/$IMAGE_NAME:$BUILD_NUMBER
                        docker push $DOCKERHUB_USER/$IMAGE_NAME:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker pull $DOCKERHUB_USER/$IMAGE_NAME:$BUILD_NUMBER

                    docker rm -f $CONTAINER_NAME || true

                    docker run -d \
                        --name $CONTAINER_NAME \
                        --restart unless-stopped \
                        -p 80:80 \
                        $DOCKERHUB_USER/$IMAGE_NAME:$BUILD_NUMBER
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    for i in 1 2 3 4 5; do
                        if curl -fsS http://localhost/; then
                            echo "Deployment successful"
                            exit 0
                        fi
                        sleep 5
                    done

                    echo "Deployment verification failed"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check Jenkins console output.'
        }
    }
}

