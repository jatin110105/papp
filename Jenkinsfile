pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
        IMAGE_NAME  = "yourdockerhubusername/jatin-nginx-app"
        IMAGE_TAG   = "${BUILD_NUMBER}"
        CONTAINER_NAME = "jatin-nginx-container"
    }

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Checkout Source Code') {
            steps {
                git branch: 'main', url: 'https://github.com/yourusername/your-repo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh 'docker push $IMAGE_NAME:$IMAGE_TAG'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f $CONTAINER_NAME || true
                    docker run -d --name $CONTAINER_NAME -p 8080:80 $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Verify Website') {
            steps {
                sh 'sleep 5'
                sh 'curl -s http://localhost:8080 | grep "Jatin Kumar"'
            }
        }
    }

    post {
        success {
            echo 'Deployment successful — site verified on port 8080.'
        }
        failure {
            echo 'Pipeline failed — check logs above.'
        }
    }
}