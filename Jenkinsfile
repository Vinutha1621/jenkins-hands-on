pipeline {
    agent {
        label 'linux-agent'
    }

    stages {
        stage('Use Credentials') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'demo-secret',
                        variable: 'MY_SECRET'
                    )
                ]) {
                    sh '''
                        if [ -n "$MY_SECRET" ]; then
                            echo "Credential successfully accessed"
                        else
                            echo "Credential is missing"
                            exit 1
                        fi
                    '''
                }
            }
        }
    }
}
