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

        stage('Environment Information') {
            steps {
                echo "Job Name: ${env.JOB_NAME}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Workspace: ${env.WORKSPACE}"
                echo "Node Name: ${env.NODE_NAME}"
                echo "Git Branch: ${env.GIT_BRANCH}"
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
