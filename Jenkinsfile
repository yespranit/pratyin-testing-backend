
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/yespranit/pratyin-testing-backend.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                    @echo off

                    set "DEPLOY_DIR=C:\\ProgramData\\Jenkins\\backend-deploy"
                    set "JAVA=C:\\Users\\pranit.t\\AppData\\Local\\Programs\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot\\bin\\java.exe"

                    if not exist "%DEPLOY_DIR%" mkdir "%DEPLOY_DIR%"

                    for /f "tokens=5" %%P in ('netstat -ano ^| findstr ":8082" ^| findstr "LISTENING"') do taskkill /PID %%P /F

                    copy /Y "%WORKSPACE%\\target\\fullstack-backend-1.0.0.jar" "%DEPLOY_DIR%\\backend.jar"

                    set "JENKINS_NODE_COOKIE=dontKillMe"

                    start "" /B "%JAVA%" -jar "%DEPLOY_DIR%\\backend.jar" > "%DEPLOY_DIR%\\backend.log" 2>&1

                    echo Backend started!
                '''
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESS!'
        }

        failure {
            echo 'BUILD FAILED! Check Console Output.'
        }
    }
}



