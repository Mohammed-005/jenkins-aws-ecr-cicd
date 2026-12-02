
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
                echo 'Building application...'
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
                        python3 -c '
import sys, json, base64
with open(sys.argv[1]) as f:
    token = f.read().strip()
parts = token.split(".")
if len(parts) != 3:
    raise SystemExit("Invalid JWT structure")
payload = parts[1]
payload += "=" * (-len(payload) % 4)
claims = json.loads(base64.urlsafe_b64decode(payload))
for key in ("iss", "aud", "sub", "iat", "exp"):
    print("{}: {}".format(key, claims.get(key)))
' "$OIDC_TOKEN_FILE"
                    '''
                }
            }
        }

        
        stage('Assume AWS IAM Role') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'jenkins-aws-oidc-token',
                        variable: 'AWS_WEB_IDENTITY_TOKEN_FILE'
                    )
                ]) {
                    withEnv([
                        'AWS_ROLE_ARN=arn:aws:iam::337405469571:role/jenkins-ecr-push-role',
                        'AWS_ROLE_SESSION_NAME=jenkins-ecr-build',
                        'AWS_DEFAULT_REGION=ap-southeast-2'
                    ]) {
                        sh '''
                            set +x
                            aws sts get-caller-identity
                        '''
                    }
                }
            }
        }

        stage('Verify ECR Authentication Permission') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'jenkins-aws-oidc-token',
                        variable: 'AWS_WEB_IDENTITY_TOKEN_FILE'
                    )
                ]) {
                    withEnv([
                        'AWS_ROLE_ARN=arn:aws:iam::337405469571:role/jenkins-ecr-push-role',
                        'AWS_ROLE_SESSION_NAME=jenkins-ecr-build',
                        'AWS_DEFAULT_REGION=ap-southeast-2'
                    ]) {
                        sh '''
                            set +x
                            aws ecr get-authorization-token \
                                --region ap-southeast-2 \
                                --query 'authorizationData[0].proxyEndpoint' \
                                --output text
                        '''
                    }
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
                    sh '''
                        if [ -n "$LAB_SECRET" ]; then
                            echo "Credential is available"
                        else
                            echo "Credential is missing"
                            exit 1
                        fi
                    '''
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
