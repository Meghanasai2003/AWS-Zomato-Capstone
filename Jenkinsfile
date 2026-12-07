pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        ECR_REGISTRY = '259887029456.dkr.ecr.us-east-1.amazonaws.com'
        IMAGE = "${ECR_REGISTRY}/zomato"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE:$BUILD_NUMBER .'
            }
        }

        stage('Push to AWS ECR') {
            steps {
                sh '''
                aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
                docker push $IMAGE:$BUILD_NUMBER
                '''
            }
        }

        stage('Deploy to EKS Staging') {
            steps {
                sh '''
                kubectl set image deployment/zomato-app '*='$IMAGE:$BUILD_NUMBER -n zomato-staging
                kubectl rollout status deployment/zomato-app -n zomato-staging --timeout=300s
                kubectl get all -n zomato-staging
                '''
            }
        }
    }

    post {
        success {
            echo 'Zomato deployment successful!'
        }
        failure {
            echo 'Zomato deployment failed!'
        }
    }
}
