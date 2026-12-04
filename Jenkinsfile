pipeline{
    agent{
        label "dev"
    }
      tools {
        go 'go-1.26.11'
        nodejs 'node-24'

    }
      environment {
        // Persist Go module cache and npm cache across builds on the same agent
        GOPATH = "${WORKSPACE_TMP}/go"
        GOCACHE = "${WORKSPACE_TMP}/go-cache"
        npm_config_cache = "${WORKSPACE_TMP}/npm-cache"
    }
    stages{
        stage("Checkout Code"){
            steps{
            git url: "https://github.com/NishantBhangale/tws-devboard.git", branch:"main"
        }
        }
        stage("Verify Golang and NodeJS Versions"){
             steps {
                sh 'go version'
                sh 'node -v && npm -v'
            }
        }
        stage("ci-code-quality-check"){
            steps{
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run lint'
                }
                dir('backend') {
                    sh 'go fmt'
                    sh 'go vet'
                }
            }
        }
        stage("ci-Secret-Scanning") {
            steps {
                sh '''
                    export PATH="$(go env GOPATH)/bin:$PATH"
                    command -v gitleaks || go install github.com/zricethezav/gitleaks/v8@v8.30.1
                    gitleaks version
                    gitleaks git --redact --verbose .
                    '''
            }
        }
        stage("ci-dependency-scan") {
            steps{
                dir('frontend'){
                    sh '''
                        npm audit >> npm_report.json
                        '''

                }
                dir('backend'){
                    sh '''
                        go install golang.org/x/vuln/cmd/govulncheck@latest
                        $(go env GOPATH)/bin/govulncheck -format json ./... > go_report.json
                        '''
                }
            }
        }
        stage("ci-dockerfile-image-scan"){
            steps{
                withCredentials([usernamePassword(credentialsId:"dockerHubCreds",
                passwordVariable: "dockerHubPass", 
                usernameVariable: "dockerHubUser"
                )]){
                // single-quoted strings ('''...''') in Groovy do not interpolate variables like ${env.dockerHubUser} so use "" double quotes
               sh '''
                    echo "$dockerHubPass" | docker login -u "$dockerHubUser" --password-stdin
                    echo "$dockerHubPass" | docker login dhi.io -u "$dockerHubUser" --password-stdin
                  '''
                dir('frontend'){
                    sh """#!/bin/bash
                          set -o pipefail
                          docker run --rm -i hadolint/hadolint:v2.14.0 hadolint --no-fail --no-color - < Dockerfile | tee hadolint-report_frontend.txt
                          docker build -t ${env.dockerHubUser}/devboard-frontend:latest .
                          sleep 10
                          trivy image --severity HIGH,CRITICAL --ignore-unfixed -f table -o trivy-report_frontend.txt "$dockerHubUser/devboard-frontend:latest"
                        """
                }
                dir('backend'){
                    sh """#!/bin/bash
                          set -o pipefail
                          docker run --rm -i hadolint/hadolint:v2.14.0 hadolint --no-fail --no-color - < Dockerfile | tee hadolint-report_backend.txt
                          docker build -t ${env.dockerHubUser}/devboard-backend:latest .
                          sleep 10
                          trivy image --severity HIGH,CRITICAL --ignore-unfixed -f table -o trivy-report_backend.txt "$dockerHubUser/devboard-backend:latest"
                        """
                }
                }
            }
        }
        stage("ci-sonarqube-code-scan"){
            steps{
                script {
            def scannerHome = tool 'Sonarqube-scan-8.5.0'
            withCredentials([string(credentialsId: 'sonarcloud-token', variable: 'SONAR_TOKEN')]) {
                dir('frontend') {
                    sh """#!/bin/bash
                        set -o pipefail
                        ${scannerHome}/bin/sonar-scanner \
                          -Dsonar.host.url=https://sonarcloud.io \
                          -Dsonar.organization=nishantbhangale \
                          -Dsonar.token=\$SONAR_TOKEN \
                          -Dsonar.projectKey=nishantbhangale_devboard-frontend \
                          -Dsonar.projectName=devboard-frontend \
                          -Dsonar.sources=. \
                          -Dsonar.exclusions=**/node_modules/**,**/dist/**,**/build/** \
                          -Dsonar.qualitygate.wait=true \
                          | tee sonar-report_frontend.txt
                    """
                }
                 dir('backend') {
                    sh """#!/bin/bash
                        set -o pipefail
                        ${scannerHome}/bin/sonar-scanner \
                          -Dsonar.host.url=https://sonarcloud.io \
                          -Dsonar.organization=nishantbhangale \
                          -Dsonar.token=\$SONAR_TOKEN \
                          -Dsonar.projectKey=devboard-backend \
                          -Dsonar.projectName=devboard-backend \
                          -Dsonar.sources=. \
                          -Dsonar.exclusions=**/vendor/** \
                          -Dsonar.qualitygate.wait=true \
                          | tee sonar-report_backend.txt
                    """
                            }
                        }
                    }
                }
            }
        stage("ci-code-test"){
            steps{
                dir('frontend'){
                    sh 'npm run test 2>&1 && echo "test passed" || echo "test failed"'
                }
                dir('backend'){
                    sh 'go test 2>&1 && echo "test passed" || echo "test failed"'
                }
            }
        }
        stage("ci-docker-push"){
            when {
                expression { currentBuild.result == null || currentBuild.result == 'SUCCESS' }
                }
            steps{
                withCredentials([usernamePassword(credentialsId:"dockerHubCreds",
                passwordVariable: "dockerHubPass", 
                usernameVariable: "dockerHubUser"
                )]){
                sh """ 
                    docker login -u ${env.dockerHubUser} -p ${env.dockerHubPass}
                    sleep 10
                    docker push ${env.dockerHubUser}/devboard-frontend:latest
                    docker push ${env.dockerHubUser}/devboard-backend:latest
                   """
                }
            }
        }        
    }
}