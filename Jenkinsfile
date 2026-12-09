pipeline {
    agent any

    environment {
        PATH = "/opt/homebrew/bin:/Applications/Docker.app/Contents/Resources/bin:/usr/local/bin:${env.HOME}/.docker/bin:${env.PATH}"
    }

    stages {
        stage('Install Dependencies') {
            steps {
                sh 'node --version'
                sh 'npm --version'
                sh 'npm ci'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def sonarUp = sh(script: 'curl -sf http://localhost:9000/api/system/status > /dev/null', returnStatus: true) == 0
                    if (sonarUp) {
                        withSonarQubeEnv('SonarQube-Local') {
                            sh 'npx -y -p sonarqube-scanner sonar-scanner'
                        }
                    } else {
                        echo 'SonarQube is not running on localhost:9000; skipping SonarQube analysis'
                    }
                }
            }
        }

        stage('Docker Image Build') {
            steps {
                sh 'docker build -t render-desk:${BUILD_NUMBER} .'
                sh 'docker tag render-desk:${BUILD_NUMBER} render-desk:latest'
            }
        }
    }

    post {
        success {
            echo "Render Desk build #${env.BUILD_NUMBER} succeeded - image render-desk:${env.BUILD_NUMBER} ready"
        }
        failure {
            echo "Render Desk build #${env.BUILD_NUMBER} failed - check the console output"
        }
    }
}
