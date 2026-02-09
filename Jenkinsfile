pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = 'dockerhub-creds'
        DEV_REPO = 'akashshining/myapp-dev'
        PROD_REPO = 'akashshining/myapp-prod'
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'dev') {
                        dockerImage = docker.build("${DEV_REPO}:latest")
                    } 
                    else if (env.BRANCH_NAME == 'master') {
                        dockerImage = docker.build("${PROD_REPO}:latest")
                    } 
                    else {
                        echo "Not dev or master branch. Skipping build."
                    }
                }
            }
        }

        stage('Push Docker Image') {
            when {
                anyOf {
                    branch 'dev'
                    branch 'master'
                }
            }
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', DOCKERHUB_CREDENTIALS) {
                        dockerImage.push()
                    }
                }
            }
        }
    }
}
