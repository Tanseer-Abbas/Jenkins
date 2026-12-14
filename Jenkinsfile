pipeline {
    agent any

    environment {
        SONAR_HOST_URL = 'https://sonarcloud.io'
        SONAR_ORG = 'tanseer-abbas'
        SONAR_PROJ_KEY = 'Tanseer-Abbas_Jenkins'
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
