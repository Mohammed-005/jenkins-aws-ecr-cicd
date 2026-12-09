# Jenkins CI/CD with AWS OIDC, Amazon ECR and Kubernetes

A hands-on CI/CD project that uses Jenkins to test a Flask application, build a container image with remote BuildKit, push the image to Amazon ECR, and deploy it to Kubernetes.

The project demonstrates short-lived AWS credentials through OpenID Connect (OIDC), mutual TLS (mTLS) between the Jenkins agent and BuildKit, and Kubernetes RBAC for deployment access.

> **Project status:** The direct Jenkins-to-Kubernetes deployment workflow is implemented. Argo CD / GitOps is a planned next phase and is not part of the current deployment flow.

## Overview

Jenkins checks out the repository, and the pipeline then:

1. Obtains a Kubernetes-audience OIDC token from Jenkins, verifies it, and authenticates to the Kubernetes API server.
2. Installs Python dependencies and runs pytest.
3. Inspects the AWS-audience OIDC token claims and exchanges the token with AWS STS for temporary credentials.
4. Verifies that ECR authentication is available.
5. Builds the container image using a remote BuildKit server over mTLS and pushes it to Amazon ECR, tagged with the Jenkins build number.
6. Updates the application Deployment in Kubernetes and checks the rollout status.

The application exposes a home endpoint and a health endpoint:

- `/` — returns the application message and version.
- `/health` — returns the application health status and is used by Kubernetes probes.

## Architecture

```mermaid
flowchart LR
    Dev["Developer pushes code"] --> Git["GitHub application repository"]
    Git --> J["Jenkins controller"]
    J --> A["Jenkins agent"]

    A -- "mTLS connection" --> B["Remote BuildKit server"]
    A -- "AWS OIDC JWT" --> STS["AWS STS"]
    STS -- "Temporary AWS credentials" --> A
    A -- "Push image" --> ECR["Amazon ECR"]

    A -- "Kubernetes OIDC JWT" --> K["Kubernetes API server"]
    K --> RBAC["Kubernetes RBAC"]
    RBAC --> D["Deployment in jenkins-demo"]

    Pages["GitHub Pages: OIDC discovery document + public JWKS"]
    Pages -. "Public verification information" .-> STS
    Pages -. "Public verification information" .-> K
```

GitHub Pages hosts the OIDC discovery document and public JWKS for the configured Jenkins issuer URL. It does **not** issue or sign Jenkins tokens. The Jenkins OIDC plugin signs the tokens using private signing keys held by Jenkins. The public metadata lives in the [`jenkins-oidc-metadata`](https://github.com/Mohammed-005/jenkins-oidc-metadata) repository.

<!-- TODO: add two screenshots here and uncomment:
![Jenkins stage view, all stages green](docs/images/stage-view.png)
![kubectl get pods -n jenkins-demo](docs/images/pods.png)
-->

## Technology stack

- **CI/CD:** Jenkins Pipeline
- **Source control:** Git and GitHub
- **Application:** Python, Flask and Gunicorn
- **Testing:** pytest
- **Container build:** BuildKit
- **Container registry:** Amazon Elastic Container Registry (ECR)
- **Cloud identity:** AWS IAM OIDC federation and AWS STS
- **Orchestration:** Kubernetes (kind in the local lab)
- **Kubernetes access control:** OIDC authentication and RBAC
- **Build transport security:** mTLS with a private CA

## How authentication works

### Jenkins to AWS

1. The Jenkins OIDC Provider plugin generates a JWT for the pipeline and signs it with its private signing key.
2. The token includes claims such as `iss` (issuer), `aud` (audience) and `sub` (subject / pipeline identity).
3. The configured issuer URL is `https://mohammed-005.github.io/jenkins-oidc-metadata`.
4. GitHub Pages hosts the issuer discovery document and JWKS containing public signing keys.
5. An AWS IAM OIDC identity provider is registered for that issuer URL.
6. The IAM role trust policy checks the federated provider, the `sts.amazonaws.com` audience and the expected Jenkins job subject.
7. Jenkins calls `sts:AssumeRoleWithWebIdentity`. AWS STS validates the token and, if the trust conditions pass, returns temporary credentials.
8. Jenkins uses those temporary credentials to authenticate to ECR.

The private signing key is not published. Only public key material belongs in the JWKS.

### Jenkins to Kubernetes

1. Jenkins obtains a separate OIDC token with the Kubernetes audience (`kubernetes`).
2. The Kubernetes API server is configured to trust the Jenkins issuer and validate the token's signature and claims.
3. The API server maps the token subject to a username of the form `jenkins:<subject>`.
4. Kubernetes RBAC evaluates that identity against the RoleBinding in the `jenkins-demo` namespace.
5. The `jenkins-deployer` Role grants the pipeline the permissions required for deployment and workload inspection.

The Jenkins identity has no direct RBAC permission to read Kubernetes Secrets. Note that deployment permissions can still have indirect security implications, so they should be tightly scoped and reviewed.

### Kubernetes ServiceAccount to AWS (ECR token refresher)

A separate Kubernetes workload refreshes the ECR image-pull Secret:

1. The `ecr-token-refresher` ServiceAccount is assigned to the CronJob.
2. Kubernetes provides a projected ServiceAccount token with the `sts.amazonaws.com` audience.
3. The CronJob exchanges that token with AWS STS using web identity federation.
4. The assumed IAM role obtains an ECR authorization token.
5. The CronJob creates or updates the `aws-ecr-secret` image-pull Secret in the configured namespaces.

This mechanism avoids storing a long-lived AWS access key in the CronJob. Kubernetes RBAC controls which namespaces and Secrets the refresher can update; AWS IAM controls its AWS permissions.

Output of a successful run in the lab cluster:

```text
Fetching ECR token using Kubernetes OIDC
Refreshing ECR secret in namespace: default
secret/aws-ecr-secret configured
Refreshing ECR secret in namespace: jenkins-demo
secret/aws-ecr-secret configured
Refreshing ECR secret in namespace: jenkins-testing
secret/aws-ecr-secret configured
Refreshing ECR secret in namespace: jenkins-production
secret/aws-ecr-secret configured
ECR secrets refreshed successfully
```

## Security design

- **No long-lived AWS access keys in the Jenkins pipeline:** Jenkins uses OIDC federation and temporary STS credentials.
- **Separate OIDC audiences:** AWS and Kubernetes tokens use different audiences.
- **Scoped AWS trust:** The Jenkins IAM role trust policy checks the issuer, audience and expected job subject.
- **Scoped ECR permissions:** ECR publishing permissions should be limited to the required repository.
- **Kubernetes RBAC:** Jenkins is bound to a namespaced Role rather than broad cluster-admin permissions.
- **No direct Secret-read permission for Jenkins:** The Jenkins RBAC Role does not grant `get`, `list` or `watch` on Secrets.
- **No delete permission:** The Role can create, update and patch Deployments but cannot delete them.
- **mTLS to BuildKit:** The Jenkins agent and BuildKit server authenticate each other using certificates signed by a private CA.
- **Public JWKS only:** The GitHub Pages metadata repository contains the discovery document and public keys only. Private signing keys and TLS private keys remain outside Git.

> Denying direct Secret API access is not a complete boundary if an identity can create or modify workloads. A workload may be able to access Secrets indirectly. Review deployment permissions and admission controls before using this design in production.

## Repository structure

```text
jenkins-aws-ecr-cicd/
├── Jenkinsfile
├── Dockerfile
├── app.py
├── requirements.txt
├── requirements-dev.txt
├── README.md
├── k8s-deployment.yaml
├── k8s/
│   └── rbac/
│       ├── role.yaml
│       └── rolebinding.yaml
└── tests/
    └── test_app.py
```

Python cache directories, virtual environments and test cache files are generated locally and are excluded through `.gitignore`.

## Pipeline stages

The Jenkins pipeline runs these stages in order:

1. **Welcome** — displays basic pipeline information.
2. **Agent Information** — displays details of the Jenkins agent.
3. **Selected Environment** — displays the selected deployment environment.
4. **Application Information** — displays application settings.
5. **Verify Kubernetes OIDC Token** — obtains and checks the Kubernetes-audience token.
6. **Authenticate to Kubernetes** — prepares temporary Kubernetes access using the OIDC token and cluster CA.
7. **Install Dependencies** — installs the Python project dependencies.
8. **Run Tests** — runs pytest against the Flask application.
9. **Inspect OIDC Token Claims** — checks the AWS-audience token claims.
10. **Assume AWS IAM Role** — exchanges the token with AWS STS.
11. **Verify ECR Authentication Permission** — checks that ECR authentication is available.
12. **Build and Push Image** — builds through remote BuildKit over mTLS and pushes the image to ECR.
13. **Deploy to Kubernetes** — updates the Deployment with the image built for that Jenkins run and checks rollout status.

The image is tagged with the Jenkins build number (`${BUILD_NUMBER}`).

## Kubernetes RBAC

The repository contains the Jenkins deployment Role and RoleBinding in `k8s/rbac/`.

The `jenkins-deployer` Role is namespaced to `jenkins-demo` and grants:

| Resource | Verbs |
|---|---|
| `deployments` (apps) | `get`, `list`, `watch`, `create`, `update`, `patch` |
| `replicasets` (apps) | `get`, `list`, `watch` |
| `pods`, `services` | `get`, `list`, `watch` |

The RoleBinding connects the Jenkins OIDC identity (`jenkins:http://localhost:8080/job/jenkins-demo-pipeline/`) to that Role.

Apply the manifests with:

```bash
kubectl apply -f k8s/rbac/
```

The Kubernetes API server must already be configured to trust the Jenkins OIDC issuer. Applying RBAC manifests alone does not configure API-server OIDC authentication.

## Prerequisites

This project assumes you have:

- A running Jenkins controller with the Jenkins OIDC Provider plugin configured.
- A Jenkins agent with Git, Java, Python, AWS CLI, `kubectl` and BuildKit client tools.
- A reachable remote BuildKit server configured for mTLS.
- An AWS account with an ECR repository and an IAM OIDC provider for the configured issuer.
- An IAM role with a trust policy scoped to the Jenkins token claims and ECR permissions scoped to the target repository.
- A Kubernetes cluster with OIDC authentication configured for the Jenkins issuer.
- A namespace and RBAC resources for the Jenkins deployment identity.
- A GitHub Pages repository hosting the OIDC discovery document and public JWKS.

The local lab uses kind. A production deployment needs stable, secure network connectivity between Jenkins, BuildKit, AWS and the Kubernetes API server.

## Configuration values used in this lab

- **Jenkins job:** `jenkins-demo-pipeline`
- **Jenkins AWS OIDC credential ID:** `jenkins-aws-oidc-token`
- **Jenkins Kubernetes OIDC credential ID:** `jenkins-kubernetes-oidc-token`
- **Jenkins issuer URL:** `https://mohammed-005.github.io/jenkins-oidc-metadata`
- **AWS region:** `ap-southeast-2`
- **ECR repository:** `devops-capstone-app`
- **Kubernetes namespace:** `jenkins-demo`
- **Kubernetes Deployment:** `jenkins-demo`

These values describe the learning environment. Replace them with your own values when reproducing the project. Do not commit private keys, credentials, kubeconfig files containing credentials, or secret values.

## Verification

Check the Deployment and Pods:

```bash
kubectl get deployment jenkins-demo -n jenkins-demo
kubectl get pods -n jenkins-demo
```

Check the Jenkins identity's permissions. Run these with an admin kubeconfig, **impersonating the Jenkins identity** (a plain `kubectl auth can-i` would test your own admin permissions, not Jenkins'):

```bash
JENKINS_USER="jenkins:http://localhost:8080/job/jenkins-demo-pipeline/"

kubectl auth can-i get secrets        -n jenkins-demo --as="$JENKINS_USER"   # expected: no
kubectl auth can-i patch deployments  -n jenkins-demo --as="$JENKINS_USER"   # expected: yes
kubectl auth can-i delete deployments -n jenkins-demo --as="$JENKINS_USER"   # expected: no
kubectl auth can-i get pods           -n jenkins-demo --as="$JENKINS_USER"   # expected: yes
```

After starting a port-forward, test the application health endpoint:

```bash
kubectl port-forward deployment/jenkins-demo -n jenkins-demo 5000:5000
```

In another terminal:

```bash
curl http://localhost:5000/health
```

Expected response:

```json
{"status":"healthy"}
```

## Troubleshooting

### AWS STS: `Not authorized to perform sts:AssumeRoleWithWebIdentity`

Check that the token is valid and that its `iss`, `aud` and `sub` claims match the AWS IAM OIDC provider and role trust policy. Confirm that the provider ARN in `Principal.Federated` is correct and that the token's `kid` has a matching public key in the published JWKS.

### ECR push: `denied: not authorized`

Confirm that Jenkins assumed the expected role:

```bash
aws sts get-caller-identity
```

Then check the AWS region, ECR repository name, ECR authorization and the role's required ECR upload and image-push permissions.

### Kubernetes: `Forbidden`

Check the token issuer, audience and subject, the API-server OIDC configuration, and whether the RoleBinding references the exact authenticated Jenkins username (including the `jenkins:` prefix) and the correct Role and namespace.

### Jenkins job waits for an executor

Check that the agent is online, has an available executor, and has the label requested by the Jenkinsfile. Then inspect the agent container and connection logs.

### Jenkins disk is full

Check filesystem and inode usage (`df -h` and `df -i`), then identify large Jenkins, Docker and BuildKit directories before removing anything. Do not blindly delete Jenkins home directories, Docker volumes or build data.

### OIDC signing-key rotation

Publish the new public key in JWKS before switching the signer to the new private key. Keep the old public key available until tokens signed with it have expired and no longer need verification. Never publish private signing-key material.

## Limitations and future improvements

- This is a learning lab; Jenkins currently runs on `localhost`, and the Jenkins job subject reflects that URL.
- Production should use a stable HTTPS Jenkins URL and a carefully designed issuer and subject strategy.
- Images are tagged with the Jenkins build number, which can repeat if Jenkins is rebuilt. Adding the Git commit SHA to the tag would make tags unique and traceable.
- Use dedicated or ephemeral agents, secure backups, monitoring and alerting.
- Review and further restrict IAM and Kubernetes permissions.
- Consider Kubernetes admission controls to constrain what Jenkins can deploy.
- Manage Jenkins configuration as code and pin plugin versions.
- The next planned phase is **Jenkins CI + Argo CD GitOps CD**, where Jenkins builds and pushes images and updates a GitOps repository, while Argo CD reconciles the desired state into Kubernetes.
