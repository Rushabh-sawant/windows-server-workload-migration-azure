
# Azure Windows Server Migration, Hybrid Connectivity & CI/CD Automation

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4)
![Windows Server](https://img.shields.io/badge/OS-Windows%20Server%202022-0078D6)
![IIS](https://img.shields.io/badge/Web%20Server-IIS-0078D4)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927)
![Azure DevOps](https://img.shields.io/badge/CI%2FCD-Azure%20DevOps-0078D7)
![PowerShell](https://img.shields.io/badge/Automation-PowerShell-5391FE)

## Project Overview

This project documents an anonymized infrastructure migration involving Windows Server workloads, IIS-hosted applications, and SQL Server databases from an on-premises environment to Microsoft Azure.

The project focused on establishing Azure infrastructure, hybrid network connectivity, application hosting, database configuration, and deployment automation using Azure DevOps.

The objective was to build a structured migration environment while maintaining secure connectivity between on-premises infrastructure and Azure.

All company-specific information, application names, internal addresses, credentials, and proprietary configurations have been excluded.

## Objectives

- Prepare Azure infrastructure for application workload migration.
- Deploy and configure Windows Server 2022 on Azure.
- Establish hybrid connectivity using Site-to-Site VPN architecture.
- Configure IIS for application hosting.
- Configure SQL Server and database connectivity.
- Migrate application configuration to the new environment.
- Configure Azure DevOps self-hosted agent infrastructure.
- Automate application deployment through Azure DevOps pipelines.
- Automate SQL Server database backups using PowerShell.
- Validate application availability and troubleshoot migration issues.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud | Microsoft Azure |
| Compute | Azure Virtual Machines |
| Operating System | Windows Server 2022 |
| Networking | Azure VNet, Subnets, NSG |
| Hybrid Connectivity | Azure VPN Gateway, Site-to-Site VPN, IPsec/IKE |
| On-premises Network | Firewall/VPN appliance |
| Web Hosting | IIS 10 |
| Application Runtime | ASP.NET Core / .NET |
| Database | Microsoft SQL Server |
| CI/CD | Azure DevOps Pipelines |
| Build & Deployment | Self-hosted Azure DevOps Agent |
| Scripting | PowerShell |
| Security | NSG, Windows Firewall, SSL/TLS |
| Backup | SQL Server Backup, PowerShell, Network Storage |

## High-Level Architecture

The architecture consists of an on-premises network connected to an Azure virtual network through a Site-to-Site VPN design.

Application workloads and SQL Server are hosted on Azure Windows Server infrastructure. Azure DevOps provides deployment automation through a self-hosted agent.

```mermaid
flowchart TB
    subgraph ONPREM["On-Premises Environment"]
        USERS["Internal Users"]
        SOURCE["Source Infrastructure"]
        FW["Firewall / VPN Appliance"]
        AGENT["Azure DevOps Self-Hosted Agent"]
    end

    subgraph AZURE["Microsoft Azure"]
        VPN["Azure VPN Gateway"]
        VNET["Azure Virtual Network"]

        subgraph SUBNET["Workload Subnet"]
            VM["Windows Server 2022 VM"]
            IIS["IIS Web Server"]
            APP["Application Workloads"]
            SQL["SQL Server"]
        end

        NSG["Network Security Group"]
    end

    DEVOPS["Azure DevOps Services"]

    USERS --> SOURCE
    SOURCE --> FW
    FW <-->|"Encrypted IPsec/IKE Tunnel"| VPN
    VPN --> VNET
    VNET --> SUBNET
    VM --> IIS
    IIS --> APP
    APP --> SQL
    NSG -.-> SUBNET

    DEVOPS -->|"Deployment Pipeline"| AGENT
    AGENT -->|"Deployment"| IIS
```

> **VPN validation note:** The Site-to-Site VPN architecture and Azure networking components were part of the migration setup. However, the tunnel was observed in a disconnected state with no traffic during troubleshooting. End-to-end hybrid connectivity should therefore not be represented as successfully validated.

## 1. Azure Infrastructure Setup

Prepared the Azure environment to host migrated application workloads.

### Infrastructure components

- Azure Resource Group.
- Azure Virtual Network.
- Subnets for workload isolation.
- Network Security Groups.
- Windows Server 2022 Azure Virtual Machine.
- Network interface and IP configuration.
- Required inbound and outbound network access.

### Implementation activities

- Created and configured Azure networking resources.
- Deployed Windows Server 2022 virtual machine.
- Configured network interfaces and DNS settings.
- Reviewed NSG rules for required application and administration traffic.
- Configured Windows Server roles and prerequisites.
- Prepared the server for IIS and SQL Server workloads.

## 2. Hybrid Connectivity – Site-to-Site VPN

A Site-to-Site VPN architecture was included to establish encrypted communication between the on-premises environment and Azure.

### Architecture components

| Component | Purpose |
|---|---|
| On-premises VPN appliance | Provides the on-premises VPN endpoint |
| Azure VPN Gateway | Provides the Azure VPN endpoint |
| Local Network Gateway | Represents the on-premises VPN device and network configuration |
| Azure Virtual Network | Hosts the migrated workloads |
| GatewaySubnet | Dedicated subnet for the Azure VPN Gateway |
| IPsec/IKE tunnel | Provides encrypted connectivity between both environments |

### Connectivity flow

```text
On-Premises Network
        |
        v
On-Premises Firewall / VPN Appliance
        |
        | Encrypted IPsec/IKE Tunnel
        |
        v
Azure VPN Gateway
        |
        v
Azure Virtual Network
        |
        v
Azure Workload Subnet
        |
        +---- Windows Server / IIS
        |
        +---- SQL Server
```

### Implementation activities

- Prepared Azure VPN Gateway infrastructure.
- Configured the Local Network Gateway representation.
- Defined the on-premises and Azure network parameters.
- Configured the Site-to-Site VPN connection.
- Reviewed VPN connection status.
- Investigated tunnel connectivity and traffic status.

### Validation status

The VPN resources and connection architecture were configured as part of the migration work. However, the connection was observed as disconnected with zero traffic during troubleshooting.

The VPN gateway also introduced ongoing Azure infrastructure costs, so temporary removal of the VPN resources was considered.

**Important:** Successful end-to-end Site-to-Site VPN connectivity is not claimed as a completed validation.

## 3. Windows Server 2022 Configuration

Prepared the Azure virtual machine to host the application and database workloads.

### Activities

- Configured Windows Server 2022.
- Installed required Windows Server roles and features.
- Prepared IIS hosting prerequisites.
- Configured server-level application requirements.
- Reviewed Windows Firewall configuration.
- Configured required network access.
- Troubleshot service and application availability.

## 4. IIS Application Hosting and Migration

Configured IIS to host migrated application workloads.

### Activities

- Prepared IIS on the Azure Windows Server.
- Configured websites and application pools.
- Reviewed application pool identities and runtime settings.
- Configured application bindings.
- Configured HTTP and HTTPS access.
- Reviewed SSL/TLS certificate configuration.
- Updated application environment settings.
- Identified and corrected outdated database connection endpoint references.
- Troubleshot IIS configuration and application availability.

### Application configuration migration

Application configuration required careful review because existing settings contained references to the previous database environment.

PowerShell and IIS configuration tools were used to inspect and update application pool environment variables.

Changes were made with attention to preserving existing configuration values and avoiding unnecessary modifications.

### IIS validation

- Verified IIS service availability.
- Checked HTTP and HTTPS listener availability.
- Performed local HTTP/HTTPS requests.
- Verified an application endpoint returned an HTTP success response.

> A successful response from an individual endpoint does not establish that every application feature or database-dependent workflow is working correctly.

## 5. SQL Server Configuration and Database Migration

Prepared SQL Server on the Azure Windows Server environment and addressed database connectivity requirements.

### Activities

- Configured SQL Server instance connectivity.
- Reviewed SQL Server network configuration.
- Configured TCP connectivity.
- Reviewed SQL Server authentication settings.
- Verified database availability.
- Reviewed database access and permissions.
- Updated application database connection references.
- Troubleshot SQL connectivity and migration-related database errors.

### Database validation

Validation included checking:

- SQL Server service availability.
- TCP listener availability.
- Database online status.
- Application database connection configuration.
- SQL Server authentication and access requirements.

Database availability alone does not establish that all application transactions or business workflows have been validated.

## 6. Azure DevOps Self-Hosted Agent

Configured a self-hosted Azure DevOps agent on Windows Server infrastructure to support deployment activities.

### Activities

- Prepared the Windows environment for the agent.
- Configured the Azure DevOps agent.
- Registered the agent with an agent pool.
- Installed and configured the agent as a Windows service.
- Verified agent service status.
- Investigated agent connectivity and pipeline execution.
- Reviewed pipeline execution on the self-hosted agent.

### Deployment workflow

```mermaid
flowchart TD
    A["Developer Commit"] --> B["Azure DevOps Pipeline"]
    B --> C["Build / Artifact Preparation"]
    C --> D["Deployment Stage"]
    D --> E["Self-Hosted Agent"]
    E --> F["IIS Application Deployment"]
    F --> G["Application Validation"]
```

## 7. CI/CD Pipeline Configuration

Worked on Azure DevOps YAML pipeline configuration for deployment automation.

### Pipeline responsibilities

- Execute deployment stages.
- Use the configured self-hosted agent pool.
- Access build artifacts.
- Execute application deployment scripts.
- Deploy application files to IIS.
- Support controlled database migration/deployment steps.
- Capture execution logs and troubleshooting information.

### Pipeline troubleshooting

Investigated:

- Agent pool selection.
- Self-hosted agent availability.
- Pipeline execution and job assignment.
- Artifact paths.
- PowerShell execution errors.
- IIS deployment issues.
- SQL migration failures.
- Migration log and failure log analysis.

The pipeline was reviewed and used during migration activities. Individual application and database deployment results should be assessed separately rather than assuming every pipeline stage completed successfully.

## 8. SQL Server Backup Automation

Developed PowerShell-based automation for SQL Server database backups.

### Backup workflow

```mermaid
flowchart TD
    A["Scheduled Task"] --> B["PowerShell Backup Script"]
    B --> C["Connect to SQL Server"]
    C --> D["Generate Database Backups"]
    D --> E["Copy / Store Backups on Network Storage"]
    E --> F["Verify Backup Files"]
    F --> G["Generate Logs"]
    G --> H["Send Notification"]
```

### Automation features

- PowerShell-based SQL Server backup execution.
- Backup destination on network storage.
- SQL Server PowerShell module integration.
- Credential handling using Windows-protected credential export.
- Backup execution logging.
- Backup file verification.
- Email notification integration.
- Scheduled execution configuration.

### Scheduled execution

A daily scheduled backup at 1:00 AM was planned using Windows Task Scheduler.

The script execution and manual backup process were tested. Final scheduled-task registration and unattended scheduled execution should be considered unverified until the task's execution history and resulting backup files are checked.

## 9. Troubleshooting and Problem Resolution

The migration involved troubleshooting infrastructure, application hosting, database connectivity, and automation issues.

| Area | Challenge | Investigation / Resolution |
|---|---|---|
| Hybrid connectivity | VPN tunnel disconnected | Reviewed VPN configuration and connection status |
| IIS | Application availability issues | Checked bindings, application pools, and HTTP/HTTPS listeners |
| Application configuration | Outdated database endpoint references | Inspected and updated IIS application pool environment variables |
| SQL Server | Application database connectivity | Reviewed TCP configuration, listener, and connection settings |
| Azure DevOps | Agent and pipeline execution | Checked agent service, pool configuration, and YAML pipeline |
| Database migration | SQL migration failures | Reviewed migration logs and failure logs |
| Backup automation | Credential import failure | Recreated credential export under the intended Windows account |
| Backup automation | Missing SQL Server PowerShell module | Installed and verified the SqlServer module |
| Task Scheduler | Scheduled execution setup | Corrected task registration parameters and prepared verification |

## 10. Security Considerations

Security was considered throughout the infrastructure and migration work.

- Avoid exposing administrative services directly to the public internet.
- Restrict network access through NSGs and Windows Firewall.
- Use encrypted hybrid connectivity where required.
- Use HTTPS for application access.
- Protect backup credentials.
- Avoid storing passwords directly in scripts.
- Restrict SQL Server access to required sources.
- Use appropriate service identities and permissions.
- Review application configuration before deployment.
- Keep production-specific information out of public documentation.

## 11. Project Validation Summary

| Component | Status |
|---|---|
| Azure Windows Server VM | Configured |
| Azure VNet and subnet | Configured |
| NSG and network rules | Configured / reviewed |
| IIS hosting | Configured |
| HTTP/HTTPS local testing | Verified |
| Individual application endpoint | HTTP success response verified |
| SQL Server configuration | Configured |
| Database availability | Verified |
| Azure DevOps self-hosted agent | Configured and service checked |
| Pipeline execution | Used and troubleshooting performed |
| Site-to-Site VPN resources | Configured |
| Site-to-Site VPN end-to-end connectivity | Not verified; tunnel observed disconnected |
| PowerShell SQL backup | Manual execution verified |
| Backup file verification | Implemented in script |
| Daily scheduled backup | Registration and unattended execution not yet verified |
| Database restore test | Not documented |

## 12. Skills Demonstrated

### Microsoft Azure
- Azure Virtual Machines
- Azure Virtual Network
- Subnet and NSG configuration
- Azure VPN Gateway
- Local Network Gateway
- Site-to-Site VPN architecture

### Windows Server Administration
- Windows Server 2022
- IIS configuration
- Windows services
- Windows Firewall
- PowerShell administration

### Database Administration
- SQL Server configuration
- TCP connectivity
- SQL authentication
- Database availability and permissions
- SQL Server backup automation

### DevOps
- Azure DevOps
- YAML pipelines
- Self-hosted agents
- Artifact deployment
- Application deployment automation
- Pipeline troubleshooting

### Automation
- PowerShell scripting
- Windows Task Scheduler
- Backup verification
- Logging and notification automation

## 13. Resume Highlights

- Worked on an on-premises to Microsoft Azure workload migration involving Windows Server 2022, IIS-hosted applications, and SQL Server.
- Configured Azure networking infrastructure, including VNets, subnets, NSGs, and Site-to-Site VPN components.
- Prepared Windows Server 2022 infrastructure for IIS application hosting and SQL Server workloads.
- Configured IIS websites, application pools, bindings, HTTPS, and application environment settings.
- Troubleshot application-to-database connectivity and SQL Server configuration.
- Configured an Azure DevOps self-hosted agent and worked on YAML-based application deployment pipelines.
- Developed PowerShell automation for SQL Server backups, logging, verification, and email notifications.

## 14. Confidentiality

This repository is an independently written technical case study intended to demonstrate infrastructure administration, cloud migration, automation, and troubleshooting experience.

It does not contain:

- Client or employer names.
- Internal company domains or hostnames.
- Production IP addresses.
- Credentials, tokens, or secrets.
- Proprietary application source code.
- Production database names or customer information.
- Confidential architecture diagrams or configuration exports.

All examples and diagrams are generalized for portfolio and educational purposes.

## Author

**Cloud & Infrastructure Administration | Azure | Windows Server | IIS | SQL Server | DevOps**

- Portfolio: https://rushabhsawant.netlify.app
- LinkedIn: https://linkedin.com/in/rushabh-sawant
