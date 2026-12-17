
pipeline {
    agent any

    environment {
        PATH = "/opt/homebrew/opt/node@22/bin:/opt/homebrew/bin:${env.PATH}"
        EMAIL_RECIPIENT = '$DEFAULT_RECIPIENTS'
    }

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Stage 1 - Checkout') {
            steps {
                echo 'Tool: Git'
                git branch: 'main',
                    url: 'https://github.com/nmg264/8.2CDevSecOps.git'
            }
        }

        stage('Stage 2 - Install Dependencies') {
            steps {
                echo 'Tool: npm'
                sh 'npm install'
            }
        }

        stage('Stage 3 - Run Tests') {
            steps {
                echo 'Tool: npm test / Snyk'

                script {
                    def result = sh(
                        script: 'npm test > test-output.log 2>&1',
                        returnStatus: true
                    )

                    sh 'cat test-output.log'

                    def status = result == 0 ? 'SUCCESS' : 'FAILURE'

                    emailext(
                        to: env.EMAIL_RECIPIENT,
                        subject: "DevSecOps - Run Tests - ${status} - Build #${env.BUILD_NUMBER}",
                        body: """
Dear Developer,

The test stage has completed.

Project: 8.2CDevSecOps
Stage: Run Tests
Build Number: ${env.BUILD_NUMBER}
Status: ${status}
Tool: npm test / Snyk
Exit Code: ${result}

Please find the attached test execution log.

Regards,
Nitin Gupta
DevSecOps Automation Architect
""",
                        attachmentsPattern: 'test-output.log'
                    )
                }
            }
        }

        stage('Stage 4 - Generate Coverage Report') {
            steps {
                echo 'Potential coverage tool: Istanbul / nyc'
                sh 'npm run coverage || true'
            }
        }

        stage('Stage 5 - NPM Audit (Security Scan)') {
            steps {
                echo 'Tool: npm audit'

                script {
                    def result = sh(
                        script: 'npm audit > security-scan.log 2>&1',
                        returnStatus: true
                    )

                    sh 'cat security-scan.log'

                    def status = result == 0 ? 'SUCCESS' : 'FAILURE'

                    emailext(
                        to: env.EMAIL_RECIPIENT,
                        subject: "DevSecOps - Security Scan - ${status} - Build #${env.BUILD_NUMBER}",
                        body: """
Dear Developer,

The security scan stage has completed.

Project: 8.2CDevSecOps
Stage: NPM Audit (Security Scan)
Build Number: ${env.BUILD_NUMBER}
Status: ${status}
Tool: npm audit
Exit Code: ${result}

Please review the attached security scan log.

Regards,
Nitin Gupta
DevSecOps Automation Architect
""",
                        attachmentsPattern: 'security-scan.log'
                    )
                }
            }
        }
    }
}