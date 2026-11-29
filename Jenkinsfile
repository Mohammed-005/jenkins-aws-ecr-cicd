pipeline {
    agent {
        label 'linux'
    }

    stages {
        stage('Welcome') {
            steps {
                echo 'Welcome to the Jenkins Pipeline!'
            }
        }

        stage('Agent Information') {
            steps {
                echo 'Checking Linux Agent...'
                sh 'whoami'
                sh 'hostname'
                sh 'java -version'
            }
        }

        stage('Build') {
            steps {
                echo 'Building applications...'
                sh 'mkdir -p output'
                sh 'echo "My application version 1.0" > output/app.txt'
                sh 'cat output/app.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests...'
                sh 'test -f output/app.txt'
                sh 'false'
                sh 'echo "All tests passed!"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please check the logs for details.'
        }

        always {
            echo 'Pipeline execution finished. Cleaning up...'
        }
    }
}
