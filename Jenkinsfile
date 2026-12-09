
pipeline {
    agent any

    environment {
        PATH = "/opt/homebrew/opt/node@22/bin:/opt/homebrew/bin:${env.PATH}"
    }

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Stage 1 - Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/nmg264/8.2CDevSecOps.git'
            }
        }

        stage('Stage 2 - Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Stage 3 - Run Tests') {
            steps {
                sh 'npm test || true'
            }
        }

        stage('Stage 4 - Generate Coverage Report') {
            steps {
                sh 'npm run coverage || true'
            }
        }

        stage('Stage 5 - NPM Audit (Security Scan)') {
            steps {
                sh 'npm audit || true'
            }
        }
    }
}