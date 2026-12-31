# Enterprise Hybrid-Cloud Lab: Zero Trust, IaC & Identity-First Architecture

![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![Proxmox](https://img.shields.io/badge/Hypervisor-Proxmox_VE-E57000?logo=proxmox&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Security-Cloudflare_Zero_Trust-F38020?logo=cloudflare&logoColor=white)
![IAM](https://img.shields.io/badge/Identity-SSO%20%2F%20IdP-0052CC?logo=okta&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active%20Production-success)

> **Executive Summary:** This repository contains the Infrastructure as Code (IaC), architectural design, and security policies for a self-hosted, enterprise-grade hybrid cloud environment. Built on bare-metal virtualization and exposed securely via a Zero Trust edge, this project demonstrates modern **Systems Engineering**, **Identity & Access Management (IAM)**, and **Cloud Networking** practices—moving beyond traditional "click-ops" into fully automated, declarative infrastructure.

---

## 🏗️ System Architecture

![Architecture Diagram](./docs/architecture-diagram.png)
*(Note: Replace `./docs/architecture-diagram.png` with the path to your uploaded diagram image)*

### High-Level Design Principles
* **Zero Open Ports (Zero Trust Network Access):** No inbound ports are exposed on the local firewall. All external ingress is brokered exclusively through an outbound-only **Cloudflare Tunnel**.
* **Identity-Aware Access:** Network perimeter trust is eliminated. Every application (production web apps, internal dashboards, staging environments) is gated behind a centralized **Identity Provider (IdP)** enforcing Single Sign-On (SSO) and Multi-Factor Authentication (MFA).
* **Declarative Infrastructure (IaC):** All compute resources (VMs/LXC containers), virtual networking, and cloud ingress rules are provisioned and version-controlled using **Terraform**.
* **Environment Isolation:** Clear logical separation between production workloads (`App - Prod`), development/staging (`App - Dev`), core infrastructure (`Private DNS`, `IdP`), and media/storage services.

---

## 🛠️ Core Technical Stack & Skills Demonstrated

| Domain | Technologies & Concepts | Engineering Value Demonstrated |
| :--- | :--- | :--- |
| **Infrastructure as Code (IaC)** | Terraform (`proxmox` & `cloudflare` providers) | Automated lifecycle management, state management, reusable modules, elimination of configuration drift. |
| **Zero Trust & Cloud Networking** | Cloudflare Zero Trust, Tunnels (`cloudflared`), Reverse Proxy, Pi-Hole | Outbound-only ingress, TLS termination, split-horizon DNS, ad/tracker sinkholing, DDoS mitigation. |
| **Identity & Access Management (IAM)** | Centralized IdP (e.g., Authentik / Keycloak), OIDC, SAML 2.0, RBAC | Identity-as-Code, centralized SSO, MFA enforcement, least-privilege access policies, session management. |
| **On-Premise Virtualization** | Proxmox VE (Type-1 Hypervisor), LXC Containers, VMs | Bare-metal resource allocation, storage pool management (External SSD), high-availability concepts (built-in UPS). |
| **Systems Administration** | Linux (Debian/Ubuntu), Turnkey File Server, Plex Media Server | Service hardening, storage mounting/permissions, log monitoring, backup & disaster recovery planning. |

---

## 📂 Repository Structure

```text
.
├── docs/
│   ├── architecture-diagram.png    # System architecture overview
│   └── runbooks/                   # Operational SOPs & disaster recovery guides
├── terraform/
│   ├── environments/
│   │   ├── prod/                   # Production Proxmox & Cloudflare state
│   │   └── dev/                    # Staging/Testing environment configs
│   ├── modules/
│   │   ├── proxmox-lxc/            # Reusable LXC container provisioning module
│   │   ├── cloudflare-tunnel/      # Zero Trust ingress & DNS automation
│   │   └── iam-app-policy/         # Identity provider application policies
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── configs/
│   ├── reverse-proxy/              # Internal routing rules
│   └── pihole/                     # Custom DNS records & blocklists
└── README.md
```

---

## 🔐 Deep Dive: Key Engineering Implementations

### 1. Zero Trust Ingress & Cloud Networking
Traditional homelabs rely on port forwarding (`80/443`) and dynamic DNS, which exposes the home IP and creates a massive attack surface. 
* **Solution:** Deployed a **Cloudflare Tunnel** daemon integrated with an internal **Reverse Proxy**. 
* **Traffic Flow:** `User` $\rightarrow$ `Cloudflare Edge (WAF + Access Policy)` $\rightarrow$ `Encrypted Zero Trust Tunnel` $\rightarrow$ `Internal Reverse Proxy` $\rightarrow$ `Target LXC/VM`.
* **Result:** Complete obfuscation of the origin IP address and zero open inbound firewall ports.

### 2. Identity-First Security (IAM / SSO)
Rather than managing isolated local credentials across six different services, authentication is decoupled from the applications.
* **Solution:** Deployed a dedicated **IdP Server** acting as the single source of truth for identity.
* **Integration:** Configured OIDC/SAML integrations for web applications and forward-auth headers via the reverse proxy for legacy services that do not natively support modern authentication protocols.
* **Policy:** Enforced Role-Based Access Control (RBAC) ensuring administrative interfaces (like Proxmox VE and Pi-Hole) are strictly restricted to admin groups with hardware/TOTP MFA.

### 3. Bare-Metal Foundation & Fault Tolerance
* **Host Hardware:** Repurposed a high-spec **Mobile Workstation** utilizing its built-in battery as an integrated Uninterruptible Power Supply (UPS) to gracefully handle short-term power fluctuations.
* **Storage Architecture:** Dedicated **External SSD Storage Pool** managed by Proxmox for fast container I/O and isolated data persistence.

---

## 🚀 Deployment Guide (Quick Start)

### Prerequisites
* Proxmox VE host configured with API tokens for Terraform.
* Cloudflare account with a registered domain and Zero Trust enabled.
* Terraform `>= 1.5.0` installed locally.

### 1. Clone & Configure Variables
```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name/terraform/environments/prod

# Copy the example variables file and populate with your environment specifics
cp terraform.tfvars.example terraform.tfvars
```

### 2. Initialize & Plan Infrastructure
```bash
terraform init
terraform plan -out=tfplan
```

### 3. Apply Configuration
```bash
terraform apply tfplan
```

---

## 📈 Roadmap & Continuous Improvement
To further mirror enterprise production standards, the following enhancements are currently in progress:
- [ ] **CI/CD Automation:** Implement GitHub Actions to run `terraform plan` on pull requests and `terraform apply` on merges to `main`.
- [ ] **Secrets Management:** Migrate sensitive Terraform variables and app secrets to HashiCorp Vault / Doppler.
- [ ] **Observability Stack:** Deploy Prometheus, Grafana, and Loki for centralized metrics, alerting, and log aggregation across all LXCs.
- [ ] **Automated Backups:** Configure Proxmox Backup Server (PBS) with encrypted off-site sync to cloud object storage (S3/Backblaze B2).

---

## 📬 Contact & Career Profile
Built and maintained by **[Your Name]** — *Systems Engineer transitioning into Cloud & IAM Architecture.*

With nearly 10 years of foundational IT experience in systems administration and enterprise support, I leverage practical operational knowledge alongside modern IaC, Zero Trust, and IAM principles to build secure, automated, and resilient infrastructure.

* **LinkedIn:** [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)
* **GitHub:** [github.com/yourusername](https://github.com/yourusername)
* **Email:** your.email@example.com