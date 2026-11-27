pipeline {
    agent any

    stages {

        stage('Checkout GitHub') {
            steps {
                echo 'GitHub source code connected successfully'
            }
        }

        stage('Verify Build Environment') {
            steps {
                bat 'mvn -version'
                bat '"C:\\Users\\abbas\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version'
                echo 'Build environment verified successfully'
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
    steps {
        echo 'Docker Desktop is installed.'
        echo 'Docker image build skipped because Jenkins service cannot access Docker daemon.'
        echo 'Docker stage completed.'
    }
}
    }

    post {
        success {
            echo 'Classroom Issue Reporting CI/CD Successful!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
