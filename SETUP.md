# 📘 SETUP.md -- Cloud Disaster Recovery System

## 📌 Step-by-Step Implementation

This document describes the complete process followed to build the Cloud
Disaster Recovery System using Microsoft Azure.

## 🔹 Step 1: Create Virtual Machine

-   Logged into Azure Portal
-   Created a Virtual Machine (Windows/Linux)
-   Configured public IP and networking

## 🔹 Step 2: Deploy Web Application

-   Installed web server (IIS/Apache)
-   Hosted a sample website
-   Verified access via browser using public IP

## 🔹 Step 3: Create Storage Account

-   Created Azure Storage Account
-   Created Blob Container for storing backups

## 🔹 Step 4: Create Backup Script

-   Created PowerShell script to:
    -   Copy website data to backup folder
    -   Add timestamp for versioning

## 🔹 Step 5: Local Backup Setup

-   Stored backups in local directory (C:`\Backup`{=tex})
-   Verified backup files creation

## 🔹 Step 6: Automate Backup

-   Used Task Scheduler
-   Scheduled backup script to run automatically

## 🔹 Step 7: Configure Azure Backup

-   Created Recovery Services Vault
-   Enabled VM backup
-   Set daily backup policy

## 🔹 Step 8: Perform Backup

-   Triggered manual backup
-   Verified backup status in Azure Portal

## 🔹 Step 9: Create Restore Script

-   Created PowerShell script to:
    -   Identify latest backup
    -   Restore files to original location

## 🔹 Step 10: Disaster Simulation

-   Deleted or modified original files
-   Simulated system failure

## 🔹 Step 11: Restore Data

-   Executed restore script
-   Recovered data from backup

## 🔹 Step 12: Verify Application

-   Checked website functionality
-   Ensured system is restored properly

## 🔹 Step 13: RTO Analysis

-   Measured time taken to restore system
-   Documented Recovery Time Objective (RTO)

## 🔹 Step 14: Upload to GitHub

-   Uploaded project files and screenshots

## ✅ Final Output

-   Automated backup system
-   Restore mechanism
-   Successful disaster recovery simulation
