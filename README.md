# 🚀 Enterprise End-to-End DevSecOps CI/CD & GitOps Pipeline

[![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Jenkins](https://img.shields.io/badge/CI-Jenkins-D24939?logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![ArgoCD](https://img.shields.io/badge/GitOps-ArgoCD-EF6144?logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![HashiCorp Vault](https://img.shields.io/badge/Secrets-HashiCorp_Vault-000000?logo=vault&logoColor=white)](https://www.vaultproject.io/)
[![SonarQube](https://img.shields.io/badge/Code%20Quality-SonarQube-4C9BD4?logo=sonarqube&logoColor=white)](https://www.sonarqube.org/)
[![Trivy](https://img.shields.io/badge/Vulnerability%20Scan-Trivy-1B6AC6?logo=aquasecurity&logoColor=white)](https://trivy.dev/)
[![JFrog Artifactory](https://img.shields.io/badge/Artifacts-JFrog-40BE46?logo=jfrog&logoColor=white)](https://jfrog.com/artifactory/)
[![Grafana](https://img.shields.io/badge/Monitoring-Grafana-F46800?logo=grafana&logoColor=white)](https://grafana.com/)

An enterprise-grade, production-ready **DevSecOps Continuous Integration & Continuous Delivery (CI/CD)** pipeline built with **Shift-Left Security**, **GitOps**, and **Automated Secrets Management**.

---

## 📌 Architecture Overview

This project automates the entire software delivery lifecycle—from code commit to Kubernetes deployment—integrating automated testing, static code analysis, vulnerability scanning, secure secret injection, artifact storage, automated PR creation, GitOps synchronization, monitoring, and real-time notifications.

![Pipeline Architecture](./images/pipeline.png)

---

## 🛠️ Tech Stack & Tooling

| Domain | Technology / Tool | Purpose |
| :--- | :--- | :--- |
| **Source Control** | Git & GitHub | Code repository & GitHub Webhooks trigger |
| **Continuous Integration** | Jenkins (Declarative Pipeline) | Pipeline orchestration & automated workflow execution |
| **Build & Test** | Maven, JUnit | Automated compilation, packaging, and unit test execution |
| **Code Quality & SAST** | SonarQube | Static code analysis, security hotspots, and Quality Gate enforcement |
| **Artifact Repository** | JFrog Artifactory | Versioned storage for built application artifacts (`.jar`) |
| **Containerization** | Docker | Multi-stage container image creation |
| **Vulnerability Scanning** | Aqua Security Trivy | Container image vulnerability scan and HTML reporting |
| **Report Storage** | AWS S3 | Long-term archival for security scan audit trails |
| **Secrets Management** | HashiCorp Vault | AppRole-based dynamic secret injection (eliminating hardcoded secrets) |
| **Container Registry** | Docker Hub | Central registry for scanned container images |
| **GitOps & Continuous Delivery**| ArgoCD | Declarative GitOps deployment and auto-sync to Kubernetes |
| **Orchestration & Cloud** | AWS EKS (Kubernetes) | High-availability container workload runtime |
| **Observability & Metrics** | Prometheus & Grafana | Real-time cluster metrics, pod health, and dashboard monitoring |
| **ChatOps / Notifications** | Slack | Instant alerts for build statuses, test outcomes, and ArgoCD sync events |

---

## 🔄 End-to-End Pipeline Workflow

```
[ Git Push / Webhook ]
        │
        ▼
[ Jenkins Pipeline Triggered ]
        │
        ├─► 1. Checkout Application Code
        ├─► 2. Build & Unit Test (Maven + JUnit)
        ├─► 3. SAST Scan & Quality Gate Evaluation (SonarQube)
        │      └── 🛑 Pipeline aborts if Quality Gate fails
        ├─► 4. Upload Immutable Artifacts to JFrog Artifactory
        ├─► 5. Build Docker Image (Tagged with Build ID + Git Commit SHA)
        ├─► 6. Container Image Security Scan (Trivy)
        │      └── 📤 Archive HTML Scan Report to AWS S3
        ├─► 7. Secure Credential Retrieval from HashiCorp Vault
        ├─► 8. Push Container Image to Docker Hub
        ├─► 9. Update Kubernetes Deployment Manifest in GitOps Repo
        ├─► 10. Automated Feature Branch Push & Pull Request Creation (GitHub CLI)
        └─► 11. Real-Time ChatOps Alerts (Slack)
        │
        ▼
[ PR Merged to Main Branch ]
        │
        ▼
[ ArgoCD GitOps Sync Engine ]
        │
        ├─► Pulls updated Kubernetes manifests
        ├─► Syncs state to AWS EKS Cluster (Self-Healing & Auto-Pruning)
        └─► Sends Sync Status Alert to Slack
        │
        ▼
[ Live Application on EKS Cluster + Prometheus/Grafana Monitoring ]
```

---

## 🛡️ Key DevSecOps & GitOps Highlights

- **Zero Hardcoded Secrets**: HashiCorp Vault AppRole authentication dynamically injects credentials only at runtime during the pipeline execution.
- **Strict Quality Gates**: SonarQube quality gates automatically fail the build if vulnerabilities, code smells, or security hotspots exceed defined thresholds.
- **Container Vulnerability Shielding**: Aqua Trivy scans all container layers before pushing to the registry; HTML reports are saved to Amazon S3 for compliance and security audit trails.
- **GitOps Single Source of Truth**: Jenkins never deploys directly to Kubernetes. Instead, it creates an automated Pull Request against the GitOps repository. Once reviewed and merged, ArgoCD automatically reconciles the desired state on the EKS cluster.
- **Self-Healing & Observability**: ArgoCD ensures zero cluster configuration drift with automated self-healing, while Prometheus and Grafana provide instant visual metrics into cluster health.

---

## 📊 Visual Proof of Execution & Dashboards

### 1. Jenkins Declarative Pipeline Execution
Full end-to-end pipeline execution timeline showing all stages executing successfully:
![Jenkins Pipeline Execution](./images/jenkins.png)

### 2. SonarQube Code Quality & Security Gate
SonarQube dashboard validating that the project successfully passed the Quality Gate:
![SonarQube Dashboard](./images/sonarqube.png)
![SonarQube Quality Gate](./images/quality-gate.png)

### 3. Trivy Container Vulnerability Scan & S3 Storage
Security scan outputs and HTML report archival to AWS S3:
![Trivy Scan Results](./images/Screenshot%20from%202023-06-23%2023-59-22.png)
![Trivy Report in S3](./images/trivy-report.png)

### 4. HashiCorp Vault AppRole Integration
Secure credential management and AppRole access for Jenkins:
![Vault AppRole](./images/approleVault.png)

### 5. Automated GitOps Pull Request & Manifest Updates
Automated image tag update and Pull Request creation against the manifest repository:
![Updated Image Tag](./images/Screenshot%20from%202023-06-24%2000-06-51.png)
![GitHub PR Created](./images/pr.png)

### 6. ArgoCD GitOps Deployment & Application Topology
ArgoCD actively managing and auto-syncing application health in the Kubernetes cluster:
![ArgoCD Application Dashboard](./images/argocd.png)

### 7. Live Application Running on AWS EKS
Production Java Spring Boot application deployed and accessible via Kubernetes Service:
![Application Running](./images/Screenshot%20from%202023-06-22%2023-24-29.png)

### 8. Observability: Prometheus & Grafana Dashboards
Real-time infrastructure and application performance monitoring:
![Prometheus Metrics](./images/Screenshot%20from%202023-06-22%2023-20-00.png)
![Grafana Dashboard](./images/Screenshot%20from%202023-06-22%2023-19-50.png)

### 9. ChatOps: Real-Time Slack Notifications
Automated notifications for pipeline status and ArgoCD deployment sync events:
![Jenkins Slack Notification](./images/Screenshot%20from%202023-06-22%2023-24-05.png)
![ArgoCD Slack Notification](./images/Screenshot%20from%202023-06-22%2023-58-34.png)

---

## 📁 Repository Structure

```plaintext
.
├── Dockerfile              # Multi-stage Docker container build definition
├── Jenkinsfile             # Declarative Jenkins CI/CD pipeline script
├── pom.xml                 # Maven dependencies & build configuration
├── src/                    # Spring Boot application source code & tests
└── images/                 # Architecture diagrams, metrics, logs & screenshots
```
