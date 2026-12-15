
pipeline {
    agent {
        label 'node1'
    }

    stages {
        stage('Checkout Verification') {
            steps {
                echo 'Starting deployment on Node 1'

                sh '''
                    echo "Hostname:"
                    hostname

                    echo "Current user:"
                    whoami

                    echo "Docker version:"
                    docker --version
                '''
            }
        }
    }
}
