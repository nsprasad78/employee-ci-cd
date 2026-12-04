pipeline {
    agent any

    environment {
        IMAGE_NAME = "company/employee-app"
        CONTAINER_NAME = "employee-app"
        APP_PORT = "8085"
        CONTAINER_PORT = "80"
    }

    stages {

        // Stage 1: Checkout
        stage('Checkout Source Code') {
            steps {
                echo 'Checking out source code from GitHub'

                checkout scm

                sh 'pwd'
                sh 'ls -la'
            }
        }

        // Stage 2: Project validation
        stage('Validate Project Structure') {
            steps {
                echo 'Validating project structure'

                sh '''
                    test -d app
                    echo "Application directory exists"
                '''
            }
        }

        // Stage 3: Required files
        stage('Verify Required Files') {
            steps {
                echo 'Checking required project files'

                sh '''
                    test -f app/index.html
                    test -f Dockerfile
                    test -f .dockerignore
                    test -f Jenkinsfile

                    echo "All required files are available"
                '''
            }
        }

        // Stage 4: Docker build
        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                sh """
                    docker build -t ${IMAGE_NAME}:latest .
                """
            }
        }

        // Stage 5: Image tagging
        stage('Tag Docker Image') {
            steps {
                echo 'Tagging Docker image'

                sh """
                    docker tag ${IMAGE_NAME}:latest ${IMAGE_NAME}:build-${BUILD_NUMBER}
                """
            }
        }

        // Stage 6: Verify image
        stage('Verify Docker Image') {
            steps {
                sh """
                    docker images ${IMAGE_NAME}
                    docker image inspect ${IMAGE_NAME}:build-${BUILD_NUMBER}
                """
            }
        }

        // Stage 7: Deploy application
        stage('Deploy Application') {
            steps {
                echo 'Deploying employee application'

                sh """
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                    --name ${CONTAINER_NAME} \
                    --restart unless-stopped \
                    -p ${APP_PORT}:${CONTAINER_PORT} \
                    ${IMAGE_NAME}:build-${BUILD_NUMBER}
                """
            }
        }

        // Stage 8: Health check
        stage('Deployment Verification') {
            steps {
                echo 'Checking application deployment'

                sh """
                    docker ps
                    docker inspect ${CONTAINER_NAME}
                    docker logs --tail 20 ${CONTAINER_NAME}

                    for i in \$(seq 1 15); do
                        if curl -fsS http://localhost:${APP_PORT} > /dev/null; then
                            echo "Application is accessible"
                            exit 0
                        fi

                        echo "Waiting for application..."
                        sleep 2
                    done

                    echo "Application health check failed"
                    exit 1
                """
            }
        }
    }

    post {
        success {
            echo 'CI/CD PIPELINE COMPLETED SUCCESSFULLY'
            echo 'Employee application deployed successfully'
        }

        failure {
            echo 'CI/CD PIPELINE FAILED'
            echo 'Check Jenkins console output'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
