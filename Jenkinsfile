pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/shvangi-6/viamenu.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t viamenu-admin:latest ./viamenu_admin_frontend-main
                '''
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                    docker stop viamenu-container || true
                    docker rm viamenu-container || true
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker run -d \
                    --name viamenu-container \
                    --restart unless-stopped \
                    -p 4173:4173 \
                    viamenu-admin:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker ps
                    sleep 5
                    curl -f http://localhost:4173
                '''
            }
        }
    }
}
