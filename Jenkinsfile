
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
                echo 'Building application and running tests...'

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
                echo 'Taking application backup...'

                sh '''
                    mkdir -p ${DEPLOY_DIR}/backup

                    if [ -f ${DEPLOY_DIR}/app.jar ]; then

                        cp ${DEPLOY_DIR}/app.jar \
                        ${DEPLOY_DIR}/backup/app-$(date +%Y%m%d-%H%M%S).jar

                        echo "Previous application backup completed!"
                    else
                        echo "No previous application found. Skipping backup."
                    fi
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'

                sh '''
                    cp target/employee-portal.jar ${DEPLOY_DIR}/app.jar

                    if [ -f ${DEPLOY_DIR}/app.pid ]; then

                        OLD_PID=$(cat ${DEPLOY_DIR}/app.pid)

                        if kill -0 "$OLD_PID" 2>/dev/null; then
                            echo "Stopping old application PID: $OLD_PID"
                            kill "$OLD_PID"
                            sleep 3
                        fi
                    fi

                    echo "Starting new application..."

                    JENKINS_NODE_COOKIE=dontKillMe nohup java -jar \
                        ${DEPLOY_DIR}/app.jar \
                        --server.port=${APP_PORT} \
                        > ${DEPLOY_DIR}/app.log 2>&1 &

                    echo $! > ${DEPLOY_DIR}/app.pid

                    echo "Application PID: $(cat ${DEPLOY_DIR}/app.pid)"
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
                            echo "Port: ${APP_PORT}"

                            exit 0
                        fi

                        echo "Waiting for application... Attempt $i"
                        sleep 2
                    done

                    echo "Application health check FAILED!"

                    echo "Application logs:"
                    cat ${DEPLOY_DIR}/app.log

                    exit 1
                '''
            }
        }
    }

    post {

        success {
            echo '========================================'
            echo 'CloudWake Employee Portal Deployment SUCCESS'
            echo 'Application Port: 8081'
            echo '========================================'
        }

        failure {
            echo '========================================'
            echo 'CI/CD Pipeline FAILED!'
            echo 'Check Jenkins Console Output.'
            echo '========================================'
        }
    }
}
