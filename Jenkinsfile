
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                    if not exist "C:\\ProgramData\\Jenkins\\backend-deploy" mkdir "C:\\ProgramData\\Jenkins\\backend-deploy"

                    copy /Y "target\\fullstack-backend-1.0.0.jar" "C:\\ProgramData\\Jenkins\\backend-deploy\\backend.jar"

                    cd /d "C:\\ProgramData\\Jenkins\\backend-deploy"

                    start "SpringBootBackend" /B java -jar backend.jar
                '''
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESS! Backend start command executed.'
        }

        failure {
            echo 'BUILD FAILED! Check Jenkins console.'
        }
    }
}