# Hybrid DevSecOps Lab: Provisioning Automatizzato, Hardening e Osservabilità Unificata (Linux/Kubernetes + Windows Server)

Questo progetto implementa un'architettura completa di **Infrastructure as Code (IaC)** e **DevSecOps** progettata per unificare sicurezza, micro-segmentazione di rete, telemetria a livello kernel e osservabilità tra ambienti aziendali ibridi (**Talos Linux / Kubernetes** e **Windows Server**) all'interno di un unico stack **Prometheus + Loki + Grafana**.

---

## Concetto Architetturale

Nelle infrastrutture aziendali reali, i workload cloud-native su Linux convivono quasi sempre con server e servizi amministrativi basati su Windows Server.

L'obiettivo di questo laboratorio è tradurre i principi di sicurezza di uno stack Kubernetes cloud-native (**Talos Linux + Cilium + Tetragon**) in un'architettura equivalente e completamente automatizzata per **Windows Server**, utilizzando **Terraform**, **Ansible**, **Sysmon** e **Grafana Alloy**.

### Mappatura dello Stack: Cloud-Native Linux vs. Windows Hardened

| Livello di Sicurezza e Osservabilità | Stack Cloud-Native (Linux / K8s) | Equivalente Enterprise (Windows Server) | Dettagli Implementativi |
| :--- | :--- | :--- | :--- |
| **Immutabilità OS & Hardening** | **Talos Linux** | **Windows Server Core + Ansible / CIS Baselines** | Configurazione dichiarativa, disabilitazione SMBv1, attivazione PowerShell Constrained Language Mode. |
| **Micro-segmentazione di Rete** | **Cilium** (eBPF Network Policies) | **Windows Defender Firewall (GPO / Ansible)** | Politica *Default Deny* in ingresso; apertura selettiva delle sole porte autorizzate (es. TCP `9182` per Prometheus). |
| **Runtime Security Kernel-Level** | **Tetragon** (eBPF) | **Sysmon (Sysinternals)** | Visibilità a livello kernel su creazione processi, connessioni di rete e modifiche al registro di sistema. |
| **Raccolta Log Centralizzata** | **Loki** (Promtail / Alloy) | **Grafana Alloy -> Loki** | Invio in tempo reale dei registri `Security` e `Microsoft-Windows-Sysmon/Operational` verso Loki. |
| **Metriche & Dashboard** | **Prometheus + Grafana** | **windows_exporter -> Prometheus + Grafana** | Dashboard unificate di performance e sicurezza affiancate ai nodi Linux/Kubernetes. |

---

# Hybrid DevSecOps & Cloud-Native Security Lab

[![Terraform](https://img.shields.io/badge/IaC-Terraform-623CE4?style=flat-square&logo=terraform)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Config-Ansible-EE0000?style=flat-square&logo=ansible)](https://www.ansible.com/)
[![Proxmox](https://img.shields.io/badge/Hypervisor-Proxmox_VE-E57000?style=flat-square&logo=proxmox)](https://www.proxmox.com/)
[![Kubernetes](https://img.shields.io/badge/K8s-Talos_%7C_Cilium_%7C_Tetragon-326CE5?style=flat-square&logo=kubernetes)](https://www.talos.dev/)
[![Observability](https://img.shields.io/badge/Observability-Prometheus_%7C_Loki_%7C_Grafana-F46800?style=flat-square&logo=grafana)](https://grafana.com/)

> 🇬🇧 *[Read the English documentation (README.md)](./README.md)*

Laboratorio completo di **Infrastructure as Code (IaC)** e **Security Automation** basato su **Proxmox VE**. Il progetto automatizza il provisioning, la segmentazione di rete, l'hardening dei sistemi, il monitoraggio runtime eBPF e l'osservabilità centralizzata di un'infrastruttura ibrida **Talos Linux (Kubernetes) + Windows Server 2022 Core**.

---

## Architettura e Segmentazione di Rete

L'infrastruttura viene creata tramite **Terraform** e suddivisa su tre VLAN isolate, separando i workload containerizzati, i server Windows e lo stack di monitoraggio:

| Segmento | Stack e Componenti | Responsabilità Principali |
| :--- | :--- | :--- |
| **VLAN 10** — *Cloud-Native / K8s* | **Talos Linux**, **Cilium CNI**, **Tetragon** | Cluster Kubernetes immutabile, networking eBPF, Network Policy Layer 7 e sicurezza runtime a livello kernel. |
| **VLAN 20** — *Infrastruttura Windows* | **Windows Server 2022 Core**, **Sysmon**, **Grafana Alloy**, **Windows Exporter** | Server Windows hardened secondo standard CIS, regole firewall, telemetria avanzata degli endpoint e invio metriche/log. |
| **VLAN 30** — *Observability & SOC* | **Prometheus**, **Loki**, **Grafana**, **Alertmanager** | Raccolta centralizzata delle metriche, aggregazione dei log, dashboard di sicurezza e gestione degli alert. |

---

## Struttura del Repository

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

<img width="2752" height="1536" alt="lab-enterprise" src="https://github.com/user-attachments/assets/c175cba0-ca1c-4b29-b9cf-12b5e7658439" />

