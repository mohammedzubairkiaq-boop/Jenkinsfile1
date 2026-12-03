pipeline {
    agent any {
        stages {
            stage('checkout'){
                steps{
                    echo 'code checked'
                }
            }
            stage('build'){
                steps{
                    echo 'building'
                sh 'mkdir -p output && echo "build" > output/app-build.txt'

                }
            
            }
        }
    }
}