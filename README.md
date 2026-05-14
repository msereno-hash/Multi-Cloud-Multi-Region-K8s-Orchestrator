# Multi-Cloud-Multi-Region-K8s-Orchestrator
Deploy a microservices app in 3 regions (AWS/GCP) using Terraform and Pulumi with a Global Server Load Balancing.

## 🌐 Project Overview

This project demonstrates a high-availability, hybrid-cloud architecture deploying a microservices application across **AWS (EKS)** and **Google Cloud (GCP - GKE)**. It utilizes a dual-tooling IaC strategy to manage global networking, regional compute clusters, and intelligent traffic routing via Global Server Load Balancing (GSLB).

### Key Architectural Pillars:

* **Resilience:** Active-Active configuration across 3 global regions.
* **Hybrid IaC:** Terraform for foundational networking (VPC/IAM) and Pulumi for application-layer orchestration.
* **Global Traffic Management:** Anycast IP routing to ensure users hit the lowest-latency endpoint.
* **Security:** Zero-trust principles using cross-cloud IAM roles and encrypted peering.

---

## 🏗 Architecture

The infrastructure is split into two logical layers:

1. **Foundational Layer (Terraform):**
* **AWS:** VPCs in `us-east-1` and `eu-west-1` with public/private subnet topology.
* **GCP:** VPC in `us-central1` with Cloud Router and NAT Gateways.


2. **Orchestration Layer (Pulumi):**
* Provisioning of **Amazon EKS** and **Google GKE** clusters.
* Deployment of a sample Microservices App (Dockerized).
* Global Load Balancing configuration.

---

## 🛠 Tech Stack

* **Infrastructure:** Terraform (HCL), Pulumi (Python/TypeScript).
* **Cloud Providers:** AWS, Google Cloud Platform.
* **Containerization:** Docker, Kubernetes (EKS/GKE).
* **Networking:** Google Global HTTP(S) Load Balancer, AWS Route53.
* **Observability:** Prometheus & Grafana.

---

## 🚀 Getting Started

### Prerequisites

* AWS CLI & GCP SDK configured with appropriate IAM permissions.
* Terraform v1.5+
* Pulumi CLI
* kubectl & helm

### Installation Steps

1. **Clone the Repository:**
```bash
TBD

```


2. **Deploy Foundations (Terraform):**
```bash
TBD

```


3. **Deploy Clusters & Apps (Pulumi):**
```bash
TBD

```

---

## 📈 Design Decisions & Trade-offs

* **Why Hybrid IaC?** We use Terraform for stable, long-lived resources (VPCs) to leverage its massive provider ecosystem. Pulumi is used for the K8s layer to allow developers to use familiar programming languages for complex deployment logic.
* **Multi-Cloud Strategy:** Avoids vendor lock-in and increases "Blast Radius" protection. If an entire cloud provider experiences a regional outage, GSLB automatically reroutes traffic to the healthy provider.

---

## 🛡 Security & Compliance

* **Least Privilege:** All service accounts follow the principle of least privilege (PoLP).
* **State Management:** Remote state is stored in encrypted S3/GCS buckets with state-locking via DynamoDB.
* **Network Isolation:** Microservices are deployed in private subnets; only the Load Balancer is internet-facing.

---

## 📖 Resources & Credits

* [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
* [HashiCorp Learn - Terraform Multi-Cloud](https://learn.hashicorp.com/terraform)

---

**Contact:** [Miguel Angel Sereno] – [@miguelangelsereno]
