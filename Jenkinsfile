pipeline {
    agent none

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        // Replace these four placeholder values (inside the quotes only)
        GITHUB_REPOSITORY_URL   = 'https://github.com/Shaheenshoukath/Project_Company_website.git'
        DOCKERHUB_USERNAME      = 'shaheenshoukath'
        DOCKERHUB_REPOSITORY    = 'company-website'
        DOCKERHUB_CREDENTIAL_ID = 'DOCKERHUB_CREDENTIAL_ID'

        IMAGE_NAME     = "${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}"
        IMAGE_TAG      = "${BUILD_NUMBER}"
        CONTAINER_NAME = 'company-website'
        HOST_PORT      = '9090'
    }

    stages {
        stage('Build and Push') {
            agent { label 'build-server' }
            stages {
                stage('Fetch Repository') {
                    steps {
                        // Change 'main' if your default branch has another name
                        git branch: 'main', url: env.GITHUB_REPOSITORY_URL
                    }
                }
                stage('Build Image') {
                    steps {
                        sh 'docker build -t "$IMAGE_NAME:$IMAGE_TAG" -t "$IMAGE_NAME:latest" .'
                    }
                }
                stage('Push Image') {
                    steps {
                        withCredentials([usernamePassword(
                            credentialsId: env.DOCKERHUB_CREDENTIAL_ID,
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_TOKEN')]) {
                            sh '''
                                echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                                docker push "$IMAGE_NAME:$IMAGE_TAG"
                                docker push "$IMAGE_NAME:latest"
                            '''
                        }
                    }
                }
            }
            post {
                always {
                    sh 'docker logout || true'
                }
            }
        }

        stage('Deploy') {
            agent { label 'deploy-server' }
            stages {
                stage('Pull Image') {
                    steps {
                        withCredentials([usernamePassword(
                            credentialsId: env.DOCKERHUB_CREDENTIAL_ID,
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_TOKEN')]) {
                            sh '''
                                echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                                docker pull "$IMAGE_NAME:$IMAGE_TAG"
                            '''
                        }
                    }
                }
                stage('Remove Old Container') {
                    steps {
                        sh '''
                            docker stop "$CONTAINER_NAME" || true
                            docker rm "$CONTAINER_NAME" || true
                        '''
                    }
                }
                stage('Run New Container') {
                    steps {
                        sh '''
                            docker run -d \
                              --name "$CONTAINER_NAME" \
                              --restart unless-stopped \
                              -p "$HOST_PORT:80" \
                              "$IMAGE_NAME:$IMAGE_TAG"
                        '''
                    }
                }
                stage('Verify Deployment') {
                    steps {
                        sh '''
                            for attempt in 1 2 3 4 5 6 7 8 9 10; do
                              if curl -fsS "http://localhost:$HOST_PORT" | grep -q "Company Landing Page"; then
                                echo "Deployment verified"
                                exit 0
                              fi
                              sleep 3
                            done
                            echo "Deployment verification failed"
                            docker logs "$CONTAINER_NAME"
                            exit 1
                        '''
                    }
                }
            }
            post {
                always {
                    sh 'docker logout || true'
                }
            }
        }
    }
}
