
pipeline {
    agent any

    // Jenkins configured tools
    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
        DOCKER_REPO = 'dhathri43college/calculator'
    }

    stages {

        // Stage 1: Checkout source code
        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        // Stage 2: Maven validation
        stage('Static Verification') {
            steps {
                echo 'Checking Maven project...'
                bat 'mvn validate'
            }
        }

        // Stage 3: Compile and run tests
        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and running automated tests...'
                bat 'mvn clean package'
            }
            post {
                always {
                    echo 'Publishing JUnit test reports...'
                    junit allowEmptyResults: true,
                          testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        // Stage 4: Build Docker image
        stage('Docker Image Build') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t %DOCKER_REPO%:%BUILD_NUMBER% .'
            }
        }

        // Stage 5: Tag Docker image
        stage('Docker Image Tag') {
            steps {
                echo 'Tagging Docker image...'
                bat 'docker tag %DOCKER_REPO%:%BUILD_NUMBER% %DOCKER_REPO%:latest'
            }
        }

        // Stage 6: Verify Docker Hub credentials
        stage('Docker Hub Credential Verification') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off
                        echo Verifying Docker Hub authentication...

                        powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"

                        if errorlevel 1 (
                            echo Docker Hub authentication failed!
                            exit /b 1
                        )

                        echo Docker Hub authentication successful!

                        docker logout
                        exit /b 0
                    '''
                }
            }
        }

        // Stage 7: Push images to Docker Hub
        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off

                        echo Logging in to Docker Hub...

                        powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"

                        if errorlevel 1 (
                            echo Docker Hub login failed!
                            exit /b 1
                        )

                        echo.
                        echo Pushing build-number image...

                        docker push %DOCKER_REPO%:%BUILD_NUMBER%

                        if errorlevel 1 (
                            echo Build-number image push failed!
                            docker logout
                            exit /b 1
                        )

                        echo.
                        echo Pushing latest image...

                        docker push %DOCKER_REPO%:latest

                        if errorlevel 1 (
                            echo Latest image push failed!
                            docker logout
                            exit /b 1
                        )

                        echo.
                        echo Both Docker images pushed successfully!

                        docker logout
                        exit /b 0
                    '''
                }
            }
        }
    }

    // Final pipeline status
    post {
        success {
            echo 'Build, testing and Docker deployment completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins Console Output.'
        }

        always {
            echo 'Jenkins CI/CD pipeline execution finished.'
        }
    }
}
