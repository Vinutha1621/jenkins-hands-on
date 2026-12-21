pipeline {
    agent {
        label 'linux-agent'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building application - Version 2'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}
