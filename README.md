# Cloud Disaster Recovery System on Azure

A practical **Cloud Disaster Recovery (DR) project** built on **Microsoft Azure** using a **Windows Server 2025 Core Virtual Machine**, **IIS web hosting**, **PowerShell-based backup and restore automation**, and **Azure Recovery Services Vault** for cloud backup protection.

This project demonstrates how to host a website on a cloud VM, create local backups of project data, restore deleted data using PowerShell scripts, and protect the VM with Azure Backup.

---

## 📌 Project Overview

The goal of this project is to implement a **basic cloud disaster recovery solution**.

This project includes:

- Hosting a sample website on an **Azure Virtual Machine**
- Running **IIS (Internet Information Services)** on **Windows Server 2025 Core**
- Creating **local backups** using **PowerShell**
- Restoring deleted data using a **restore script**
- Configuring **Azure Backup** using **Recovery Services Vault**
- Verifying **successful recovery points** and backup completion in Azure Portal

This simulates a real-world disaster recovery workflow where data can be recovered after accidental deletion or system failure.

---

## 🎯 Objectives

- Deploy a Windows Server 2025 Core VM on Azure
- Install and configure IIS
- Host a simple web page
- Verify website availability
- Create a local backup using PowerShell
- Simulate data loss by deleting project data
- Restore the deleted data from backup
- Enable Azure VM backup using Recovery Services Vault
- Validate successful cloud backup and recovery point creation

---

## 🛠️ Technologies Used

- **Microsoft Azure**
- **Azure Virtual Machine**
- **Windows Server 2025 Core**
- **IIS (Internet Information Services)**
- **PowerShell**
- **Azure Recovery Services Vault**
- **Azure Backup**

---

## 🏗️ Architecture / Workflow

1. Create an **Azure Virtual Machine** (Windows Server 2025 Core)
2. Install and configure **IIS**
3. Host a simple website in `C:\inetpub\wwwroot`
4. Create sample project data in `C:\ProjectData`
5. Create a **PowerShell backup script**
6. Store backup copies in `C:\Backup`
7. Simulate data loss by deleting project data
8. Run a **PowerShell restore script**
9. Verify restored data successfully
10. Configure **Azure Backup** using **Recovery Services Vault**
11. Confirm successful backup and recovery point in Azure Portal

---

## 📁 Project Structure

```bash
Cloud-Disaster-Recovery-System/
│
├── README.md
├── scripts/
│   ├── backup.ps1
│   └── restore.ps1
│
├── website/
│   └── iisstart.htm
│
└── screenshots/
    ├── website-running.png
    ├── local-backup-success.png
    ├── restore-success.png
    ├── recovery-vault.png
    └── azure-backup-success.png

    ```
## 📸 Project Screenshots
```
### 1️⃣ Azure Backup Job (Portal)
![alt text](<backup on portal.png>)

### 2️⃣ Local Backup Script Execution
![alt text](<local backup.jpg>)

### 3️⃣ Backup Completed Successfully
![alt text](<final backup success.png>)

### 4️⃣ Restore Process Output
![alt text](<restore success.jpg>)

### 5️⃣ Website Running (Primary Server)
![alt text](<Website running.png>)