pipeline {
    agent any

    environment {
        SONAR_HOST_URL = 'https://sonarcloud.io'
        SONAR_ORG = 'tanseer-abbas'
        SONAR_PROJ_KEY = 'Tanseer-Abbas_Jenkins'
        IMAGE_NAME = 'jenkins-nginx-app'
        CONTAINER_NAME = 'jenkins-nginx-container'
        HOST_PORT = '8080'
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
                echo 'Code checkout successful!'
            }
        }

        stage('Build & Verify') {
            steps {
                echo 'Build and verification started...'
                sh 'ls -la'
            }
        }

        stage('SonarCloud Analysis') {
            steps {
                echo 'SonarCloud analysis started...'

                withCredentials([
                    string(
                        credentialsId: 'SONAR_TOKEN',
                        variable: 'SONAR_TOKEN'
                    )
                ]) {
                    sh '''
                        export NODE_OPTIONS="--max-old-space-size=256"
                        sonar-scanner \
                          -Dsonar.projectKey=$SONAR_PROJ_KEY \
                          -Dsonar.organization=$SONAR_ORG \
                          -Dsonar.sources=. \
                          -Dsonar.host.url=$SONAR_HOST_URL \
                          -Dsonar.token=$SONAR_TOKEN \
                          -Dsonar.exclusions=**/*.js,**/*.jsx,**/*.ts,**/*.tsx,**/*.css,**/*.scss \
                          -Dsonar.javascript.node.timeout=120000
                    '''
                }
            }
        }

        stage('Build & Deploy Docker') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest .
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:80 --restart unless-stopped ${IMAGE_NAME}:latest
                    docker ps --filter "name=${CONTAINER_NAME}"
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Jenkins pipeline completed! Deployed on port ${HOST_PORT}."
        }
        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }
    }
}
