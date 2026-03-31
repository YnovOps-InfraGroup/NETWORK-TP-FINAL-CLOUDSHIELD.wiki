# Matrice de Flux Réseau

## Principe fondamental

> **Deny-All par défaut — tout flux non listé ici est INTERDIT.**

## Flux autorisés

| #   | Source                    | Destination     | Proto | Port      | Direction       | Contrôle             |
| --- | ------------------------- | --------------- | ----- | --------- | --------------- | -------------------- |
| 1   | Internet                  | AppGW WAF (pip) | TCP   | 443       | Inbound         | WAF OWASP 3.2        |
| 2   | AppGW WAF (snet-prod-waf) | asg-web         | TCP   | 80        | E-W             | NSG                  |
| 3   | asg-web                   | asg-app         | TCP   | 8080      | E-W             | NSG + FW             |
| 4   | asg-app                   | asg-db          | TCP   | 5432      | E-W cross-spoke | NSG + FW             |
| 5   | AzureBastion              | Toutes VMs      | TCP   | 22        | Admin           | Bastion tunnel       |
| 6   | Tout spoke                | Azure Firewall  | \*    | \*        | Egress          | UDR forced tunneling |
| 7   | Azure Firewall            | Ubuntu repos    | TCP   | 80, 443   | Outbound        | FQDN rule            |
| 8   | Azure Firewall            | Azure Monitor   | TCP   | 443       | Outbound        | Service tag          |
| 9   | Hub GW ↔ OnPrem GW        | IPsec           | UDP   | 500, 4500 | Hybrid          | VPN Gateway          |
| 10  | snet-data-db              | PE Storage/SQL  | TCP   | 443, 1433 | PaaS            | Private Endpoint     |

## Flux REFUSÉS (preuves à fournir en soutenance)

| Source                      | Destination   | Justification                            |
| --------------------------- | ------------- | ---------------------------------------- |
| **vm-web → vm-db**          | ❌ BLOQUÉ     | Mouvement latéral interdit (ANSSI R19)   |
| **vm-db → Internet**        | ❌ BLOQUÉ     | Exfiltration impossible (ANSSI R22)      |
| **SSH via Internet**        | ❌ IMPOSSIBLE | Aucune IP publique sur les VMs           |
| **Internet → snet-data-db** | ❌ BLOQUÉ     | Zone CDE isolée                          |
| **vm-db → vm-web**          | ❌ BLOQUÉ     | DB n'initie jamais de connexion vers Web |

## Chaîne de filtrage complète

```
Internet → WAF (L7) → NSG (L4) → Azure Firewall (L7) → NSG (L4) → VM
             │            │                │                │
         OWASP 3.2   ASG-based      FQDN/ThreatIntel   ASG-based
         Prevention   deny-all       centralisé          deny-all
```

Chaque flux traverse **minimum 3 couches de filtrage** avant d'atteindre une VM.
