# automatic-transmission Ecosystem

## System Overview

This repository collection provides a comprehensive, over-engineered media automation ecosystem that serves both as a functional home media management solution and as a demonstration of enterprise-grade architecture patterns. The system automates the discovery, downloading, classification, and organization of media content through a pipeline of interconnected services deployed on Kubernetes.

## Wiki Navigation

| Repository                                 | Description                       | 
|--------------------------------------------|-----------------------------------|
| [architecture](https://github.com/x81k25/automatic-transmission/wiki/architecture) | all the cool diagrams are in here |


## Purpose

This ecosystem serves two primary goals:

1. **Practical Application**: A fully-automated home media management environment for personal use, handling everything from content discovery to organized presentation.

2. **Learning & Demonstration**: An intentionally over-engineered showcase of industry best practices including containerization, GitOps, infrastructure as code, microservices architecture, and CI/CD pipelines.

## Core Components

| Repository | Description | Primary Function |
|------------|-------------|------------------|
| [automatic-transmission](https://github.com/x81k25/automatic-transmission) | Python-based media automation system | End-to-end pipeline for media collection, filtering, and organization |
| [automatic-transmission-daemon](https://github.com/x81k25/automatic-transmission-daemon) | Dockerized Transmission BitTorrent client | Download component for media files via BitTorrent |
| [automatic-transmission-algo](https://github.com/x81k25/automatic-transmission-algo) | ML-based media curation algorithm | Media selection intelligence based on personalized preferences |
| [k3s-baremetal-terraform](https://github.com/x81k25/k3s-baremetal-terraform) | Terraform modules for infrastructure | Infrastructure as code for K3s, Rancher, ArgoCD, and services |
| [k8s-manifests](https://github.com/x81k25/k8s-manifests) | Kubernetes manifests repository | Application deployments via ArgoCD GitOps |

## Data & Service Flow

1. **Media Discovery**: RSS feeds monitored by automatic-transmission provide potential media sources
2. **Processing Pipeline**: Items flow through parsing, metadata collection, and filtering
3. **Download Management**: Qualified media is sent to transmission-daemon containers for downloading
4. **Media Organization**: Downloaded content is organized into a structured media library
5. **Presentation**: Organized content is served via Plex running in Kubernetes
6. **ML Integration** (Future): automatic-transmission-algo will provide recommendations and ratings

## Environment Architecture

### Infrastructure Layer
- **Hardware**: Bare metal server (recommended: GPU, 32GB RAM, 24+ threads)
- **Virtualization**: K3s lightweight Kubernetes
- **Storage**: SSD partitions optimized for media, databases, and services
- **Networking**: VPN integration for secure downloads

### Platform Layer
- **Cluster Management**: Rancher dashboard
- **GitOps**: ArgoCD deployment automation
- **Databases**: PostgreSQL instances for metadata and ML models
- **Container Registry**: GitHub Container Registry (GHCR)

### Application Layer
- **Media Download**: Transmission daemon containers
- **Media Pipeline**: automatic-transmission modules
- **Media Serving**: Plex Media Server
- **ML Components**: MLflow tracking and model serving
- **Management Interfaces**: PgAdmin4, ArgoCD UI, Rancher dashboard

## Deployment Order

1. **Infrastructure**: Deploy K3s using Terraform
   ```bash
   terraform init
   sudo terraform apply -target=module.k3s
   terraform apply
   ```

2. **Platform Services**: Deploy ArgoCD, PostgreSQL, and other services via Terraform and YAML manifests

3. **Media Services**: Deploy transmission-daemon and Plex via ArgoCD from k8s-manifests

4. **Application Logic**: Deploy or run automatic-transmission (future: as microservices)

5. **ML Components**: Deploy automatic-transmission-algo (future: as prediction service)

## Industry Best Practices Demonstrated

- **GitOps** - Application deployment through Git-based workflows
- **CI/CD** - Automated building and deployment of container images
- **IaC** - Infrastructure defined as code via Terraform
- **Containerization** - All services deployed as containers
- **Modular Architecture** - Loosely coupled components with single responsibilities
- **Environment Separation** - Development, staging, and production environments
- **Stateful Management** - Persistent data handling for media and databases
- **GPU Integration** - Hardware acceleration for transcoding
- **Observability** - (Future) Metrics and logging via Prometheus and Grafana

## Future Enhancements

- Migration of automatic-transmission to microservices architecture
- Integration of automatic-transmission-algo (reel-driver) for ML-based content selection
- Implementation of Prometheus and Grafana for monitoring
- React-based web interface for system management
- Enhanced automation through cron jobs and triggers

## Technical Requirements

- Linux server with sufficient storage for media library
- Experience with Linux shell commands and Kubernetes concepts
- Basic understanding of containerization and networking
- NVIDIA GPU (optional, for hardware transcoding)
- Valid VPN subscription with .ovpn file (for secure downloading)

## Getting Started

See the individual repository READMEs for detailed setup instructions:

1. Start with [k3s-baremetal-terraform](https://github.com/x81k25/k3s-baremetal-terraform) for infrastructure setup
2. Continue with [k8s-manifests](https://github.com/x81k25/k8s-manifests) for service deployment
3. Configure [automatic-transmission-daemon](https://github.com/x81k25/automatic-transmission-daemon) for downloading
4. Deploy [automatic-transmission](https://github.com/x81k25/automatic-transmission) for media pipeline automation
5. (Optional) Implement [automatic-transmission-algo](https://github.com/x81k25/automatic-transmission-algo) for ML features

## License

This project is licensed under the MIT License - see the LICENSE file for details.