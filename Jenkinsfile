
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
                    copy /Y "target\\fullstack-backend-1.0.0.jar" "C:\\Users\\pranit.t\\Downloads\\pratyin-testing-backend\\backend-deploy"

                    cd /d "C:\\Users\\pranit.t\\Downloads\\pratyin-testing-backend\\backend-deploy"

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