pipeline {
    agent {
        label 'linux'
    }

    environment {
        APP_NAME = 'jenkins-demo'
        APP_VERSION = '1.0'
        ENVIRONMENT = 'development'
    }

    parameters {
        choice(
            name: 'DEPLOY_ENV',
            choices: ['development', 'testing', 'production'],
            description: 'Select deployment environment'
        )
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

        stage('Selected Environment') {
            steps {
                echo "Selected environment: ${params.DEPLOY_ENV}"
            }
        }

        stage('Application Information') {
            steps {
                echo "Application Name: ${APP_NAME}"
                echo "Application Version: ${APP_VERSION}"
                echo "Environment: ${ENVIRONMENT}"
            }
        }

        stage('Build') {
            steps {
                echo 'Building applications...'
                sh 'mkdir -p output'
                sh 'echo "My application version 1.0" > output/app.txt'
                sh 'cat output/app.txt'

                archiveArtifacts artifacts: 'output/**'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests...'
                sh 'test -f output/app.txt'
                sh 'echo "All tests passed!"'
            }
        }

        
        stage('Inspect OIDC Token Claims') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'jenkins-aws-oidc-token',
                        variable: 'OIDC_TOKEN_FILE'
                    )
                ]) {
                    sh '''
                        set +x
                        python3 - "$OIDC_TOKEN_FILE" <<'PY'
                        import sys
                        import json
                        import base64
                        
                        with open(sys.argv[1]) as f:
                            token = f.read().strip()
                        
                        payload = token.split('.')[1]
                        payload += '=' * (-len(payload) % 4)
                        
                        claims = json.loads(
                            base64.urlsafe_b64decode(payload)
                        )
                        
                        for key in ('iss', 'aud', 'sub', 'iat', 'exp'):
                            print(f"{key}: {claims.get(key)}")
                        PY
                                    '''
                }
            }
        }
        

        stage('Credential Binding') {
            steps {
                echo 'Using credentials from Jenkins...'

                withCredentials([
                    string(
                        credentialsId: 'lab-secret',
                        variable: 'LAB_SECRET'
                    )
                ]) {
                    sh 'test -n "$LAB_SECRET" && echo "Credential is available" || echo "Credential is missing"'
                }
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
            cleanWs()
        }
    }
}
