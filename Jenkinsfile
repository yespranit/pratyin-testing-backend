
pipeline {
    agent any

    tools {
        jdk 'JDK-21'
        maven 'Maven-3.10.2'
    }

    environment {
        JAVA_HOME = 'C:\\Users\\pranit.t\\AppData\\Local\\Programs\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot'
        DEPLOY_DIR = 'C:\\ProgramData\\Jenkins\\backend-deploy'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/yespranit/pratyin-testing-backend.git'
            }
        }

        stage('Environment Check') {
            steps {
                bat '''
                    echo JAVA_HOME=%JAVA_HOME%
                    "%JAVA_HOME%\\bin\\java.exe" -version
                    mvn -version
                '''
            }
        }

        stage('Database Configuration') {
            steps {
                withCredentials([
                    string(credentialsId: 'DB_PASSWORD', variable: 'DB_PASSWORD'),
                    string(credentialsId: 'JWT_SECRET', variable: 'JWT_SECRET')
                ]) {
                    powershell '''
$ErrorActionPreference = "Stop"

$resourceDir = "$env:WORKSPACE\\src\\main\\resources"
New-Item -ItemType Directory -Force -Path $resourceDir | Out-Null

$config = @"
server:
  port: 8082

spring:
  application:
    name: fullstack-backend
  datasource:
    url: jdbc:postgresql://localhost:5433/fullstack_new_db
    username: postgres
    password: "$env:DB_PASSWORD"
    hikari:
      maximum-pool-size: 10
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect

app:
  jwt:
    secret: "$env:JWT_SECRET"
    expiration: 86400000

management:
  endpoints:
    web:
      exposure:
        include: health,info
"@

Set-Content -Path "$resourceDir\\application.yml" -Value $config -Encoding UTF8

Write-Host "Database configuration created."
'''
                }
            }
        }

        stage('Backend Build and Test') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Deploy Backend') {
            steps {
                withCredentials([
                    string(credentialsId: 'DB_PASSWORD', variable: 'DB_PASSWORD'),
                    string(credentialsId: 'JWT_SECRET', variable: 'JWT_SECRET')
                ]) {
                    powershell '''
$ErrorActionPreference = "Stop"

$deployDir = $env:DEPLOY_DIR
$jarSource = "$env:WORKSPACE\\target\\fullstack-backend-1.0.0.jar"
$jarDest = "$deployDir\\backend.jar"

New-Item -ItemType Directory -Force -Path $deployDir | Out-Null

if (!(Test-Path $jarSource)) {
    throw "Backend JAR not found!"
}

# Stop old backend process on port 8082
$connections = Get-NetTCPConnection -LocalPort 8082 -State Listen -ErrorAction SilentlyContinue

foreach ($connection in $connections) {
    Stop-Process -Id $connection.OwningProcess -Force -ErrorAction SilentlyContinue
}

Start-Sleep -Seconds 3

Copy-Item $jarSource $jarDest -Force

# Database and JWT environment variables
$env:SERVER_PORT = "8082"
$env:SPRING_DATASOURCE_URL = "jdbc:postgresql://localhost:5433/fullstack_new_db"
$env:SPRING_DATASOURCE_USERNAME = "postgres"
$env:SPRING_DATASOURCE_PASSWORD = $env:DB_PASSWORD
$env:APP_JWT_SECRET = $env:JWT_SECRET
$env:APP_JWT_EXPIRATION = "86400000"

$javawPath = "$env:JAVA_HOME\\bin\\javaw.exe"
$logFile = "$deployDir\\backend.log"

if (!(Test-Path $javawPath)) {
    throw "javaw.exe not found!"
}

# Start Backend in background without holding Jenkins console
$process = Start-Process `
    -FilePath $javawPath `
    -ArgumentList @("-jar", $jarDest, "--logging.file.name=$logFile") `
    -WorkingDirectory $deployDir `
    -WindowStyle Hidden `
    -PassThru

$process.Id | Set-Content "$deployDir\\backend.pid"

Write-Host "Backend started in background. PID: $($process.Id)"
Write-Host "Backend deployment completed."
'''
                }
            }
        }

        stage('Backend Health Check') {
            steps {
                powershell '''
$ErrorActionPreference = "Stop"
$healthy = $false

for ($i = 1; $i -le 30; $i++) {

    Start-Sleep -Seconds 2

    try {
        $response = Invoke-WebRequest `
            -Uri "http://localhost:8082/actuator/health" `
            -UseBasicParsing `
            -TimeoutSec 3

        if ($response.StatusCode -eq 200) {
            Write-Host "Backend Health Check Successful!"
            Write-Host $response.Content
            $healthy = $true
            break
        }
    }
    catch {
        Write-Host "Waiting for Backend... Attempt $i"
    }
}

if (!$healthy) {
    Get-Content "$env:DEPLOY_DIR\\backend.log" -Tail 50 -ErrorAction SilentlyContinue
    throw "Backend Health Check Failed!"
}

Write-Host "Backend is running on port 8082."
'''
            }
        }
    }

    post {
        success {
            echo 'Backend CI/CD Successful!'
            echo 'Backend URL: http://localhost:8082'
        }

        failure {
            echo 'Backend CI/CD Failed! Check Console Output.'
        }
    }
}
