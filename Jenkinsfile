pipeline {
    agent any

    stages {
        stage('Clean Workspace') {
            steps {
                echo 'Cleaning workspace...'
                deleteDir() // This will clean the workspace
            }
        }
        stage('Clone Repository') {
            steps {
                script {
                    // Cloning the repository from GitHub
                    git branch: 'projet', 
                        credentialsId: 'git', 
                        url: 'https://github.com/TGI-Tech/shopping-cart.git'
                }
            }
        }
        stage('Build Sonar Scanner CLI') {
            steps {
                script {
                    // Run Docker build
                    dir("${WORKSPACE}/sonar") {
                        sh "docker build -t tgitech/sonarcli:${BUILD_NUMBER} ."
                    }
                }
            }
        }
        stage('Sonar Scan') {
            steps {
                script {
                    // The server address comes from the Jenkins SonarQube settings ("sonar").
                    // Single quotes: the shell reads the token, so Jenkins never prints it.
                    withSonarQubeEnv('sonar') {
                        withCredentials([string(credentialsId: 'sonar', variable: 'SONAR_TOKEN')]) {
                            sh '''
                                docker run --rm \
                                    -e SONAR_HOST_URL \
                                    -e SONAR_TOKEN \
                                    -v "$WORKSPACE:/app:ro" \
                                    tgitech/sonarcli:$BUILD_NUMBER \
                                    sonar-scanner -Dsonar.working.directory=/tmp/scannerwork
                            '''
                        }
                    }
                }
            }
        }
    }
}
