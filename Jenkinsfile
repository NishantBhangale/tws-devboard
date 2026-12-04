pipeline {
    agent {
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
        // Reports of the current build
        REPORTS_DIR = "${WORKSPACE}/reports"
        // Zipped reports of previous builds
        REPORTS_ARCHIVE_DIR = "${WORKSPACE}/reports_archive"
        GOVULNCHECK_VERSION = "v1.10.0"
    }
    options {
        // Two builds must not use the same reports folder at once
        disableConcurrentBuilds()
    }
    stages {
        stage("Checkout Source") {
            steps {
                git url: "https://github.com/NishantBhangale/tws-devboard.git", branch: "main"
                script {
                    env.GIT_SHA = sh(script: 'git rev-parse --short=12 HEAD', returnStdout: true).trim()
                    currentBuild.displayName = "#${env.BUILD_NUMBER} - ${env.GIT_SHA}"
                }
            }
        }
        stage("Archive Previous Reports") {
            steps {
                // Old reports are deleted only if the zip succeeds
                sh '''#!/bin/bash
                    set -euo pipefail
                    mkdir -p "$REPORTS_DIR" "$REPORTS_ARCHIVE_DIR"
                    if [ -n "$(ls -A "$REPORTS_DIR")" ]; then
                        zip_file="$REPORTS_ARCHIVE_DIR/reports_$(TZ=Asia/Kolkata date +%Y-%m-%d_%H-%M-%S).zip"
                        (cd "$REPORTS_DIR" && zip -r -q "$zip_file" .)
                        find "$REPORTS_DIR" -mindepth 1 -delete
                        echo "Previous reports saved to $zip_file"
                    else
                        echo "No previous reports to archive"
                    fi
                '''
            }
        }
        stage("Verify Toolchain") {
            steps {
                sh 'go version'
                sh 'node -v && npm -v'
            }
        }
        stage("Lint and Static Analysis") {
            steps {
                dir('frontend') {
                    sh 'npm ci'
                    sh '''#!/bin/bash
                        set -exo pipefail
                        npm run lint 2>&1 | tee "$REPORTS_DIR/lint_frontend.txt"
                    '''
                }
                dir('backend') {
                    sh '''#!/bin/bash
                        set -exo pipefail
                        go fmt 2>&1 | tee "$REPORTS_DIR/gofmt_backend.txt"
                        go vet 2>&1 | tee "$REPORTS_DIR/govet_backend.txt"
                    '''
                }
            }
        }
        stage("Secret Scan - Gitleaks") {
            steps {
                sh '''
                    export PATH="$(go env GOPATH)/bin:$PATH"
                    command -v gitleaks || go install github.com/zricethezav/gitleaks/v8@v8.30.1
                    gitleaks version
                    gitleaks git --redact --verbose \
                        --report-format json \
                        --report-path "$REPORTS_DIR/gitleaks_report.json" .
                '''
            }
        }
        stage("Dependency Vulnerability Scan") {
            steps {
                dir('frontend') {
                    sh 'npm audit --json > "$REPORTS_DIR/npm_audit_frontend.json"'
                }
                dir('backend') {
                    sh '''
                        go install "golang.org/x/vuln/cmd/govulncheck@$GOVULNCHECK_VERSION"
                        $(go env GOPATH)/bin/govulncheck -format json ./... > "$REPORTS_DIR/govulncheck_backend.json"
                    '''
                }
            }
        }
        stage("Build and Scan Docker Images") {
            steps {
                withCredentials([usernamePassword(credentialsId: "dockerHubCreds",
                    passwordVariable: "dockerHubPass",
                    usernameVariable: "dockerHubUser"
                )]) {
                    sh '''
                        echo "$dockerHubPass" | docker login -u "$dockerHubUser" --password-stdin
                        echo "$dockerHubPass" | docker login dhi.io -u "$dockerHubUser" --password-stdin
                    '''
                    dir('frontend') {
                        sh '''#!/bin/bash
                            set -eo pipefail
                            docker run --rm -i hadolint/hadolint:v2.14.0 hadolint --no-fail --no-color - < Dockerfile | tee "$REPORTS_DIR/hadolint_frontend.txt"
                            docker build -t "$dockerHubUser/devboard-frontend:$GIT_SHA" -t "$dockerHubUser/devboard-frontend:latest" .
                            trivy image --severity HIGH,CRITICAL --ignore-unfixed -f table -o "$REPORTS_DIR/trivy_frontend.txt" "$dockerHubUser/devboard-frontend:$GIT_SHA"
                        '''
                    }
                    dir('backend') {
                        sh '''#!/bin/bash
                            set -eo pipefail
                            docker run --rm -i hadolint/hadolint:v2.14.0 hadolint --no-fail --no-color - < Dockerfile | tee "$REPORTS_DIR/hadolint_backend.txt"
                            docker build -t "$dockerHubUser/devboard-backend:$GIT_SHA" -t "$dockerHubUser/devboard-backend:latest" .
                            trivy image --severity HIGH,CRITICAL --ignore-unfixed -f table -o "$REPORTS_DIR/trivy_backend.txt" "$dockerHubUser/devboard-backend:$GIT_SHA"
                        '''
                    }
                }
            }
        }
        stage("SonarCloud Quality Gate") {
            steps {
                script {
                    def scannerHome = tool 'Sonarqube-scan-8.5.0'
                    withCredentials([string(credentialsId: 'sonarcloud-token', variable: 'SONAR_TOKEN')]) {
                        dir('frontend') {
                            sh """#!/bin/bash
                                set -eo pipefail
                                ${scannerHome}/bin/sonar-scanner \
                                  -Dsonar.host.url=https://sonarcloud.io \
                                  -Dsonar.organization=nishantbhangale \
                                  -Dsonar.token=\$SONAR_TOKEN \
                                  -Dsonar.projectKey=nishantbhangale_devboard-frontend \
                                  -Dsonar.projectName=devboard-frontend \
                                  -Dsonar.sources=. \
                                  -Dsonar.exclusions=**/node_modules/**,**/dist/**,**/build/** \
                                  -Dsonar.qualitygate.wait=true \
                                  | tee "\$REPORTS_DIR/sonar_frontend.txt"
                            """
                        }
                        dir('backend') {
                            sh """#!/bin/bash
                                set -eo pipefail
                                ${scannerHome}/bin/sonar-scanner \
                                  -Dsonar.host.url=https://sonarcloud.io \
                                  -Dsonar.organization=nishantbhangale \
                                  -Dsonar.token=\$SONAR_TOKEN \
                                  -Dsonar.projectKey=devboard-backend \
                                  -Dsonar.projectName=devboard-backend \
                                  -Dsonar.sources=. \
                                  -Dsonar.exclusions=**/vendor/** \
                                  -Dsonar.qualitygate.wait=true \
                                  | tee "\$REPORTS_DIR/sonar_backend.txt"
                            """
                        }
                    }
                }
            }
        }
        stage("Unit Tests") {
            steps {
                dir('frontend') {
                    sh '''#!/bin/bash
                        set -o pipefail
                        npm run test 2>&1 | tee "$REPORTS_DIR/test_frontend.txt"
                    '''
                }
                dir('backend') {
                    sh '''#!/bin/bash
                        set -o pipefail
                        go test ./... 2>&1 | tee "$REPORTS_DIR/test_backend.txt"
                    '''
                }
            }
        }
        stage("Push Images to Docker Hub") {
            when {
                expression { currentBuild.result == null || currentBuild.result == 'SUCCESS' }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: "dockerHubCreds",
                    passwordVariable: "dockerHubPass",
                    usernameVariable: "dockerHubUser"
                )]) {
                    sh """
                        docker login -u ${env.dockerHubUser} -p ${env.dockerHubPass}
                        sleep 10
                        docker push ${env.dockerHubUser}/devboard-frontend:${env.GIT_SHA}
                        docker push ${env.dockerHubUser}/devboard-frontend:latest
                        docker push ${env.dockerHubUser}/devboard-backend:${env.GIT_SHA}
                        docker push ${env.dockerHubUser}/devboard-backend:latest
                    """
                }
            }
        }
    }
    post {
        always {
            // Runs even when a stage fails, so you still get the reports
            archiveArtifacts artifacts: 'reports/**', allowEmptyArchive: true, fingerprint: true
            // Remove saved registry credentials from the agent
            sh '''
                docker logout || true
                docker logout dhi.io || true
            '''
        }
    }
}