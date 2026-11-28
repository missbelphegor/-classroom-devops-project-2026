
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Maven Build') {
            steps {
                dir('backend/classroom-backend') {
                    bat 'mvn clean package'
                }
            }
        }

        stage('Frontend Build') {
            steps {
                bat 'npm install'
                bat 'npm run build'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t classroom-issue-reporting:v1 .'
            }
        }

        stage('Kubernetes Deploy') {
            steps {
                bat 'kubectl --kubeconfig="C:\\ProgramData\\Jenkins\\.kube\\config" apply -f k8s/deployment.yaml --validate=false'
                bat 'kubectl --kubeconfig="C:\\ProgramData\\Jenkins\\.kube\\config" apply -f k8s/service.yaml --validate=false'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'CI/CD Pipeline failed. Check the console output.'
        }
    }
}
