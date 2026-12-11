
pipeline {
    agent any

    environment {
        APP_NAME = 'CloudWake-Employee-Portal'
        DEPLOY_DIR = '/opt/cloudwake/dev'
        APP_PORT = '8081'
    }

    stages {

        stage('Build and Test') {
            steps {
                echo 'Building application and running tests'
                sh 'mvn clean test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
                archiveArtifacts artifacts: 'target/employee-portal.jar',
                                 fingerprint: true
            }
        }

        stage('Backup') {
            steps {
                sh '''
                    if [ -f ${DEPLOY_DIR}/app.jar ]; then
                        cp ${DEPLOY_DIR}/app.jar \
                        ${DEPLOY_DIR}/backup/app-$(date +%Y%m%d-%H%M%S).jar
                    fi
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    cp target/employee-portal.jar ${DEPLOY_DIR}/app.jar

                    if [ -f ${DEPLOY_DIR}/app.pid ]; then
                        OLD_PID=$(cat ${DEPLOY_DIR}/app.pid)

                        if kill -0 "$OLD_PID" 2>/dev/null; then
                            kill "$OLD_PID"
                            sleep 3
                        fi
                    fi

                    nohup java -jar ${DEPLOY_DIR}/app.jar \
                    --server.port=${APP_PORT} \
                    > ${DEPLOY_DIR}/app.log 2>&1 &

                    echo $! > ${DEPLOY_DIR}/app.pid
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
                        sleep 2
                    done

                    echo "Application health check failed!"
                    cat ${DEPLOY_DIR}/app.log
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
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}

