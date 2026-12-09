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
                            sh '''
                                export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
                                export PATH="$JAVA_HOME/bin:$PATH"
                                npx -y sonarqube-scanner
                            '''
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

        stage('Cleanup Old Images') {
            steps {
                sh '''
                    docker images render-desk --format "{{.Tag}}" | grep -E '^[0-9]+$' | sort -n | awk 'NR==1{p1=$0;next} NR==2{p2=$0;next} {print p1; p1=p2; p2=$0}' | while IFS= read -r tag; do docker rmi "render-desk:$tag" || true; done
                '''
            }
        }
    }

    post {
        always {
            script {
                def results = []
                if (fileExists('client/allure-results')) {
                    results.add([path: 'client/allure-results'])
                }
                if (fileExists('server/allure-results')) {
                    results.add([path: 'server/allure-results'])
                }
                if (results) {
                    try {
                        allure includeProperties: false, jdk: '', results: results
                    } catch (Exception e) {
                        echo "Allure report failed (build result unchanged): ${e.getMessage()}"
                    }
                } else {
                    echo 'No Allure results found; skipping report'
                }
            }
        }
        success {
            echo "Render Desk build #${env.BUILD_NUMBER} succeeded - image render-desk:${env.BUILD_NUMBER} ready"
        }
        failure {
            echo "Render Desk build #${env.BUILD_NUMBER} failed - check the console output"
        }
    }
}
