pipeline {
    agent any

    environment {
        PROJECT_ID = "your-project-id"
        IMAGE_NAME = "devops-app"
    }

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/your-username/devops-cicd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Tag Image') {
            steps {
                sh 'docker tag $IMAGE_NAME gcr.io/$PROJECT_ID/$IMAGE_NAME'
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push gcr.io/$PROJECT_ID/$IMAGE_NAME'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop devops-app || true
                docker rm devops-app || true
                docker run -d -p 80:5000 --name devops-app gcr.io/$PROJECT_ID/$IMAGE_NAME
                '''
            }
        }
    }
}
