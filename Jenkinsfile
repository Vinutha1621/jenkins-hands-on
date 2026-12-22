pipeline {
    agent { label 'linux-agent' }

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
                        echo 'Running tests...'
                        sh 'exit 1'
                    } catch (Exception e) {
                        env.TEST_FAILED = 'true'
                        echo "Test failed: ${e.message}"
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
            }
        }

        stage('Final Status') {
            steps {
                script {
                    if (env.TEST_FAILED == 'true') {
                        error('Pipeline failed because Test stage failed')
                    }
                }
            }
        }
    }
}
