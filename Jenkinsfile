pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/sidharthmanimaran/JENKINS--PROJECT-CI-CD-.git'
            }
        }

        stage('Check Files') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                # Create temp folder on Nginx server
                ssh -i /var/lib/jenkins/keypair.pem \
                -o StrictHostKeyChecking=no \
                ubuntu@13.232.201.86 "mkdir -p /tmp/website"

                # Copy files to Nginx server
                scp -i /var/lib/jenkins/keypair.pem \
                -o StrictHostKeyChecking=no \
                -r * \
                ubuntu@13.232.201.86:/tmp/website/

                # Move files to nginx directory
                ssh -i /var/lib/jenkins/keypair.pem \
                -o StrictHostKeyChecking=no \
                ubuntu@13.232.201.86 "
                sudo rm -rf /var/www/html/*
                sudo cp -r /tmp/website/* /var/www/html/
                sudo systemctl restart nginx
                "
                '''
            }
        }

    }

    post {
        success {
            echo "Deployment SUCCESS"
        }
        failure {
            echo "Deployment FAILED"
        }
    }
}
