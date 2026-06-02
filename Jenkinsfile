pipeline {
    agent any

    stages {
        stage('Debug') {
            steps {
                sh '''
                echo $PATH
                which node
                which npm
                '''
            }
        }
        stage('Build') {
            steps {
                sh 'npm install'
            }
        }
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
    }
}
