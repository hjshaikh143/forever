
pipeline {
    agent {
        label 'node1'
    }

    environment {
        IMAGE_NAME = 'forever-website'
        CONTAINER_NAME = 'forever-website'
        HOST_PORT = '80'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out website source code'
                checkout scm
            }
        }

        stage('Verify Environment') {
            steps {
                sh '''
                    echo "=== Server Information ==="
                    hostname

                    echo "=== Current User ==="
                    whoami

                    echo "=== Docker Version ==="
                    docker --version

                    echo "=== Workspace ==="
                    pwd

                    echo "=== Available Disk Space ==="
                    df -h /
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    cat > Dockerfile <<'EOF'
FROM nginx:alpine
COPY . /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF

                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                    echo "Stopping previous website container if it exists..."

                    docker rm -f ${CONTAINER_NAME} 2>/dev/null || true

                    echo "Starting new website container..."

                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        -p ${HOST_PORT}:80 \
                        ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "=== Running Containers ==="
                    docker ps

                    echo "=== Website HTTP Response ==="
                    for i in $(seq 1 10); do
                        if curl -fsSI http://localhost:${HOST_PORT}/; then
                            echo "Website deployment successful!"
                            exit 0
                        fi
                        sleep 2
                    done

                    echo "Website health check failed!"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Website deployed successfully on Node 1.'
        }

        failure {
            echo 'FAILURE: Website deployment failed. Check Console Output.'
        }
    }
}
