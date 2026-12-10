
pipeline {
    agent any

    environment {
        APP_NAME = 'CloudWake-Employee-Portal'
        DEPLOY_DIR = '/opt/cloudwake/dev'
    }

    stages {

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

        stage('Deploy to DEV') {
            steps {
                sh '''
                    mkdir -p ${DEPLOY_DIR}
                    cp target/employee-portal.jar ${DEPLOY_DIR}/
                '''
                echo 'Application JAR copied to DEV!'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}

