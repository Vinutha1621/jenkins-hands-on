pipeline {
    agent {
        label 'linux-agent'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                script {
                    try {
                        sh 'exit 1'
                    }
                    catch (Exception e) {
                        echo 'Test stage encountered an error!'
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}
