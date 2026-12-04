
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application- v2'
                bat 'echo Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the application'
                bat 'echo All Tests Passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application'
                bat 'echo Deployment Successful'
            }
        }
    }
}
