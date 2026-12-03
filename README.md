# Hybrid DevSecOps Lab: Automated Provisioning, Hardening & Unified Observability (Linux/Kubernetes + Windows Server)

This project demonstrates an end-to-end **Infrastructure as Code (IaC)** and **DevSecOps** architecture designed to unify security controls, micro-segmentation, kernel-level telemetry, and observability across hybrid enterprise environments (**Talos Linux / Kubernetes** and **Windows Server**) into a single **Prometheus + Loki + Grafana** stack.

---

## Architectural Concept

Modern enterprise infrastructures rarely run exclusively on Linux. While cloud-native workloads rely on immutable Linux distributions and eBPF-based security, corporate administration and identity services often run on Windows Server. 

This lab translates the core security principles of a cloud-native Kubernetes stack (**Talos Linux + Cilium + Tetragon**) into an equivalent, automated architecture for **Windows Server** using **Terraform**, **Ansible**, **Sysmon**, and **Grafana Alloy**.

### Stack Mapping: Cloud-Native Linux vs. Hardened Windows

| Security & Observability Layer | Cloud-Native Stack (Linux / K8s) | Enterprise Equivalent (Windows Server) | Implementation Details |
| :--- | :--- | :--- | :--- |
| **OS Immutability & Hardening** | **Talos Linux** | **Windows Server Core + Ansible / CIS Baselines** | Declarative configuration, SMBv1 disabled, PowerShell Constrained Language Mode enforced. |
| **Network Micro-segmentation** | **Cilium** (eBPF Network Policies) | **Windows Defender Firewall (GPO / Ansible)** | Default-deny inbound policy; strictly allowlisted ports (e.g., Prometheus scraping on TCP `9182`). |
| **Kernel-Level Runtime Security** | **Tetragon** (eBPF) | **Sysmon (Sysinternals)** | Kernel-level visibility into process creation, network connections, and registry modifications. |
| **Centralized Log Shipping** | **Loki** (Promtail / Alloy) | **Grafana Alloy -> Loki** | Real-time shipping of Windows `Security` and `Microsoft-Windows-Sysmon/Operational` event logs. |
| **Metrics & Dashboards** | **Prometheus + Grafana** | **windows_exporter -> Prometheus + Grafana** | Unified performance and security dashboards alongside Linux/Kubernetes nodes. |

---

## Repository Structure

```text
hybrid-devsecops-lab/
├── README.md                          # English architectural documentation
├── README.it.md                       # Italian architectural documentation
├── terraform/
│   ├── providers.tf                   # Proxmox VE provider configuration (bpg/proxmox)
│   ├── variables.tf                   # Network, VLAN, and VM resource variables
│   ├── main.tf                        # Automated Windows VM provisioning + Ansible trigger
│   └── outputs.tf                     # Exported IP addresses
└── ansible/
    ├── inventory.ini                  # Target hosts inventory
    ├── playbook-windows-sec.yml       # Hardening, Firewall, Sysmon, Alloy & Exporter deployment
    └── files/
        ├── sysmonconfig.xml           # Kernel-level Sysmon ruleset
        └── config.alloy               # Grafana Alloy pipeline configuration for Loki
