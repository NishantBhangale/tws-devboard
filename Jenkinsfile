pipeline{
    agent{
        label "dev"
    }
      tools {
        go 'go-1.26.0'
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
        stage('ci-Secret-Scanning') {
            steps {
                sh '''
                    # Add Go's bin directory to PATH
                    export PATH=$PATH:$(go env GOPATH)/bin

                    # Installs only if gitleaks is not already cached on the node
                     if ! command -v gitleaks >/dev/null 2>&1; then
                        go install ://github.com
                     fi
                    # Scan the repository and git history
                    gitleaks detect --source . --verbose
                '''
            }
}

    }
}