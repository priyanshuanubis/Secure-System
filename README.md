# Secure System

A lightweight security setup and system monitoring workspace designed for DevOps automated environments.

## 📌 Repository Overview

This repository provides scripts and directory structures to setup, monitor, and log security permissions and access controls across system files and shared resources.

---

## 📁 Directory Structure

```text
secure_system/
├── data/                  # Storage for data files and datasets
├── logs/                  # System and security log storage
├── outputs/               # Generated reports and output tracking files
│   ├── data_files.txt     # List of data files managed by the system
│   ├── log_output.txt     # Security log access records
│   └── shared_files.txt   # Inventory of shared data resources
├── scripts/               # Automation and setup shell scripts
│   └── setup_security.sh  # Script to configure system security controls
├── shared/                # Directory for shared assets and configurations
└── README.md              # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- Unix/Linux environment or Git Bash on Windows
- Shell execution permissions (`chmod +x`)

### Running the Security Setup Script

To configure and verify system security settings:

```bash
bash scripts/setup_security.sh
```

**Expected Output:**
```text
Security setup complete
```

---

## 📄 Output & Log Summary

- **`outputs/data_files.txt`**: Contains records of data files.
- **`outputs/log_output.txt`**: Logs access events (e.g., `admin_user accessed file`).
- **`outputs/shared_files.txt`**: Lists shared files (e.g., `tips.csv`).

---

## 👤 Author

- **Priyanshu** ([24f2008980@ds.study.iitm.ac.in](mailto:24f2008980@ds.study.iitm.ac.in))

