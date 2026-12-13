# windows-server-workload-migration-azure


# Windows Server Workload Migration & Backup Automation on Azure

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4)
![Windows Server](https://img.shields.io/badge/OS-Windows%20Server-0078D4)
![IIS](https://img.shields.io/badge/Web-IIS-5E5E5E)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927)
![PowerShell](https://img.shields.io/badge/Automation-PowerShell-5391FE)

An infrastructure migration project focused on preparing Windows Server workloads on Microsoft Azure, configuring IIS applications, establishing SQL Server connectivity, and implementing automated database backups using PowerShell.

> **Confidentiality:** This is an anonymized technical case study. Client identities, employer information, internal infrastructure details, application names, IP addresses, credentials, and proprietary configurations have been excluded.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Technology Stack](#technology-stack)
- [Migration Scope](#migration-scope)
- [Architecture](#architecture)
- [Implementation](#implementation)
- [IIS Configuration](#iis-configuration)
- [SQL Server Configuration](#sql-server-configuration)
- [Backup Automation](#backup-automation)
- [Scheduled Backups](#scheduled-backups)
- [Troubleshooting](#troubleshooting)
- [Security Considerations](#security-considerations)
- [Validation](#validation)
- [Skills Demonstrated](#skills-demonstrated)
- [Resume Highlights](#resume-highlights)
- [Confidentiality Notice](#confidentiality-notice)

---

## Project Overview

The project involved migrating application-level workloads from an existing Windows Server environment to a destination Windows Server hosted on Microsoft Azure.

Instead of migrating the complete virtual machine image, the approach focused on migrating application components, configurations, database dependencies, and operational processes.

### Key Activities

- Prepared destination Windows Server infrastructure.
- Installed and configured IIS.
- Configured websites, application pools, and bindings.
- Migrated application configuration dependencies.
- Installed and configured SQL Server Express.
- Validated database connectivity.
- Automated SQL database backups using PowerShell.
- Integrated NAS-based backup storage.
- Configured Microsoft 365 email notifications.
- Prepared recurring backup scheduling.

## Objectives

1. Prepare Windows Server infrastructure on Azure.
2. Configure IIS for migrated applications.
3. Configure SQL Server and database connectivity.
4. Update application configuration dependencies.
5. Automate database backups using PowerShell.
6. Store backups on network-attached storage.
7. Implement backup success and failure notifications.
8. Establish recurring backup execution.
9. Validate application and infrastructure functionality.

---

## Technology Stack

| Category | Technology |
|---|---|
| Cloud Platform | Microsoft Azure |
| Operating System | Windows Server 2022 |
| Web Server | IIS 10 |
| Database | Microsoft SQL Server Express |
| Scripting | Windows PowerShell |
| SQL Automation | SQL Server PowerShell Module / SMO |
| IIS Management | IIS AppCmd |
| Backup Storage | NAS / SMB Network Share |
| Scheduling | Windows Task Scheduler |
| Notifications | Microsoft 365 SMTP |
| Diagnostics | PowerShell, Windows Event Logs, curl |

---

## Migration Scope

### Included

- IIS website configuration.
- Application pools and environment variables.
- HTTP and HTTPS bindings.
- Application deployment directories.
- Application connection strings.
- SQL Server setup and connectivity.
- Database backup automation.
- Network storage integration.
- Operational logging and notifications.

### Excluded

- Full virtual machine image migration.
- Operating system disk migration.
- Physical-to-virtual conversion.
- Unnecessary operating system-level migration.

The workload-based approach separates application migration from the underlying operating system image.

---

## Architecture

The following diagram represents the generalized migration architecture without exposing client-specific infrastructure.

```mermaid
flowchart TB
    A["Source Windows Server"]
    B["IIS Applications"]
    C["SQL Server Databases"]

    D["Microsoft Azure"]
    E["Destination Windows Server"]
    F["IIS Websites and Application Pools"]
    G["SQL Server Express"]

    H["PowerShell Backup Automation"]
    I["Network Backup Storage"]
    J["Email Notifications"]
    K["Windows Task Scheduler"]

    A --> B
    A --> C

    B --> D
    C --> D

    D --> E
    E --> F
    E --> G

    F <--> G

    K --> H
    G --> H
    H --> I
    H --> J
```

---

## Implementation

### Phase 1: Destination Infrastructure Preparation

Prepared the destination Windows Server environment.

Activities:

- Provisioned Windows Server on Azure.
- Verified network connectivity.
- Installed IIS.
- Installed SQL Server Express.
- Configured SQL Server authentication.
- Verified required services.
- Prepared application hosting directories.

Validation:

- IIS service availability.
- HTTP and HTTPS listeners.
- SQL Server instance availability.
- Database status verification.

### Phase 2: IIS Application Configuration

Configured IIS to host migrated application workloads.

Activities:

- Inspected existing websites and application pools.
- Configured HTTP and HTTPS bindings.
- Reviewed application pool environment variables.
- Updated application database endpoints.
- Created IIS configuration backups.
- Validated local application responses.

Tools:

- PowerShell
- IIS AppCmd
- curl

Example IIS configuration backup:

```powershell
$appcmd = "$env:windir\System32\inetsrv\appcmd.exe"

& $appcmd add backup "Before_Migration_Changes"
```

### Phase 3: SQL Server Setup and Connectivity

Prepared SQL Server Express for application workloads.

Activities:

- Installed SQL Server Express.
- Verified SQL Server service status.
- Configured SQL authentication.
- Verified SQL login availability.
- Inspected database states.
- Reviewed application connection strings.
- Tested application-to-database connectivity.

### Phase 4: Database Backup Automation

Developed a PowerShell-based SQL Server backup workflow.

Activities:

1. Connect to SQL Server.
2. Identify databases for backup.
3. Execute database backup operations.
4. Store backup files on network storage.
5. Record execution details in log files.
6. Send success and failure notifications.
7. Handle backup errors.

---

## IIS Configuration

IIS configuration was managed through PowerShell and AppCmd.

Key configuration areas:

- Websites and applications.
- Application pools.
- Environment variables.
- Hostname bindings.
- HTTPS bindings.
- Application connection strings.

Configuration backups were created before bulk changes.

Example:

```powershell
$appcmd = "$env:windir\System32\inetsrv\appcmd.exe"

& $appcmd add backup "Before_Configuration_Update"
```

Validation included inspecting IIS sites, bindings, and local HTTP/HTTPS responses.

---

## SQL Server Configuration

SQL Server Express was configured to support migrated application workloads.

Key activities:

- SQL Server service verification.
- SQL authentication configuration.
- Database availability inspection.
- Login verification.
- Application connection-string updates.
- Database connectivity testing.

Database states were inspected to confirm that required databases were online.

---

## Backup Automation

The backup workflow used PowerShell and SQL Server SMO.

### Backup Components

| Component | Purpose |
|---|---|
| SQL Server Express | Database source |
| PowerShell | Automation |
| SQL Server SMO | Backup operations |
| NAS / SMB | Backup destination |
| Credential XML | Protected NAS credentials |
| Log files | Execution history |
| Microsoft 365 SMTP | Notifications |

### Backup Workflow

```mermaid
flowchart TD
    A["Start Backup Script"]
    B["Connect to SQL Server"]
    C["Identify Databases"]
    D["Execute Database Backups"]
    E["Store Backups on NAS"]
    F["Write Execution Logs"]
    G["Send Success Notification"]
    H["Handle Backup Failure"]
    I["Send Error Notification"]
    J["Complete"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> J
    B --> H
    D --> H
    E --> H
    H --> F
    F --> I
    I --> J
```

### Execute Backup

```powershell
.\database_backup_2.ps1
```

### Credential Management

NAS credentials were recreated under the intended Windows execution account after encountering a Windows DPAPI decryption issue.

Example:

```powershell
$Credential = Get-Credential

$Credential |
    Export-Clixml "C:\BackupAutomation\NAS-Credential.xml"
```

Credential verification:

```powershell
$Credential = Import-Clixml "C:\BackupAutomation\NAS-Credential.xml"

$Credential.UserName
```

**Note:** PowerShell credential exports protected by DPAPI are generally tied to the Windows user and machine context. The scheduled task must use a compatible account and execution context.

---

## Scheduled Backups

Prepared a recurring backup task using Windows Task Scheduler.

| Setting | Configuration |
|---|---|
| Task Name | Daily SQL Database Backup |
| Frequency | Daily |
| Execution Time | 01:00 AM |
| Execution Method | PowerShell |
| Script | database_backup_2.ps1 |
| Execution Privilege | Highest |
| Missed Execution | Start when available |
| Retry Attempts | 3 |
| Retry Interval | 5 minutes |
| Concurrent Execution | Ignore new instance |

### Verify Scheduled Execution

```powershell
Get-ScheduledTaskInfo -TaskName "Daily SQL Database Backup" |
    Format-List LastRunTime, LastTaskResult, NextRunTime
```

A successful task execution normally reports:

```text
LastTaskResult : 0
```

The backup file must also be verified at the destination. A successful Task Scheduler result alone does not prove backup integrity.

---

## Troubleshooting

| Issue | Resolution |
|---|---|
| Application configuration referenced an old database endpoint | Updated IIS application pool environment variables |
| IIS configuration changes required rollback protection | Created AppCmd backups |
| Local hostname connectivity issue | Investigated hostname resolution and private/public IP connectivity |
| NAS credential decryption failure | Recreated credentials under the intended Windows account |
| SQL Server PowerShell module missing | Installed SqlServer module |
| Custom Event Log source unavailable | Created the event source |
| Recurring backup execution required automation | Prepared Windows Task Scheduler configuration |

### Missing SQL Server PowerShell Module

Installation:

```powershell
Install-Module SqlServer -Scope AllUsers -Force -AllowClobber
```

Verification:

```powershell
Import-Module SqlServer -Force

Get-Command Backup-SqlDatabase
```

### Event Log Source

Create the custom event source from elevated PowerShell:

```powershell
New-EventLog -LogName Application -Source "SQLBackupAutomation"
```

---

## Security Considerations

The implementation incorporated the following operational safeguards:

- Backed up IIS configuration before modifications.
- Avoided exposing passwords in scripts and logs.
- Used Windows-protected credential exports.
- Restricted access to credential files.
- Used controlled access to network backup storage.
- Included execution logging and email notifications.
- Avoided unnecessary service restarts.
- Validated configuration changes after implementation.

### Recommended Production Improvements

- Dedicated least-privilege backup accounts.
- Encrypted database backups.
- Secure credential storage and rotation.
- Automated backup retention management.
- Periodic database restore testing.
- Monitoring for backup failures.
- Documented rollback procedures.
- Network access restrictions for backup storage.

---

## Validation

| Validation | Status |
|---|---|
| Destination Windows Server prepared | Completed |
| IIS installed and configured | Completed |
| SQL Server Express installed | Completed |
| Database availability inspected | Completed |
| IIS bindings tested locally | Completed |
| Application database endpoints updated | Completed |
| NAS credential decryption issue resolved | Completed |
| SqlServer PowerShell module installed | Completed |
| Backup script executed successfully | Completed |
| Email notification tested | Completed |
| Scheduled task registration | Verify |
| Scheduled backup execution | Verify |
| Database restore test | Not documented |

---

## Skills Demonstrated

### Cloud Infrastructure
- Microsoft Azure VM administration.
- Windows Server provisioning.
- Workload migration planning.

### Windows Administration
- IIS website management.
- Application pool configuration.
- HTTP/HTTPS binding management.
- Windows network diagnostics.

### Database Administration
- SQL Server Express.
- SQL authentication.
- Database connectivity.
- SQL backup automation.
- SMO integration.

### Automation
- PowerShell scripting.
- IIS AppCmd.
- Windows Task Scheduler.
- SMB storage integration.
- Logging and email notifications.

### Troubleshooting
- Windows DPAPI credential issues.
- PowerShell module dependencies.
- IIS configuration.
- Application connectivity.
- Backup automation failures.

---

## Resume Highlights

**Windows Server Workload Migration & Backup Automation — Microsoft Azure**

- Prepared Azure-hosted Windows Server infrastructure for application and database workloads.
- Configured IIS websites, application pools, environment variables, and HTTP/HTTPS bindings.
- Implemented SQL Server Express configuration and database connectivity validation.
- Automated SQL database backup workflows using PowerShell and SQL Server SMO.
- Integrated NAS-based backup storage and Microsoft 365 email notifications.
- Troubleshot Windows credential encryption, PowerShell dependencies, IIS configuration, and connectivity.
- Prepared recurring backup execution using Windows Task Scheduler.

---

## Confidentiality Notice

This repository contains an anonymized technical case study.

The following information has intentionally been excluded:

- Client and employer identities.
- Internal server names and IP addresses.
- Private DNS names and domains.
- Proprietary application names.
- Database names and schemas.
- Passwords, access tokens, and credentials.
- Production configuration files.
- Actual database backups and unredacted logs.

This documentation focuses on general infrastructure administration, migration techniques, automation, troubleshooting, and operational practices.

Review applicable employment agreements, confidentiality obligations, and intellectual property policies before public publication.

---

**Project Category:** Cloud Infrastructure | Windows Server | IIS | SQL Server | PowerShell | Migration Automation
