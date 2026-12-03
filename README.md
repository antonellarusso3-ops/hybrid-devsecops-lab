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
# Hybrid DevSecOps & Cloud-Native Security Lab

[![Terraform](https://img.shields.io/badge/IaC-Terraform-623CE4?style=flat-square&logo=terraform)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Config-Ansible-EE0000?style=flat-square&logo=ansible)](https://www.ansible.com/)
[![Proxmox](https://img.shields.io/badge/Hypervisor-Proxmox_VE-E57000?style=flat-square&logo=proxmox)](https://www.proxmox.com/)
[![Kubernetes](https://img.shields.io/badge/K8s-Talos_%7C_Cilium_%7C_Tetragon-326CE5?style=flat-square&logo=kubernetes)](https://www.talos.dev/)
[![Observability](https://img.shields.io/badge/Observability-Prometheus_%7C_Loki_%7C_Grafana-F46800?style=flat-square&logo=grafana)](https://grafana.com/)

> 🇮🇹 *[Leggi la documentazione in Italiano (README.it.md)](./README.it.md)*

An end-to-end **Infrastructure as Code (IaC)** and **Security Automation** laboratory running on **Proxmox VE**. This project automates the provisioning, network segmentation, security hardening, eBPF runtime enforcement, and centralized observability of a hybrid **Talos Linux (Kubernetes) + Windows Server 2022 Core** infrastructure.

---

## Architecture & Network Segmentation

The infrastructure is provisioned via **Terraform** and segmented across three isolated VLANs, separating container workloads, Windows infrastructure, and monitoring pipelines:

| Segment | Stack & Components | Key Responsibilities |
| :--- | :--- | :--- |
| **VLAN 10** — *Cloud-Native / K8s* | **Talos Linux**, **Cilium CNI**, **Tetragon** | Immutable Kubernetes cluster, eBPF networking, Layer 7 network policies, and kernel-level runtime security enforcement. |
| **VLAN 20** — *Windows Infrastructure* | **Windows Server 2022 Core**, **Sysmon**, **Grafana Alloy**, **Windows Exporter** | CIS-hardened Active Directory / Member servers, host firewall enforcement, deep endpoint telemetry, and metrics/log forwarding. |
| **VLAN 30** — *Observability & SOC* | **Prometheus**, **Loki**, **Grafana**, **Alertmanager** | Centralized metrics scraping, log aggregation, security dashboards, and automated alert routing. |

---

## Repository Structure

```text
hybrid-devsecops-lab/
├── README.it.md
├── README.md
├── terraform/
│   ├── providers.tf
│   ├── variables.tf
│   ├── terraform.tfvars          
│   ├── main.tf
│   └── outputs.tf
└── ansible/
    ├── inventory.ini
    ├── playbook-observability.yml # Deploy Prometheus, Loki, Grafana, Alertmanager (VLAN 30)
    ├── playbook-talos.yml         # Configuration Talos, Cilium e Tetragon (VLAN 10)
    ├── playbook-windows-sec.yml   # Hardening CIS, Firewall, Sysmon, Alloy, Exporter (VLAN 20)
    └── files/
        ├── prometheus.yml
        ├── alertmanager.yml
        ├── sysmonconfig.xml
        └── config.alloy
 ```       
![Hybrid DevSecOps & Unified Observability Architecture](./docs/lab-enterprise.jpeg)
