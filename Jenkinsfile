
pipeline {
    agent any

    environment {
        SONAR_TOKEN = credentials('SONAR_TOKEN')
        SONAR_HOST_URL = 'https://sonarcloud.io'
        SONAR_ORG = 'tanseer472'
        SONAR_PROJ_KEY = 'tanseer472_jenkins'
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
                echo 'Code mil gaya!'
            }
        }

        stage('Build & Verify') {
            steps {
                echo 'Build chal raha hai...'
                sh 'ls -la'
            }
        }

        stage('SonarCloud Analysis') {
            steps {
                echo 'SonarCloud analysis started...'

                sh '''
                    sonar-scanner \
                    -Dsonar.projectKey=$SONAR_PROJ_KEY \
                    -Dsonar.organization=$SONAR_ORG \
                    -Dsonar.sources=. \
                    -Dsonar.host.url=$SONAR_HOST_URL \
                    -Dsonar.token=$SONAR_TOKEN
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins pipeline completed!'
        }
        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }
    }
}
