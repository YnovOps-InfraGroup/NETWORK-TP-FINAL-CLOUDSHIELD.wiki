# Zero Trust — Micro-segmentation

## Principe

Chaque flux est **refusé par défaut** (deny-all prio 4000) et autorisé **explicitement** via ASG.

## Chaîne de flux applicatif

```
Internet
    │
    ▼
┌─────────┐
│   WAF   │  OWASP 3.2 (Protection L7 : SQLi, XSS)
└────┬────┘
     │ HTTP/80
┌────▼────┐
│ asg-web │  NSG : Deny-All SAUF WAF → 80
└────┬────┘
     │ TCP/8080
┌────▼────┐
│ asg-app │  NSG : Deny-All SAUF asg-web → 8080
└────┬────┘
     │ TCP/5432 (via Firewall inspection)
┌────▼────┐
│ asg-db  │  NSG : Deny-All SAUF snet-prod-app → 5432
└─────────┘
     │
  Deny Internet Outbound
```

## Pourquoi ASG et pas IP statiques ?

- Le sujet interdit les règles basées sur IP statiques
- Les ASG sont des **labels logiques** attachés aux NICs
- Lors d'un autoscale, les nouvelles VMs héritent de l'ASG
- Aucune modification NSG requise → élasticité native
- Conformité ANSSI R19 : segmentation dynamique

## Règles NSG critiques

### nsg-web (Spoke-Prod)

| Prio | Direction | Source        | Dest    | Port | Action   |
| ---- | --------- | ------------- | ------- | ---- | -------- |
| 100  | Inbound   | snet-prod-waf | asg-web | 80   | Allow    |
| 200  | Inbound   | AzureBastion  | asg-web | 22   | Allow    |
| 4000 | Inbound   | \*            | \*      | \*   | **Deny** |
| 100  | Outbound  | asg-web       | asg-app | 8080 | Allow    |
| 4000 | Outbound  | \*            | \*      | \*   | **Deny** |

### nsg-db (Spoke-Data)

| Prio | Direction | Source       | Dest         | Port     | Action   |
| ---- | --------- | ------------ | ------------ | -------- | -------- |
| 100  | Inbound   | 10.1.2.0/24  | asg-db       | 5432     | Allow    |
| 200  | Inbound   | AzureBastion | asg-db       | 22       | Allow    |
| 4000 | Inbound   | \*           | \*           | \*       | **Deny** |
| 100  | Outbound  | asg-db       | snet-data-pe | 443,1433 | Allow    |
| 200  | Outbound  | asg-db       | AzureMonitor | 443      | Allow    |
| 3999 | Outbound  | \*           | Internet     | \*       | **Deny** |
| 4000 | Outbound  | \*           | \*           | \*       | **Deny** |

## Preuve de concept (soutenance)

```bash
# Depuis vm-web (via Bastion) :
curl -s --connect-timeout 3 http://10.2.1.4:5432  # ❌ TIMEOUT (web ↛ db)
curl -s --connect-timeout 3 http://google.com      # ❌ TIMEOUT (pas d'Internet direct)

# Depuis vm-app (via Bastion) :
psql -h 10.2.1.4 -U dbadmin -d fintech            # ✅ OK (app → db autorisé)
```
