# Preuves ANSSI — 10 Tests Techniques

## Résumé

| #   | Règle ANSSI                 | Test                                | Résultat attendu        |
| --- | --------------------------- | ----------------------------------- | ----------------------- |
| 1   | R19 — Segmentation          | Portail : 4 VNets distincts         | 4 address spaces isolés |
| 2   | R22 — Passerelle sécurisée  | `curl google.com` depuis vm-web     | ❌ Timeout              |
| 3   | R13 — Auth forte            | NIC vm-db → "Public IP: None"       | Zéro IP publique        |
| 4   | R25 — Chiffrement VPN       | Connection Status = Connected       | IPsec IKEv2 + BGP       |
| 5   | R36 — Journalisation        | KQL : `Syslog \| summarize count()` | Données présentes       |
| 6   | R19/ZT — Micro-segmentation | vm-web ping vm-db                   | ❌ Timeout              |
| 7   | R27 — Interdiction Internet | `curl google.com` depuis vm-app     | ❌ Bloqué par FW        |
| 8   | R28 — Admin sécurisée       | Session Bastion active              | SSH tunnel fonctionnel  |
| 9   | R9 — Ressources sensibles   | `nslookup` PE Storage               | IP privée 10.2.2.x      |
| 10  | R40 — Gestion incidents     | Alert Rule : >500 denied/5min       | Action Group configuré  |

## Détail des tests

### Test 1 — Segmentation réseau (R19)

```bash
# Portail Azure → Resource Group → Virtual Networks
# Capturer les 4 VNets avec CIDRs disjoints
az network vnet list -g rg-cloudshield-prod -o table
```

### Test 2 — Pas d'accès Internet direct (R22)

```bash
# Via Bastion sur vm-web :
curl -s --connect-timeout 5 http://google.com
# Résultat : timeout (forcé via Firewall par UDR)
```

### Test 3 — Authentification forte (R13)

```bash
# Portail : VM → Networking → "Public IP: None"
# Portail : VM → Overview → "Auth type: SSH public key"
az vm show -g rg-cloudshield-prod -n vm-web --query "osProfile.linuxConfiguration"
```

### Test 4 — Chiffrement VPN (R25)

```bash
az network vpn-connection show \
  --name cn-vpn-hub-to-onprem -g rg-cloudshield-prod \
  --query "{status:connectionStatus, protocol:connectionProtocol, bgp:enableBgp}"
```

### Test 5 — Journalisation (R36)

```kql
Syslog
| where TimeGenerated > ago(1h)
| summarize count() by Computer, Facility
| order by count_ desc
```

### Test 6 — Étanchéité Web → DB (R19 Zero Trust)

```bash
# Via Bastion sur vm-web :
nc -zv 10.2.1.4 5432 -w 3
# Résultat : Connection timed out (mouvement latéral bloqué)
```

### Test 7 — Filtrage sortant (R27)

```bash
# Via Bastion sur vm-app :
curl -s --connect-timeout 5 http://example.com
# Résultat : bloqué par Azure Firewall
```

### Test 8 — Administration sécurisée (R28)

```bash
# Portail Azure → Bastion → Connect → vm-web
# Capture : session SSH active via tunnel Bastion
az network bastion ssh --name bastion-cloudshield \
  -g rg-cloudshield-prod --target-resource-id <vm-id> \
  --auth-type ssh-key --username azureuser
```

### Test 9 — Ressources sensibles PaaS (R9)

```bash
# Via Bastion sur vm-db :
nslookup stcloudshielddata.blob.core.windows.net
# Résultat : 10.2.2.x (IP privée du Private Endpoint)
```

### Test 10 — Gestion des incidents et alerting (R40)

```bash
# Portail Azure → Monitor → Alerts → Alert Rules
# Capturer : "FW Denied Flows > 500 in 5 min" → Action Group → email SecOps
```

👉 Détail complet : voir **[Livrable 4 — Cahier de Recette](https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/#/Livrables/LIVRABLE-4-CAHIER-RECETTE)**
