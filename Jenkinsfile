
pipeline {
    agent none

    environment {
        IMAGE_NAME = 'forever-website'
        CONTAINER_NAME = 'forever-website'
        HOST_PORT = '80'
        NODE1_IP = '172.31.4.123'
        NODE2_IP = '172.31.15.218'
    }

    stages {

        stage('Build on Node 1') {
            agent {
                label 'node1'
            }

            steps {
                checkout scm

                sh '''
                    cat > Dockerfile <<'EOF'
FROM nginx:alpine
COPY . /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF

                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker save -o forever-website.tar ${IMAGE_NAME}:${BUILD_NUMBER}

                    docker rm -f ${CONTAINER_NAME} 2>/dev/null || true

                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        -p ${HOST_PORT}:80 \
                        ${IMAGE_NAME}:${BUILD_NUMBER}

                    for i in $(seq 1 10); do
                        if curl -fsSI http://localhost:${HOST_PORT}/; then
                            echo "Node 1 deployment successful"
                            exit 0
                        fi
                        sleep 2
                    done

                    exit 1
                '''

                stash name: 'website-image',
                      includes: 'forever-website.tar'
            }
        }

        stage('Transfer Image to Jenkins') {
            agent {
                label 'node1'
            }

            steps {
                unstash 'website-image'
                sh 'ls -lh forever-website.tar'
            }
        }

        stage('Transfer Image to Node 2') {
            agent {
                label 'node2'
            }

            steps {
                unstash 'website-image'

                sh '''
                    docker load -i forever-website.tar

                    docker rm -f ${CONTAINER_NAME} 2>/dev/null || true

                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        -p ${HOST_PORT}:80 \
                        ${IMAGE_NAME}:${BUILD_NUMBER}

                    for i in $(seq 1 10); do
                        if curl -fsSI http://localhost:${HOST_PORT}/; then
                            echo "Node 2 deployment successful"
                            exit 0
                        fi
                        sleep 2
                    done

                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'Website successfully deployed on Node 1 and Node 2.'
        }

        failure {
            echo 'Deployment failed. Check the Console Output.'
        }

        always {
            echo 'Deployment pipeline finished.'
        }
    }
}
