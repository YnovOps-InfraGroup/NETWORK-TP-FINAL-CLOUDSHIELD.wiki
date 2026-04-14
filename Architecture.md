# Architecture Hub & Spoke

## Schémas PNG (rendu garanti)

![Schéma Azure officiel](https://raw.githubusercontent.com/YnovOps-InfraGroup/NETWORK-TP-FINAL-CLOUDSHIELD/main/docs/assets/diagrams/cloudshield-azure-icons.png)

![Schéma InfraMap HCL](https://raw.githubusercontent.com/YnovOps-InfraGroup/NETWORK-TP-FINAL-CLOUDSHIELD/main/docs/assets/diagrams/inframap-hcl.png)

- Diagrammes complets interactifs : [GitHub Pages / ARCHITECTURE](https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/#/Reference/ARCHITECTURE)

## Schéma HLD

```
                          INTERNET
                     ┌───────┴───────┐
                     │               │
                ┌────▼────┐    ┌────▼─────┐
                │   WAF   │    │  VPN GW  │
                │ AppGW v2│    │  Hub     │
                └────┬────┘    └────┬─────┘
                     │              │
    ┌────────────────┼──────────────┼────────────────┐
    │            HUB VNET (10.0.0.0/16)              │
    │                                                 │
    │  Azure Firewall  → inspecte TOUT le trafic      │
    │  Azure Bastion   → admin SSH/RDP sécurisé       │
    │  GatewaySubnet   → VPN IPsec/BGP                │
    └───┬─────────────────────┬──────────────────┬───┘
        │ Peering             │ Peering          │ IPsec
   ┌────▼──────┐       ┌─────▼──────┐    ┌─────▼──────┐
   │SPOKE-PROD │       │SPOKE-DATA  │    │ONPREM-SIM  │
   │10.1.0.0/16│       │10.2.0.0/16 │    │10.10.0.0/16│
   │           │       │            │    │            │
   │ vm-web    │       │ vm-db      │    │ vm-onprem  │
   │ vm-app    │       │ PE-Storage │    │            │
   │ WAF snet  │       │ PE-SQL     │    │            │
   └───────────┘       └────────────┘    └────────────┘
```

## Pourquoi Hub & Spoke ?

| Critère     | Hub & Spoke        | VNet unique      | Azure vWAN    |
| ----------- | ------------------ | ---------------- | ------------- |
| Isolation   | ✅ VNets séparés   | ❌ Subnets seuls | ✅ Bonne      |
| Coût        | ✅ Adapté PoC      | ✅ Minimal       | ❌ Cher       |
| Scalabilité | ✅ Ajout de spokes | ❌ Limité        | ✅ Excellente |
| Contrôle    | ✅ FW centralisé   | ⚠️ NSG seul      | ✅ Intégré    |

**Choix : Hub & Spoke** — meilleur compromis coût/sécurité/scalabilité pour un PoC FinTech.

## Principes de conception

1. **Blast radius** : si Spoke-Prod est compromis, Spoke-Data reste isolé
2. **Scalabilité** : ajout de Spoke-QA/PreProd sans toucher au Hub
3. **Conformité ANSSI R19** : cloisonnement effectif entre zones
4. **Inspection centralisée** : tout le trafic passe par Azure Firewall
5. **Zero Trust** : deny-all par défaut sur chaque NSG

## Composants Azure

| Composant         | SKU       | Exigence        | Justification                     |
| ----------------- | --------- | --------------- | --------------------------------- |
| Azure Firewall    | Standard  | R22, R27 egress | Inspection L7, FQDN, Threat Intel |
| Azure Bastion     | Basic     | R13, R28 admin  | SSH tunnel sans IP publique       |
| VPN Gateway ×2    | VpnGw1    | R25 hybridation | IPsec IKEv2 + BGP                 |
| App Gateway       | WAF_v2    | OWASP ingress   | WAF 3.2 Prevention                |
| NSG + ASG         | —         | R19 Zero Trust  | Micro-segmentation dynamique      |
| Private Endpoints | —         | R9, R23 PaaS    | Zéro endpoint public              |
| Log Analytics     | PerGB2018 | R36, R40 SIEM   | Centralisation des logs           |
