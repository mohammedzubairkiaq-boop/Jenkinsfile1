pipeline {
    agent { label 'agent-1' }

    stages {
        stage('Hello') {
            steps {
                echo 'Hello World'
                sh 'hostname && pwd'
                sh 'mkdir -p artifacts && echo "Build successful on $(date)" > artifacts/build-output.txt'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'artifacts/*.txt', fingerprint: true
        }
    }
}
