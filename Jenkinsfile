pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                echo 'Hello World'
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
