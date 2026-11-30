# Local DevOps CI/CD Pipeline

A hands-on DevOps learning project that brings together a Java demo application, Jenkins-based CI, Docker image management, Kubernetes deployment and GitOps with ArgoCD.

This repository documents a practical implementation and learning exercise. It should be read alongside the referenced tutorial below; technologies and components should be considered implemented only where configuration and source files are present in the repository.

## Project overview

The workflow explored in this project:

```text
Application source
      |
      v
Jenkins / Maven build
      |
      v
Docker image
      |
      v
Docker Hub
      |
      v
Kubernetes (Minikube)
      |
      v
ArgoCD GitOps
```

Monitoring and logging tools are also explored through Helm-based deployment.

## Repository areas

| Path | Purpose |
|---|---|
| `demo-java-app/` | Java demo application |
| `ci/Jenkins/` | Jenkins pipeline scripts |
| `cd/argocd/argocd-basic.yaml` | ArgoCD application configuration |
| `helm/` | Helm charts used for Kubernetes deployment and observability |

## Technologies explored

- **CI/CD:** Jenkins, Maven
- **Containers:** Docker, Docker Hub
- **Orchestration:** Kubernetes, Minikube, kubectl, Helm
- **GitOps:** ArgoCD
- **Monitoring:** Prometheus, Grafana
- **Logging:** Filebeat, Elasticsearch and Kibana

## Getting started

Review the configuration files in the repository before running the project. The exact setup depends on the local Jenkins, Docker and Kubernetes environment.

## Learning reference and attribution

The implementation is based on a hands-on learning path and references the following tutorial by Deepak K.:

[Building a DevOps CI/CD Pipeline Locally](https://medium.com/@deepakkr35/building-a-devops-ci-cd-pipeline-locally-github-jenkins-maven-sonarqube-docker-dockerhub-ba5cf7d58074)

The original tutorial and its author are credited as a learning reference.

---

**Focus:** CI/CD fundamentals, containerization, Kubernetes deployment, GitOps and observability.
