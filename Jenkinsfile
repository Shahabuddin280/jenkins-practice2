pipeline {
    agent any
    environment {
        DOCKERHUB_USER = "shahabuddinkhann"
        DOCKERHUB_PASS = credentials('dockerhub-cred')
        IMAGE_NAME = "shahabuddinkhann/jenkins-django-practice:latest"
        REPO_URL = "https://github.com/Shahabuddin280/jenkins-django-practice.git"
        BRANCH = "main"
    }
    stages {
        stage('Clone Repository') {
            steps {
                sh '''
                    rm -rf jenkins-django-practice
                    git clone -b $BRANCH $REPO_URL
                '''
            }
        }
        stage('Build Docker Image') {
            steps {
                sh '''
                    cd jenkins-django-practice
                    docker build -t $IMAGE_NAME .
                '''
            }
        }
        stage('Login to DockerHub') {
            steps {
                sh '''
                    echo "$DOCKERHUB_PASS" | docker login -u "$DOCKERHUB_USER" --password-stdin
                '''
            }
        }
        stage('Push Docker Image') {
            steps {
                sh '''
                    docker push $IMAGE_NAME
                '''
            }
        }
        stage('Deploy with Docker Compose') {
            steps {
                sh '''
                    cd jenkins-django-practice
                    if docker compose version >/dev/null 2>&1; then
                        COMPOSE_CMD="docker compose"
                    else
                        COMPOSE_CMD="docker-compose"
                    fi
                    $COMPOSE_CMD down || true
                    $COMPOSE_CMD pull || true
                    $COMPOSE_CMD up -d --build
                    $COMPOSE_CMD ps
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    sleep 5
                    curl -I --max-time 5 http://localhost:8000 || echo "WARNING: App not responding yet"
                '''
            }
        }
    }
    post {
        success { echo "✅ Jenkins pipeline completed successfully!" }
        failure { echo "❌ Pipeline failed — check logs." }
    }
}