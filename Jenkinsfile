
stage('QA Backup') {
    steps {
        sh '''
            if [ -f /opt/cloudwake/qa/app.jar ]; then
                TIMESTAMP=$(date +%Y%m%d-%H%M%S)
                cp /opt/cloudwake/qa/app.jar \
                   /opt/cloudwake/qa/backup/app-$TIMESTAMP.jar
                echo "QA backup completed"
            else
                echo "First QA deployment - no backup required"
            fi
        '''
    }
}

stage('Deploy to QA') {
    steps {
        sh '''
            cp target/employee-portal.jar /opt/cloudwake/qa/app.jar
            sudo -n /usr/bin/systemctl restart medicore-qa
        '''
    }
}

stage('QA Health Check') {
    steps {
        sh '''
            echo "Checking QA application..."

            for i in $(seq 1 15); do
                if curl -fsS http://127.0.0.1:8082/ > /dev/null; then
                    echo "QA application is UP"
                    exit 0
                fi

                echo "Waiting for QA application..."
                sleep 2
            done

            echo "QA health check failed"
            sudo -n /usr/bin/systemctl status medicore-qa || true
            exit 1
        '''
    }
}
