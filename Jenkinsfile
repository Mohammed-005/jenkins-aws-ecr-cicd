
pipeline {
    agent {
        label 'linux'
    }

    environment {
        APP_NAME = 'jenkins-demo'
        APP_VERSION = '1.0'
        ENVIRONMENT = 'development'
        AWS_ACCOUNT_ID = credentials('aws-account-id')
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

        stage('Verify Kubernetes OIDC Token') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'jenkins-kubernetes-oidc-token',
                        variable: 'K8S_OIDC_TOKEN_FILE'
                    )
                ]) {
                    sh '''
                        python3 - "$K8S_OIDC_TOKEN_FILE" <<'PY'
import base64
import json
import sys

token = open(sys.argv[1]).read().strip()
parts = token.split(".")

header = parts[0]
header += "=" * (-len(header) % 4)
header = json.loads(base64.urlsafe_b64decode(header))

print("JWT header kid:", header.get("kid"))
print("JWT header alg:", header.get("alg"))

if len(parts) != 3:
    raise SystemExit("Invalid JWT structure")

payload = parts[1]
payload += "=" * (-len(payload) % 4)
claims = json.loads(base64.urlsafe_b64decode(payload))

for key in ("iss", "aud", "sub", "iat", "exp"):
    print(f"{key}: {claims.get(key)}")
PY
                    '''
                }
            }
        }

        stage('Authenticate to Kubernetes') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'jenkins-kubernetes-oidc-token',
                        variable: 'K8S_OIDC_TOKEN_FILE'
                    )
                ]) {
                    sh '''
                        set +x

                        KUBECONFIG_FILE="$(mktemp)"
                        trap 'rm -f "$KUBECONFIG_FILE"' EXIT
                        chmod 600 "$KUBECONFIG_FILE"

                        python3 - "$K8S_OIDC_TOKEN_FILE" "$KUBECONFIG_FILE" <<'PY'
import json
import sys

token_file, config_file = sys.argv[1:]

with open(token_file) as f:
    token = f.read().strip()

config = {
    "apiVersion": "v1",
    "kind": "Config",
    "clusters": [{
        "name": "kind",
        "cluster": {
            "server": "https://kind-control-plane:6443",
            "certificate-authority": "/etc/ssl/certs/kind-ca.crt"
        }
    }],
    "users": [{
        "name": "jenkins",
        "user": {"token": token}
    }],
    "contexts": [{
        "name": "jenkins",
        "context": {
            "cluster": "kind",
            "user": "jenkins",
            "namespace": "jenkins-demo"
        }
    }],
    "current-context": "jenkins"
}

with open(config_file, "w") as f:
    json.dump(config, f)
PY

                        export KUBECONFIG="$KUBECONFIG_FILE"

                        echo "Kubernetes identity:"
                        kubectl auth whoami

                        echo "Can read deployments?"
                        kubectl auth can-i get deployments

                        echo "Can patch deployments?"
                        kubectl auth can-i patch deployments

                        echo "Can read secrets? Expected: no"
if kubectl auth can-i get secrets; then
    echo "ERROR: Jenkins unexpectedly has secret access!"
    exit 1
else
    echo "PASS: Jenkins cannot read secrets."
fi
                    '''
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    /home/jenkins/.venvs/flask-ci/bin/pip install \
                        -r requirements-dev.txt
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    /home/jenkins/.venvs/flask-ci/bin/python -m pytest -v
                '''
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
                        "AWS_ROLE_ARN=arn:aws:iam::${AWS_ACCOUNT_ID}:role/jenkins-ecr-push-role",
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
                        "AWS_ROLE_ARN=arn:aws:iam::${AWS_ACCOUNT_ID}:role/jenkins-ecr-push-role",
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

        stage('Build and Push Image') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'jenkins-aws-oidc-token',
                        variable: 'AWS_WEB_IDENTITY_TOKEN_FILE'
                    )
                ]) {
                    withEnv([
                        "AWS_ROLE_ARN=arn:aws:iam::${AWS_ACCOUNT_ID}:role/jenkins-ecr-push-role",
                        'AWS_ROLE_SESSION_NAME=jenkins-ecr-build',
                        'AWS_DEFAULT_REGION=ap-southeast-2'
                    ]) {
                        sh(script: '''#!/usr/bin/env bash
                            set +x
                            set -euo pipefail

                            umask 077

                            export ECR_REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.ap-southeast-2.amazonaws.com"

                            ECR_IMAGE="${ECR_REGISTRY}/devops-capstone-app:${BUILD_NUMBER}"

                            echo "Preparing ECR authentication..."

                            export DOCKER_CONFIG="$(mktemp -d)"

                            trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                            aws ecr get-login-password \
                                --region "$AWS_DEFAULT_REGION" |
                                /home/jenkins/.venvs/flask-ci/bin/python -c '
import sys, json, base64, os

password = sys.stdin.read().strip()

auth = base64.b64encode(
    ("AWS:" + password).encode()
).decode()

config = {
    "auths": {
        os.environ["ECR_REGISTRY"]: {
            "auth": auth
        }
    }
}

config_path = os.path.join(
    os.environ["DOCKER_CONFIG"],
    "config.json"
)

with open(config_path, "w") as f:
    json.dump(config, f)
'

                            echo "ECR authentication configuration created."

                            echo "Building and pushing ${ECR_IMAGE}..."

                            /usr/local/bin/buildctl \
                                --addr tcp://jenkins-buildkit:1234 \
                                --tlscacert /etc/buildkit/client/ca-cert.pem \
                                --tlscert /etc/buildkit/client/client-cert.pem \
                                --tlskey /etc/buildkit/client/client-key.pem \
                                build \
                                --frontend dockerfile.v0 \
                                --local context=. \
                                --local dockerfile=. \
                                --output "type=image,name=${ECR_IMAGE},push=true" \
                                --progress=plain

                            echo "Image successfully pushed to ECR."
                        ''')
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'jenkins-kubernetes-oidc-token',
                        variable: 'K8S_OIDC_TOKEN_FILE'
                    )
                ]) {
                    sh '''
                        set +x
                        set -euo

                        KUBECONFIG_FILE="$(mktemp)"
                        trap 'rm -f "$KUBECONFIG_FILE"' EXIT
                        chmod 600 "$KUBECONFIG_FILE"

                        python3 - "$K8S_OIDC_TOKEN_FILE" "$KUBECONFIG_FILE" <<'PY'
import json
import sys

token_file, config_file = sys.argv[1:]

with open(token_file) as f:
    token = f.read().strip()

config = {
    "apiVersion": "v1",
    "kind": "Config",
    "clusters": [{
        "name": "kind",
        "cluster": {
            "server": "https://kind-control-plane:6443",
            "certificate-authority": "/etc/ssl/certs/kind-ca.crt"
        }
    }],
    "users": [{
        "name": "jenkins",
        "user": {"token": token}
    }],
    "contexts": [{
        "name": "jenkins",
        "context": {
            "cluster": "kind",
            "user": "jenkins",
            "namespace": "jenkins-demo"
        }
    }],
    "current-context": "jenkins"
}

with open(config_file, "w") as f:
    json.dump(config, f)
PY

                        export KUBECONFIG="$KUBECONFIG_FILE"

                        ECR_IMAGE="${AWS_ACCOUNT_ID}.dkr.ecr.ap-southeast-2.amazonaws.com/devops-capstone-app:${BUILD_NUMBER}"

                        echo "Deploying image: $ECR_IMAGE"

                        sed "s|IMAGE_TO_BE_SET_BY_JENKINS|$ECR_IMAGE|g" \
                            k8s-deployment.yaml |
                            kubectl apply -f -

                        echo "Waiting for Deployment rollout..."

                        kubectl rollout status deployment/jenkins-demo \
                            -n jenkins-demo \
                            --timeout=180s

                        echo "Checking deployed pods..."
                        kubectl get pods -n jenkins-demo \
                            -l app=jenkins-demo

                        echo "Deployment completed successfully."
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
