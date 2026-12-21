pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Compiling Java application'
                bat 'javac App.java AppTest.java'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing automated tests'
                bat 'java AppTest'
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running Java application'
                bat 'java App'
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully'
        }
    }
}
