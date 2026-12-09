
# Jenkins CI & GitOps — DevOps Capstone

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-Security_Scanning-blue)
![GitOps](https://img.shields.io/badge/GitOps-F05032?logo=git&logoColor=white)

## Project Overview

This project was developed as part of my professional DevOps training at John Bryce.

It demonstrates Jenkins-based Continuous Integration, dynamic Kubernetes build agents, automated application testing, container security scanning, Docker image publishing, and GitOps-based deployment using Helm and Argo CD.

The project represents a Jenkins-based implementation of my DevOps capstone, alongside a separate GitHub Actions implementation.

> **Important:** The complete Jenkins implementation is located in the [dev branch](https://github.com/hatif007/devops-final-exam/tree/dev).

---

## Key Engineering Features

- Jenkins Declarative Pipeline.
- Dynamic Kubernetes build agents.
- Multi-container build environment.
- Docker-in-Docker container builds.
- Automated Python testing with Pytest.
- Parallel Flake8 and Bandit security checks.
- Container vulnerability scanning with Trivy.
- Jenkins Credentials Management.
- Build-number-based Docker image versioning.
- Automated Docker Hub publishing.
- GitOps configuration updates using yq.
- Git change detection before committing.
- Helm-based Kubernetes deployments.
- Argo CD automated reconciliation.
- Separate DEV, QA and PRD deployment configurations.

---

## Architecture

```mermaid
flowchart TD
    A["GitHub - dev branch"] --> B["Jenkins Pipeline"]
    B --> C["Dynamic Kubernetes Agent"]
    C --> D["Python Dependency Installation"]
    D --> E["Pytest"]
    E --> F["Parallel Quality Checks"]
    F --> G["Flake8"]
    F --> H["Bandit"]
    G --> I["Docker Build"]
    H --> I
    I --> J["Trivy Security Scan"]
    J --> K["Docker Hub"]
    K --> L["Versioned Docker Image"]
    L --> M["Update GitOps DEV Values"]
    M --> N["Git Commit and Push"]
    N --> O["GitOps Repository"]
    O --> P["Argo CD"]
    P --> Q["Kubernetes DEV"]
    O --> R["Separate QA Configuration"]
    O --> S["Separate PRD Configuration"]
```

The Jenkins pipeline automates application validation, container publishing and DEV configuration updates.

QA and PRD promotion are not implemented in this Jenkinsfile. Automated environment promotion is demonstrated in the separate GitHub Actions project.

---

## Technology Stack

| Category | Technology |
|---|---|
| Programming | Python |
| Application | Flask |
| Source Control | Git, GitHub |
| CI | Jenkins |
| Build Agents | Kubernetes |
| Testing | Pytest |
| Code Quality | Flake8 |
| Static Security Analysis | Bandit |
| Containerization | Docker |
| Container Build | Docker-in-Docker |
| Container Registry | Docker Hub |
| Vulnerability Scanning | Trivy |
| Orchestration | Kubernetes |
| Package Management | Helm |
| Continuous Deployment | Argo CD |
| Deployment Methodology | GitOps |
| Configuration Automation | yq |
| Local Kubernetes | Minikube |

---

## Repository Structure

The complete implementation is available in the `dev` branch.

```text
devops-final-exam/
├── Jenkinsfile
├── Dockerfile
├── app.py
├── requirements.txt
├── first-deployment.yaml
├── tests/
│   └── test_app.py
├── jenkins/
│   ├── first-pod.yaml
│   ├── hello.yaml
│   └── values.yaml
├── devops-final-exam/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── ingress.yaml
└── README.md
```

## Branch Strategy

| Branch | Purpose |
|---|---|
| main | Initial application baseline and project overview |
| Feature | Initial containerization work |
| dev | Complete Jenkins CI implementation |
| qa | Baseline branch reserved for QA |
| prd | Baseline branch reserved for PRD |

Environment deployment configuration is managed separately in the GitOps repository.

---

## Jenkins Pipeline

[View Jenkinsfile](https://github.com/hatif007/devops-final-exam/blob/dev/Jenkinsfile)

The Jenkins pipeline uses a Kubernetes-based agent containing multiple specialized containers.

### Kubernetes Agent

```mermaid
flowchart TD
    A["Jenkins Controller"] --> B["Kubernetes Agent Pod"]
    B --> C["Python Container"]
    B --> D["Docker Container"]
    B --> E["Trivy Container"]
    B --> F["Git Container"]
    B --> G["yq Tools Container"]
```

| Container | Responsibility |
|---|---|
| Python | Dependency installation, tests and code analysis |
| Docker | Container building and publishing |
| Trivy | Security scanning tooling |
| Git | Repository operations |
| yq | YAML configuration updates |

The Docker-in-Docker container uses privileged mode. This is a laboratory implementation and would require additional security hardening in a production environment.

### Pipeline Stages

| Stage | Responsibility |
|---|---|
| Python Version | Verify Python environment |
| Install Dependencies | Install application and testing dependencies |
| Python QA Tests | Execute Pytest |
| Parallel Checks | Execute Flake8 and Bandit |
| Check Docker Engine | Verify Docker daemon availability |
| Build Docker Image | Build a versioned container image |
| Scan Docker Image | Execute Trivy vulnerability scanning |
| Push to Docker Hub | Publish the container image |
| Update GitOps Repository | Update DEV image configuration |
| Finish | Complete pipeline execution |

---

## Docker Image Versioning

Container images are versioned using the Jenkins build number.

```text
hatif007/devops-final-exam:<BUILD_NUMBER>
```

Historical example:

```text
hatif007/devops-final-exam:5
```

Docker Hub authentication is managed using Jenkins credential bindings and password-stdin.

---

## GitOps Automation

The Jenkins pipeline updates the deployment configuration in a separate repository:

[devops-final-exam-gitops](https://github.com/hatif007/devops-final-exam-gitops)

The automation performs the following operations:

1. Checkout the GitOps repository.
2. Read the current DEV image tag.
3. Update the image tag using yq.
4. Review configuration changes.
5. Stage the environment values file.
6. Check whether changes exist.
7. Commit and push only when required.
8. Allow Argo CD to reconcile the desired state.

```mermaid
flowchart LR
    A["Jenkins Build"] --> B["Docker Hub"]
    A --> C["Update DEV values.yaml"]
    C --> D{"Configuration Changed?"}
    D -->|Yes| E["Git Commit and Push"]
    D -->|No| F["Skip Commit"]
    E --> G["Argo CD"]
    G --> H["Kubernetes DEV"]
    B --> H
```

---

## Security and Quality

| Tool | Purpose |
|---|---|
| Pytest | Application functionality testing |
| Flake8 | Python code quality |
| Bandit | Static Python security analysis |
| Trivy | Container vulnerability scanning |
| Jenkins Credentials | Authentication credential handling |

Flake8, Bandit and Trivy findings are handled using Jenkins catchError.

This allows the pipeline to continue while reporting unstable stages.

A successful Jenkins build does not necessarily mean the container image is free of vulnerabilities.

---

## Historical Lab Results

The following results were recorded in the original project documentation on November 17, 2026.

They describe a historical laboratory execution and are not a live infrastructure status report.

### Jenkins Build #5

| Validation | Recorded Result |
|---|---|
| Jenkins Build | SUCCESS |
| Pytest | 3 tests passed |
| Flake8 | 7 style violations |
| Bandit | 1 Medium and 4 Low findings |
| Trivy | 51 High and 0 Critical findings |
| Docker Image | Published with tag 5 |
| GitOps Update | DEV tag changed from 22 to 5 |

The recorded GitOps commit was:

[056c95f](https://github.com/hatif007/devops-final-exam-gitops/commit/056c95f)

Trivy reported 46 Debian operating system findings and 5 Python-package findings.

These findings did not block image publishing because of the configured catchError behavior.

### Historical Kubernetes Environment Status

| Environment | Image Tag | Ready Replicas | Argo CD |
|---|---|---|---|
| DEV | 5 | 2/2 | Synced / Healthy |
| QA | 22 | 1/1 | Synced / Healthy |
| PRD | 22 | 5/5 | Synced / Healthy |

Only DEV was updated during the recorded Jenkins release.

QA and PRD remained on their previous image versions.

Minikube tunnel provided local LoadBalancer access through 127.0.0.1.

These results are preserved from the original lab documentation and have not been independently rerun during this README update.

---

## Running the Application Locally

### Prerequisites

- Git
- Docker

### Clone the implementation branch

```bash
git clone --branch dev https://github.com/hatif007/devops-final-exam.git
cd devops-final-exam
```

### Build Docker Image

```bash
docker build -t flask-jenkins-lab .
```

### Run Container

```bash
docker run --rm -p 8082:8082 flask-jenkins-lab
```

### Verify Application

```bash
curl http://localhost:8082/
curl http://localhost:8082/online
```

Expected status response:

```json
{
  "application": "alive",
  "status": "online"
}
```

---

## Automated Application Tests

The project includes three automated application tests:

- HTTP 200 response from the online endpoint.
- JSON response validation.
- HTTP 404 validation for an invalid endpoint.

```bash
pip install -r requirements.txt pytest
python -m pytest -v
```

[View Application Tests](https://github.com/hatif007/devops-final-exam/blob/dev/tests/test_app.py)

---

## Jenkins vs GitHub Actions

This capstone demonstrates two approaches to automated software delivery.

| Capability | Jenkins | GitHub Actions |
|---|---|---|
| Automated CI | Yes | Yes |
| Dynamic Kubernetes Build Agents | Yes | Not in application CI |
| Automated Testing | Yes | Yes |
| Docker Image Publishing | Yes | Yes |
| Security Scanning | Yes | Yes |
| GitOps DEV Update | Yes | Yes |
| Automated QA Promotion | Not implemented | Configured |
| Automated PRD Promotion | Not implemented | Configured |
| QA JSON Report | Not implemented | Configured |
| Slack Notifications | Not implemented | Configured |
| Manual PRD E2E Workflow | Not implemented | Configured |

Both CI implementations target the same GitOps repository. Concurrent configuration updates should be coordinated to prevent competing changes.

---

## Related Projects

| Repository | Description |
|---|---|
| [devops-final-exam-actions](https://github.com/hatif007/devops-final-exam-actions) | GitHub Actions CI/CD and automated release promotion |
| [devops-final-exam-gitops](https://github.com/hatif007/devops-final-exam-gitops) | Kubernetes, Helm and Argo CD multi-environment deployment |
| [devops-training-gitops](https://github.com/hatif007/devops-training-gitops) | Separate Helm and Argo CD training project |

---

## Future Improvements

- Enforce vulnerability thresholds before image publishing.
- Improve container build security.
- Replace privileged Docker-in-Docker where feasible.
- Pin container images using immutable digests.
- Coordinate concurrent GitOps updates.
- Extend automated deployment verification.
- Improve monitoring and alerting.
- Remove generated Python cache files from version control.
- Expand production readiness validation.

---

## Skills Demonstrated

- Jenkins Pipeline Development
- Kubernetes Build Agents
- Docker and Container Management
- CI/CD Automation
- DevSecOps Fundamentals
- Python Testing
- Git and GitHub
- Helm Chart Management
- GitOps Automation
- YAML Configuration Management
- Argo CD
- Release Engineering
- Infrastructure Troubleshooting
- Technical Documentation

---

## Author

**Yoav Barel**

Junior DevOps Engineer Candidate

Professional DevOps Training — John Bryce

Professional background in Oracle ERP Cloud Implementation and Software Quality Assurance.

Focused on Cloud Infrastructure, Kubernetes, CI/CD, Automation and GitOps.

[GitHub Profile](https://github.com/hatif007)

---

*Developed as a hands-on DevOps capstone demonstrating Jenkins-based CI, Kubernetes infrastructure, container security and declarative software delivery.*
