pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                // Jenkins automatically checks out your repo from SCM
                // This is optional, but kept for clarity
                git 'https://github.com/Sampath-max/Pipeline-project.git'
            }
        }

        stage('Build Java Project') {
            steps {
                sh '''
                javac Test.java
                java Test
                '''
            }
        }

        stage('Deploy Website') {
            steps {
                echo "Deploying website..."
                // Add your deployment commands here
            }
        }
    }

    post {
        success {
            echo "Build SUCCESS"
        }
        failure {
            echo "Build FAILED"
        }
    }
}
