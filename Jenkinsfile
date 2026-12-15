
pipeline {
    agent {
        label 'node1'
    }

    environment {
        IMAGE_NAME = 'forever-website'
        CONTAINER_NAME = 'forever-website'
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
                    echo "Hostname:"
                    hostname

                    echo "Current user:"
                    whoami

                    echo "Docker version:"
                    docker --version

                    echo "Workspace:"
                    pwd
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
    }
}
