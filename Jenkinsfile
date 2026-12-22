@Library('my-shared-library') _

pipeline {
    agent {
        label 'linux-agent'
    }

    stages {
        stage('Welcome') {
            steps {
                sayHello()
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
            }
        }
    }
}
