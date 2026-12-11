
pipeline {
    agent any

    environment {
        APP_NAME = 'CloudWake-Employee-Portal'
        DEPLOY_DIR = '/opt/cloudwake/dev'
        APP_PORT = '8081'
        SERVICE_NAME = 'cloudwake-employee-portal'
    }

    stages {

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
                sh '''
                    mkdir -p ${DEPLOY_DIR}/backup

                    if [ -f ${DEPLOY_DIR}/app.jar ]; then
                        cp ${DEPLOY_DIR}/app.jar \
                        ${DEPLOY_DIR}/backup/app-$(date +%Y%m%d-%H%M%S).jar
                    fi
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application using systemd...'

                sh '''
                    cp target/employee-portal.jar ${DEPLOY_DIR}/app.jar

                    sudo /usr/bin/systemctl restart ${SERVICE_NAME}

                    sleep 3

                    sudo /usr/bin/systemctl status ${SERVICE_NAME} --no-pager
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    for i in $(seq 1 15); do

                        if curl -fsS http://localhost:${APP_PORT}/ > /dev/null; then
                            echo "Application is UP!"
                            exit 0
                        fi

                        echo "Waiting for application... Attempt $i"
                        sleep 2
                    done

                    echo "Health check failed!"

                    sudo /usr/bin/systemctl status ${SERVICE_NAME} --no-pager
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CloudWake Employee Portal deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins Console Output.'
        }
    }
}
