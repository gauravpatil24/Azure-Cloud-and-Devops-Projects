# Azure DevOps Platform for a Microservices-Based E-commerce Application

> **Status:** Planned — implementation has not started.

## Project overview

Build an end-to-end DevOps platform for a small microservices-based e-commerce application. The project will demonstrate provisioning Azure infrastructure with Terraform, building and publishing container images, deploying workloads to Azure Kubernetes Service (AKS), exposing them securely, and monitoring the application.

This is a hands-on learning and portfolio project. We will implement it incrementally, understand each component, validate every stage, and document design decisions and troubleshooting.

## Goals

- Build a small e-commerce application composed of independently deployable services.
- Provision repeatable Azure infrastructure using modular Terraform.
- Separate infrastructure provisioning from application delivery.
- Implement CI/CD with reusable, multi-stage Azure Pipelines YAML.
- Package services with Docker and store images in Azure Container Registry (ACR).
- Deploy and manage workloads on AKS using Kubernetes and Helm.
- Apply secure identity, secrets, networking, ingress and TLS practices.
- Add monitoring, logging, operational documentation and deployment rollback.

## Planned application

The initial application scope is deliberately small. We will focus on the delivery platform rather than building a feature-complete commerce product.

| Component | Responsibility | Initial technology |
|---|---|---|
| Frontend | Product browsing and shopping interface | React |
| Product service | Product catalogue and details | Node.js / Express |
| User service | Registration and basic user flows | Node.js / Express |
| Order service | Cart/order creation and order status | Node.js / Express |
| Data store | Persistent application data | MongoDB Atlas |

Service boundaries and data ownership will be documented before implementation. We may adjust the design as we learn.

## Target architecture

1. Developers commit application or infrastructure changes to source control.
2. The **infrastructure pipeline** validates Terraform, creates a plan, pauses for approval where appropriate, and applies approved infrastructure changes.
3. Azure resources include a resource group, network components, ACR, AKS and Key Vault. Supporting resources will be added only when needed.
4. The **application pipeline** runs checks and tests, builds container images, tags them with traceable versions, and pushes them to ACR.
5. The deployment stage updates AKS using Helm charts and Kubernetes manifests.
6. NGINX Ingress routes inbound traffic. DNS and Cert-Manager provide a path to HTTPS using TLS certificates.
7. Workloads retrieve required secrets through an appropriate Key Vault integration and workload identity mechanism.
8. Azure Monitor / Container Insights provide cluster and workload visibility.

### Conceptual delivery flow

```text
                 Source control
                /              \
       Terraform changes     App changes
              |                  |
      Infrastructure CI     Application CI
      fmt / validate        lint / test / build
      plan / approval       Docker build / scan
      Terraform apply              |
              |                  ACR
       Azure resources              |
       VNet / AKS / KV          AKS deploy
                                  Helm upgrade
                                      |
                                Ingress / TLS
                                      |
                                 E-commerce app
                                      |
                              Azure monitoring
```

## Technology stack

The following is the intended stack. Some components are optional or may be revised after validating learning objectives, compatibility and cost.

### Cloud and infrastructure
- Microsoft Azure
- Azure Resource Groups
- Azure Virtual Network (VNet), subnets and network security controls
- Azure Kubernetes Service (AKS)
- Azure Container Registry (ACR)
- Azure Key Vault
- Azure Storage Account for Terraform remote state
- Azure Monitor and Log Analytics / Container Insights
- Azure DNS or an external DNS provider, depending on domain availability

### Infrastructure as Code
- Terraform
- Terraform Azure provider (`azurerm`); Kubernetes/Helm providers where appropriate
- Terraform modules
- Remote state in Azure Storage, with state locking/lease behavior
- Variables, outputs, data sources and environment-specific configuration

### Source control and CI/CD
- Azure Repos or the selected Git repository for application source
- Azure DevOps Pipelines
- Multi-stage YAML pipelines
- Pipeline templates and reusable steps
- Azure DevOps service connections
- Build artifacts, environment approvals and deployment gates where appropriate

### Containers and orchestration
- Docker
- Azure Container Registry
- Kubernetes
- Azure Kubernetes Service
- Kubernetes Deployments, Services, Namespaces, ConfigMaps and Secrets
- Resource requests and limits, probes and rolling updates
- Helm charts and values files

### Application
- React
- JavaScript / TypeScript (final choice to be confirmed)
- Node.js
- Express
- MongoDB Atlas
- REST APIs

### Traffic, certificates and security
- NGINX Ingress Controller
- Cert-Manager
- DNS
- TLS / HTTPS
- Azure Key Vault
- Microsoft Entra ID
- Managed identities / workload identity and least-privilege RBAC
- Kubernetes RBAC and network/security controls

### Testing, quality and observability
- Unit and API/integration tests (frameworks selected with the application)
- Container image vulnerability scanning (tool to be selected)
- Azure Monitor
- Log Analytics
- Container Insights
- Kubernetes health probes and application health endpoints

### Developer workflow and documentation
- Git and GitHub
- Markdown documentation
- Architecture diagrams
- Bash / Azure CLI
- YAML
- JSON

## Planned repository structure

We will create folders as each phase is implemented. This is the target structure, not a claim that these files already exist.

```text
.
├── README.md
├── docs/
│   ├── architecture/
│   ├── decisions/
│   ├── implementation-notes/
│   └── troubleshooting/
├── application/
│   ├── frontend/
│   └── services/
│       ├── product-service/
│       ├── user-service/
│       └── order-service/
├── infrastructure/
│   ├── bootstrap/
│   ├── modules/
│   └── environments/
│       ├── dev/
│       └── prod/                 # Optional; only if justified
├── pipelines/
│   ├── templates/
│   ├── infrastructure-pipeline.yml
│   └── application-pipeline.yml
├── containers/
├── kubernetes/
│   ├── base/
│   └── helm/
└── scripts/
```

## Implementation roadmap

| Phase | Scope | Completion evidence |
|---|---|---|
| 1. Application foundation | Design services, create React UI and Node.js APIs, connect database, run locally | Working local app and service/API documentation |
| 2. Docker | Dockerfiles, image builds, container networking and local tests | All services run as containers locally |
| 3. Azure and Terraform foundation | Azure authentication, remote state, modular Terraform, network and core resources | Reviewed Terraform plan and provisioned dev environment |
| 4. Infrastructure pipeline | fmt, init, validate, plan, approval and apply | Repeatable infrastructure pipeline with safe review |
| 5. Kubernetes foundations | Pods, Deployments, Services, namespaces, config, secrets, probes and limits | Services deployed and communicating in AKS |
| 6. Application CI/CD | Tests, image build/tag/push and Helm deployment | Pipeline deploys a versioned release |
| 7. Ingress and security | NGINX, DNS, TLS, Cert-Manager, Key Vault and identity integration | Secure external access and documented secret flow |
| 8. Monitoring and operations | Metrics, logs, health checks, troubleshooting, rollback and docs | Runbook, dashboards and tested recovery path |

Each phase will include concept explanations, commands/code, validation steps, troubleshooting notes and interview questions.

## Pipeline design

### 1. Infrastructure pipeline
- Trigger on relevant infrastructure changes where practical.
- Run Terraform formatting and validation.
- Initialize the backend and providers.
- Produce and publish a Terraform plan for review.
- Require approval before applying changes to shared environments.
- Apply the reviewed plan and record outputs safely.
- Keep destroy operations separate and explicitly controlled.

### 2. Application pipeline
- Trigger on application source changes.
- Install dependencies and run linting/tests.
- Build frontend and service artifacts.
- Build versioned Docker images.
- Scan images and dependencies (tool to be selected).
- Push approved images to ACR.
- Deploy to AKS using Helm.
- Verify rollout and health; document or automate rollback.

## Security principles

- Never commit passwords, tokens, connection strings, kubeconfigs or private keys.
- Do not put secrets in pipeline YAML, Docker images, Helm values committed to source control, or Terraform variables checked into Git.
- Treat Terraform state as sensitive; restrict access and secure the remote backend.
- Use Microsoft Entra ID, managed/workload identity and least-privilege RBAC where supported.
- Use separate identities and permissions for infrastructure and application deployment.
- Pin and review tool/provider versions; avoid broad cluster-admin permissions.
- Use TLS for external traffic and keep images and dependencies updated.
- Do not expose databases or management endpoints publicly unless there is a documented need.

## Cost and environment strategy

This project uses a **minimum-cost, provision-when-needed** approach.
- Develop and test the application locally before provisioning AKS.
- Use appropriately small development resources and eligible free tiers where available.
- Verify current Azure and MongoDB pricing before creating resources.
- Avoid leaving load balancers, public IPs, clusters or other billable resources running unnecessarily.
- Use cleanup only with safeguards; never run an unreviewed Terraform destroy.
- Start with a development environment. A production-like environment is optional and should be added only when justified.

## Definition of done

- The application runs locally and its services have documented APIs.
- Each component has a reproducible container build.
- Terraform can provision the documented development infrastructure.
- Infrastructure changes are reviewed through a separate pipeline.
- Application changes are tested, built, pushed and deployed through CI/CD.
- AKS workloads are reachable through the intended ingress and HTTPS endpoint.
- Secrets are handled using the documented secure integration.
- Monitoring, rollout verification and rollback are demonstrated.
- Architecture, setup, decisions, costs and troubleshooting are documented.

## Current status and next step

**Current status:** Planning/documentation only. No application code, Terraform modules, Azure resources, AKS cluster or pipelines have been created as part of this initial project setup.

**Next step:** Start Phase 1 by agreeing on service boundaries and local development architecture, then create the smallest working React + Node.js + MongoDB application.

## Working notes

- We will build and understand each component rather than copy a complete solution without explanation.
- Validate commands and configuration against selected tool versions at implementation time.
- Technology choices marked optional are not commitments; document changes in `docs/decisions/`.
- Record real issues and their fixes in `docs/troubleshooting/`.

## Original reference architecture from the LinkedIn post

The diagram below is the original architecture reference supplied for this project. It is preserved as a reference, not presented as our completed implementation. We will compare our design against it as we build and document any deliberate changes.

![Original LinkedIn reference architecture](docs/architecture/original-linkedin-architecture.webp)

[Open the original architecture image](docs/architecture/original-linkedin-architecture.webp)

### What the reference diagram depicts

- **Source & automation:** GitHub repository and PowerShell initialization.
- **Azure DevOps CI/CD:** Separate application and infrastructure pipelines.
- **Application pipeline:** Build, test, push image, create Kubernetes secrets, and deploy to Kubernetes.
- **Infrastructure pipeline:** Prepare Terraform, validate, generate a plan, require manual approval, and apply.
- **Azure infrastructure:** Terraform, remote state storage, Key Vault, Azure Container Registry, Log Analytics, and an AKS cluster.
- **AKS runtime:** API Gateway / Ingress, Cert-Manager, Kubernetes Secrets, and frontend plus product, order, payment and user services.
- **External integrations:** DNS, MongoDB Atlas and an external payment provider.

### Reference architecture vs. our planned scope

Our initial project blueprint currently specifies React, Node.js/Express product/user/order services, MongoDB Atlas, Terraform, Azure DevOps, ACR, AKS, NGINX Ingress, Cert-Manager, Key Vault and Azure Monitor. The reference diagram additionally depicts a payment service/provider integration, API Gateway / Ingress, PowerShell initialization, and Log Analytics. We will decide whether to include the payment integration and how to implement the gateway after Phase 1 design; these are not yet implemented.

**Important:** The reference image shows a design, not proof that the resources or pipelines exist in our environment. Our own implementation architecture and deployment evidence will be documented separately as the project progresses.
