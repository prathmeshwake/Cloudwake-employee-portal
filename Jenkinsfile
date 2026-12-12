
pipeline {
    agent any

    environment {
        APP_NAME = 'CloudWake-Employee-Portal'
        DEPLOY_DIR = '/opt/cloudwake/dev'
        APP_PORT = '8081'
        SERVICE_NAME = 'cloudwake-employee-portal'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building and testing application...'
                sh 'mvn clean test'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging application...'

                sh 'mvn package -DskipTests'

                archiveArtifacts artifacts: 'target/employee-portal.jar',
                                 fingerprint: true
            }
        }

        stage('Backup') {
            steps {
                echo 'Taking previous application backup...'

                sh '''
                    mkdir -p ${DEPLOY_DIR}/backup

                    if [ -f ${DEPLOY_DIR}/app.jar ]; then
                        cp ${DEPLOY_DIR}/app.jar \
                        ${DEPLOY_DIR}/backup/app-$(date +%Y%m%d-%H%M%S).jar

                        echo "Previous version backed up successfully"
                    else
                        echo "No previous application found. Skipping backup."
                    fi
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application using systemd...'

                sh '''
                    cp target/employee-portal.jar ${DEPLOY_DIR}/app.jar

                    sudo -n /usr/bin/systemctl restart ${SERVICE_NAME}

                    sleep 3

                    echo "Application restart command completed"
                '''
            }
        }

        stage('Health Check') {
            steps {
                echo 'Checking application health...'

                sh '''
                    for i in $(seq 1 15); do

                        if curl -fsS http://localhost:${APP_PORT}/ > /dev/null; then
                            echo "Application is UP!"
                            exit 0
                        fi

                        echo "Waiting for application... Attempt $i"
                        sleep 2
                    done

                    echo "Health check FAILED!"

                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CloudWake Employee Portal deployed successfully!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
