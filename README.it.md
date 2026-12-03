---

## 2. Versione Italiana (`README.it.md`)

```markdown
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

## Struttura del Repository

```text
hybrid-devsecops-lab/
├── README.md                          # Documentazione architetturale in inglese
├── README.it.md                       # Documentazione architetturale in italiano
├── terraform/
│   ├── providers.tf                   # Configurazione provider Proxmox VE (bpg/proxmox)
│   ├── variables.tf                   # Variabili di rete, VLAN e risorse VM
│   ├── main.tf                        # Provisioning automatico VM Windows + avvio Ansible
│   └── outputs.tf                     # Esportazione indirizzi IP
└── ansible/
    ├── inventory.ini                  # Inventario host target
    ├── playbook-windows-sec.yml       # Hardening, Firewall, Sysmon, Alloy e Windows Exporter
    └── files/
        ├── sysmonconfig.xml           # Regole kernel-level per Sysmon
        └── config.alloy               # Configurazione pipeline Grafana Alloy verso Loki