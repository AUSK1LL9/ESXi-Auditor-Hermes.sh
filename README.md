# ESXi-Auditor-Hermes.sh

`ESXi-Auditor-Hermes.sh` is a specialized, high-performance shell script designed to perform comprehensive security audits and configuration captures on VMware ESXi hosts. Named after **Hermes**, the messenger of the gods, this script is built for speed and precision, delivering critical system insights directly from the ESXi shell.

## Table of Contents
- [What It Does](#what-it-does)
- [Key Features](#key-features)
- [Requirements](#requirements)
- [How to Use](#how-to-use)
- [Output Details](#output-details)
- [Disclaimer](#disclaimer)
- [Contact & Feedback](#contact--feedback)

---

## What It Does
This script automates the collection of vital configuration data from an ESXi host. It is designed for system administrators, SREs, and security auditors who need a "point-in-time" snapshot of a host's health and security posture. It bypasses the need for vCenter by running natively on the host, making it ideal for troubleshooting isolated hosts or verifying hardening after a fresh install.

## Key Features
* **Native Execution:** Built specifically for the ESXi BusyBox `sh` environment; no need for Python or external dependencies.
* **Security Auditing:** Checks the status of the ESXi Firewall, SSH services, and ESXi Shell timeout settings.
- **Hardware Inventory:** Extracts CPU details, memory layout, and BIOS/Firmware versions.
- **Network Mapping:** Lists physical NIC states (vmnics), Virtual Switches (vSwitches), and Port Groups.
- **Storage Overview:** Audits mounted Datastores, Path Selection Policies (PSP), and storage adapter status.

## Requirements
* **Access:** Root-level access to the ESXi host via SSH or the DCUI.
* **Compatibility:** VMware ESXi 6.7, 7.x, and 8.x.
* **Permissions:** Execution permissions on the script (`chmod +x`).

---

## How to Use

### 1. Upload the Script
Transfer the script to the `/tmp` directory of your ESXi host using SCP or WinSCP:
```bash
scp ESXi-Auditor-Hermes.sh root@<ESXI_IP_ADDRESS>:/tmp/
