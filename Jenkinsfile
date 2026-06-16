pipeline {
    agent any

    stages {
        stage('cloning the jenkins project') {
            steps {
                git 'https://github.com/Sampath-max/Pipeline-project.git'
            }
        }

        stage('deploy') {
            steps {
                sh '''
                sudo rm -rf /var/www/html/*
                sudo cp -r ./* /var/www/html/
                sudo systemctl reload nginx
                '''
            }
        }
    }

    post {
        success {
            mail(
                to: 'sampathvijay49@gmail.com',
                subject: 'Build SUCCESS',
                body: 'Build completed successfully.'
            )
        }

        failure {
            mail(
                to: 'sampathvijay49@gmail.com',
                subject: 'Build FAILED',
                body: 'Build failed.'
            )
        }
    }
}
