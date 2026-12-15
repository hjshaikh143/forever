
pipeline {
    agent none

    environment {
        IMAGE_NAME = 'forever-website'
        CONTAINER_NAME = 'forever-website'
        HOST_PORT = '80'
    }

    stages {

        stage('Checkout and Build on Node 1') {
            agent {
                label 'node1'
            }

            steps {
                echo 'Checking out website source code'

                checkout scm

                sh '''
                    echo "=== Node 1 Information ==="
                    hostname
                    whoami
                    docker --version

                    echo "=== Creating Dockerfile ==="

                    cat > Dockerfile <<'EOF'
FROM nginx:alpine
COPY . /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF

                    echo "=== Building Docker Image ==="

                    docker build \
                        -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                        .

                    docker tag \
                        ${IMAGE_NAME}:${BUILD_NUMBER} \
                        ${IMAGE_NAME}:latest

                    echo "=== Saving Docker Image ==="

                    docker save \
                        -o forever-website.tar \
                        ${IMAGE_NAME}:${BUILD_NUMBER}
                '''

                stash name: 'website-image',
                      includes: 'forever-website.tar'
            }
        }

        stage('Deploy on Node 1') {
            agent {
                label 'node1'
            }

            steps {
                sh '''
                    echo "=== Deploying on Node 1 ==="

                    docker rm -f ${CONTAINER_NAME} 2>/dev/null || true

                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        -p ${HOST_PORT}:80 \
                        ${IMAGE_NAME}:${BUILD_NUMBER}

                    echo "=== Verifying Node 1 ==="

                    for i in $(seq 1 10); do
                        if curl -fsSI http://localhost:${HOST_PORT}/; then
                            echo "Node 1 deployment successful!"
                            exit 0
                        fi

                        sleep 2
                    done

                    echo "Node 1 deployment failed!"
                    exit 1
                '''
            }
        }

        stage('Transfer Image to Node 2') {
            agent {
                label 'node2'
            }

            steps {
                unstash 'website-image'

                sh '''
                    echo "=== Node 2 Information ==="
                    hostname
                    whoami
                    docker --version

                    echo "=== Loading Docker Image ==="

                    docker load -i forever-website.tar
                '''
            }
        }

        stage('Deploy on Node 2') {
            agent {
                label 'node2'
            }

            steps {
                sh '''
                    echo "=== Deploying on Node 2 ==="

                    docker rm -f ${CONTAINER_NAME} 2>/dev/null || true

                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        -p ${HOST_PORT}:80 \
                        ${IMAGE_NAME}:${BUILD_NUMBER}

                    echo "=== Verifying Node 2 ==="

                    for i in $(seq 1 10); do
                        if curl -fsSI http://localhost:${HOST_PORT}/; then
                            echo "Node 2 deployment successful!"
                            exit 0
                        fi

                        sleep 2
                    done

                    echo "Node 2 deployment failed!"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Website deployed on Node 1 and Node 2!'
        }

        failure {
            echo 'FAILURE: Deployment failed. Check Console Output.'
        }

        always {
            echo 'Deployment pipeline execution completed.'
        }
    }
}
