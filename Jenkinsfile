
pipeline {
    agent any

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Retrieving source code from GitHub...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Node.js dependencies...'
                bat 'npm ci'
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated tests...'
                bat 'npm test'
            }
        }

        stage('Build') {
            steps {
                echo 'Checking application syntax...'
                bat 'node --check app.js'
            }
        }

        stage('Verify Docker') {
            steps {
                echo 'Checking Docker availability...'
                bat 'docker --version'
                bat 'docker info'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Deploying application to staging...'

                bat '''
                if not exist "%WORKSPACE%\\staging" mkdir "%WORKSPACE%\\staging"

                copy /Y app.js "%WORKSPACE%\\staging\\app.js"
                copy /Y package.json "%WORKSPACE%\\staging\\package.json"
                copy /Y package-lock.json "%WORKSPACE%\\staging\\package-lock.json"

                npm ci --prefix "%WORKSPACE%\\staging" --omit=dev
                '''

                echo 'Application successfully deployed to staging.'
            }
        }

        stage('Build and Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-hub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    bat '''
                    powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker build -t felicien11/jenkins-kubernetes-app:latest .; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker push felicien11/jenkins-kubernetes-app:latest; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker logout"
                    '''
                }
            }
        }

        stage('Deploy Docker Container') {
            steps {
                echo 'Deploying application using Docker...'

                bat(
                    returnStatus: true,
                    script: 'docker rm -f jenkins-kubernetes-app'
                )

                bat '''
                docker run -d --restart unless-stopped --name jenkins-kubernetes-app -p 8082:3000 felicien11/jenkins-kubernetes-app:latest
                '''

                echo 'Application deployed successfully.'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
