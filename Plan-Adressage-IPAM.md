# Plan d'Adressage IP (IPAM)

## Vue globale

| VNet                     | CIDR         | Rôle                                |
| ------------------------ | ------------ | ----------------------------------- |
| **vnet-hub-cloudshield** | 10.0.0.0/16  | Hub — sécurité, egress, hybridation |
| **vnet-spoke-prod**      | 10.1.0.0/16  | Production — application 3-tiers    |
| **vnet-spoke-data**      | 10.2.0.0/16  | Données — CDE PCI-DSS               |
| **vnet-onprem-sim**      | 10.10.0.0/16 | Simulation On-Premises (Lyon)       |
| _Réservé_                | 10.3.0.0/16  | Pre-Prod (scalabilité future)       |
| _Réservé_                | 10.4.0.0/16  | QA (scalabilité future)             |

## Hub — vnet-hub-cloudshield (10.0.0.0/16)

| Subnet              | CIDR        | Taille | Usage                       |
| ------------------- | ----------- | ------ | --------------------------- |
| AzureFirewallSubnet | 10.0.1.0/26 | 62 IPs | Azure Firewall (nom imposé) |
| AzureBastionSubnet  | 10.0.2.0/26 | 62 IPs | Azure Bastion (nom imposé)  |
| GatewaySubnet       | 10.0.3.0/27 | 30 IPs | VPN Gateway (nom imposé)    |

## Spoke-Prod — vnet-spoke-prod (10.1.0.0/16)

| Subnet        | CIDR        | Taille  | Usage                      |
| ------------- | ----------- | ------- | -------------------------- |
| snet-prod-web | 10.1.1.0/24 | 251 IPs | Tier 1 — Web (Flask)       |
| snet-prod-app | 10.1.2.0/24 | 251 IPs | Tier 2 — Application       |
| snet-prod-waf | 10.1.3.0/24 | 251 IPs | Application Gateway WAF v2 |

## Spoke-Data — vnet-spoke-data (10.2.0.0/16)

| Subnet       | CIDR        | Taille  | Usage                            |
| ------------ | ----------- | ------- | -------------------------------- |
| snet-data-db | 10.2.1.0/24 | 251 IPs | Tier 3 — Database (PostgreSQL)   |
| snet-data-pe | 10.2.2.0/24 | 251 IPs | Private Endpoints (Storage, SQL) |

## OnPrem-Sim — vnet-onprem-sim (10.10.0.0/16)

| Subnet          | CIDR         | Taille  | Usage                   |
| --------------- | ------------ | ------- | ----------------------- |
| GatewaySubnet   | 10.10.0.0/27 | 30 IPs  | VPN Gateway On-Premises |
| snet-onprem-srv | 10.10.1.0/24 | 251 IPs | Serveurs simulés        |

## IPs réservées

| Ressource      | IP               | Type                  |
| -------------- | ---------------- | --------------------- |
| Azure Firewall | 10.0.1.4         | Privée (next-hop UDR) |
| vm-web         | DHCP (10.1.1.x)  | Privée uniquement     |
| vm-app         | DHCP (10.1.2.x)  | Privée uniquement     |
| vm-db          | DHCP (10.2.1.x)  | Privée uniquement     |
| vm-onprem      | DHCP (10.10.1.x) | Privée uniquement     |

> **Zéro IP publique sur les VMs** — conformément à ANSSI R22.

## IPs des Ressources Déployées

### VMs (Ubuntu 22.04 LTS — Standard_B1s)

| VM                 | IP Privée   | Subnet        | ASG     |
| ------------------ | ----------- | ------------- | ------- |
| vm-web-cloudshield | 10.1.1.4    | snet-prod-web | asg-web |
| vm-app-cloudshield | 10.1.2.4    | snet-prod-app | asg-app |
| vm-db-cloudshield  | 10.2.1.4    | snet-data-db  | asg-db  |
| vm-onprem-sim      | 10.10.1.4   | snet-onprem-srv | —     |

### Private Endpoints (snet-data-pe — 10.2.2.0/24)

| Ressource PaaS        | PE Name               | IP Privée |
| ---------------------- | --------------------- | --------- |
| Storage Account (Blob) | pe-blob-cloudshield   | 10.2.2.4  |
| Azure SQL Server       | pe-sql-cloudshield    | 10.2.2.5  |

### DNS Privées

| Zone                               | Liens VNet       |
| ---------------------------------- | ---------------- |
| `privatelink.blob.core.windows.net`| Hub, Spoke-Data  |
| `privatelink.database.windows.net` | Hub, Spoke-Data  |
