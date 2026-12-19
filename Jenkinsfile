pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        REGISTRY   = '192.168.100.20:5000'
        IMAGE_NAME = 'frontend'
        IMAGE_TAG  = "${BUILD_NUMBER}"
        SONAR_HOST = 'http://192.168.100.20:9000'
    }

    stages {

        stage('1. Récupération du code') {
            steps {
                checkout scm
            }
        }

        stage('2. Analyse SonarQube') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                    /opt/sonar-scanner/bin/sonar-scanner \
                      -Dsonar.projectKey=boutique \
                      -Dsonar.projectName="Boutique L3 TDSI" \
                      -Dsonar.host.url=$SONAR_HOST \
                      -Dsonar.login=$SONAR_TOKEN \
                      -Dsonar.sources=src \
                      -Dsonar.exclusions=**/vendor/**,**/*.pb.go,**/node_modules/** \
                      -Dsonar.java.binaries=. \
                      -Dsonar.scm.disabled=true
                    '''
                }
            }
        }

        stage('3. Build image Docker') {
            steps {
                dir('src/frontend') {
                    sh 'docker build -t $REGISTRY/$IMAGE_NAME:$IMAGE_TAG .'
                }
            }
        }

        stage('4. Scan Trivy') {
            steps {
                sh '''
                docker run --rm \
                  -v /var/run/docker.sock:/var/run/docker.sock \
                  -v /tmp/trivy-cache:/root/.cache/trivy \
                  aquasec/trivy:latest image \
                  --scanners vuln,secret \
                  --severity HIGH,CRITICAL \
                  --exit-code 0 \
                  $REGISTRY/$IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('5. Push vers le registre') {
            steps {
                sh 'docker push $REGISTRY/$IMAGE_NAME:$IMAGE_TAG'
            }
        }
    }

    post {
        always {
            sh 'docker container prune -f || true'
        }
        success {
            echo 'Pipeline réussi'
        }
        failure {
            echo 'Pipeline en échec, voir la console'
        }
    }
}
