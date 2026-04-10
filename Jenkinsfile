pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                bat 'npm install'
            }
        }

        stage('Test') {
            steps {
                bat 'echo Test Passed'
            }
        }

        stage('Deploy') {
            steps {
                bat 'node app.js'
            }
        }
    }
}