pipeline {
    agent any

    environment {
        PATH = "C:/Users/STUDENT/AppData/Local/Programs/Python/Python313;C:/Users/STUDENT/AppData/Local/Programs/Python/Python313/Scripts;C:\Users\STUDENT\AppData\Local\Programs\DockerDesktop\resources\bin\docker;${env.PATH}"
        IMAGE = "localhost:5000/student-demo-app"
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build and Test') {
            steps {
                bat 'C:/Users/STUDENT/AppData/Local/Programs/Python/Python313/python.exe -m py_compile app.py'
            }
        }
        stage('Build and Tag') {
            steps {
                bat 'docker build -t %IMAGE%:%BUILD_NUMBER% -t %IMAGE%:latest .'
            }
        }
        stage('Push') {
            steps {
                bat 'docker push %IMAGE%:%BUILD_NUMBER%'
                bat 'docker push %IMAGE%:latest'
            }
        }
    }
    post {
        success {
            echo 'Pipeline successful'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}
