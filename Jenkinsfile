
pipeline {
    agent any

    environment {
        APP_NAME = 'CloudWake-Employee-Portal'
    }

    stages {

        stage('Checkout') {
            steps {
                echo "Checking out source code"
                git branch: 'dev',
                    url: 'https://github.com/prathmeshwake/Cloudwake-employee-portal/'
            }
        }

        stage('Build') {
            steps {
                echo "Building ${APP_NAME}"
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }
        failure {
            echo 'CI Pipeline failed!'
        }
    }
}
