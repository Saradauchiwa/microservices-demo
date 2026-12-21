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

        // Tests unitaires Go du frontend + mesure de couverture (envoyée à SonarQube)
        stage('2. Tests unitaires') {
            steps {
                sh '''
                docker run --rm \
                  --volumes-from jenkins \
                  -v go-mod-cache:/go/pkg/mod \
                  -w $WORKSPACE/src/frontend \
                  -e GOTOOLCHAIN=local -e CGO_ENABLED=0 \
                  golang:1.27.0-alpine \
                  go test -v -coverprofile=coverage.out ./...
                '''
            }
        }

        // La quality gate bloque le pipeline si SonarQube juge la qualité insuffisante
        stage('3. Analyse SonarQube') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                    /opt/sonar-scanner/bin/sonar-scanner \
                      -Dsonar.projectKey=boutique \
                      -Dsonar.projectName="Boutique L3 TDSI" \
                      -Dsonar.host.url=$SONAR_HOST \
                      -Dsonar.login=$SONAR_TOKEN \
                      -Dsonar.sources=src \
                      -Dsonar.exclusions=**/vendor/**,**/*.pb.go,**/node_modules/**,**/*_test.go \
                      -Dsonar.tests=src \
                      -Dsonar.test.inclusions=**/*_test.go \
                      -Dsonar.java.binaries=. \
                      -Dsonar.scm.disabled=true \
                      -Dsonar.go.coverage.reportPaths=src/frontend/coverage.out \
                      -Dsonar.qualitygate.wait=true \
                      -Dsonar.qualitygate.timeout=300
                    '''
                }
            }
        }

        stage('4. Build image Docker') {
            steps {
                dir('src/frontend') {
                    sh 'docker build -t $REGISTRY/$IMAGE_NAME:$IMAGE_TAG .'
                }
            }
        }

        stage('5. Scan Trivy') {
            steps {
                // Rapport HTML complet (HIGH + CRITICAL), consultable dans Jenkins
                sh '''
                docker run --rm \
                  -v /var/run/docker.sock:/var/run/docker.sock \
                  -v /var/lib/trivy-cache:/root/.cache/trivy \
                  aquasec/trivy:latest image --quiet --skip-version-check \
                  --scanners vuln,secret \
                  --severity HIGH,CRITICAL \
                  --format template --template "@/contrib/html.tpl" \
                  $REGISTRY/$IMAGE_NAME:$IMAGE_TAG > trivy-report.html
                '''
                // Barrière de sécurité : le pipeline s'arrête si une faille CRITICAL est trouvée
                sh '''
                docker run --rm \
                  -v /var/run/docker.sock:/var/run/docker.sock \
                  -v /var/lib/trivy-cache:/root/.cache/trivy \
                  aquasec/trivy:latest image --skip-db-update --skip-version-check \
                  --scanners vuln,secret \
                  --severity CRITICAL \
                  --exit-code 1 \
                  $REGISTRY/$IMAGE_NAME:$IMAGE_TAG
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'trivy-report.html', allowEmptyArchive: true
                    publishHTML(target: [
                        reportName: 'Rapport Trivy',
                        reportDir: '.',
                        reportFiles: 'trivy-report.html',
                        keepAll: true,
                        alwaysLinkToLastBuild: true,
                        allowMissing: true
                    ])
                }
            }
        }

        stage('6. Push vers le registre') {
            steps {
                sh 'docker push $REGISTRY/$IMAGE_NAME:$IMAGE_TAG'
            }
        }

        stage('7. Déploiement Helm sur k3s') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig-k3s', variable: 'KUBECONFIG')]) {
                    sh '''
                    helm upgrade --install boutique ./helm-chart \
                      --namespace boutique \
                      --set frontend.image=$REGISTRY/$IMAGE_NAME:$IMAGE_TAG \
                      --wait --timeout 10m
                    kubectl get pods -n boutique
                    helm history boutique -n boutique
                    '''
                }
            }
        }

        // Tests d'intégration : on vérifie que les microservices déployés fonctionnent ENSEMBLE
        // (frontend -> catalogue, devises, panier). Un test qui échoue rend le build rouge.
        stage("8. Tests d'intégration") {
            steps {
                sh '''
                URL=http://192.168.100.40:30080
                echo "Test 1 : la page d'accueil répond et affiche le catalogue"
                curl -sf --retry 5 --retry-delay 5 -o accueil.html $URL/
                grep -q "Sunglasses" accueil.html

                echo "Test 2 : la page d'un produit s'affiche (service catalogue + devises)"
                curl -sf $URL/product/OLJCESPC7Z | grep -q "Sunglasses"

                echo "Test 3 : ajout d'un produit au panier (service panier + Redis)"
                curl -sf -c cookies.txt -b cookies.txt -o /dev/null $URL/
                curl -sf -c cookies.txt -b cookies.txt -o /dev/null \
                  -X POST -d "product_id=OLJCESPC7Z&quantity=1" $URL/cart
                curl -sf -b cookies.txt $URL/cart | grep -q "Sunglasses"

                echo "Tests d'intégration réussis"
                '''
            }
        }
    }

    post {
        always {
            sh '''
            docker rmi $REGISTRY/$IMAGE_NAME:$IMAGE_TAG || true
            docker container prune -f || true
            docker image prune -f || true
            '''
        }
        success {
            echo 'Pipeline réussi'
        }
        failure {
            echo 'Pipeline en échec, voir la console'
        }
    }
}
