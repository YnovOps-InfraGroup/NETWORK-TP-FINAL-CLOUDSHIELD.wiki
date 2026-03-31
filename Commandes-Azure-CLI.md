# Commandes Azure CLI

## Authentification

```bash
# Login
az login

# Vérifier le compte actif
az account show --output table

# Sélectionner la subscription
az account set --subscription "4b580ad2-a9e9-4c88-9f85-83c2bf43ce21"
```

## Réseau

```bash
# Lister les VNets
az network vnet list -g rg-cloudshield-prod -o table

# Vérifier les peerings
az network vnet peering list --vnet-name vnet-hub-cloudshield -g rg-cloudshield-prod -o table

# Effective Routes sur une NIC
az network nic show-effective-route-table --name nic-vm-web -g rg-cloudshield-prod -o table

# Effective Security Rules
az network nic list-effective-nsg --name nic-vm-web -g rg-cloudshield-prod
```

## VPN

```bash
# Status VPN
az network vpn-connection show --name cn-vpn-hub-to-onprem -g rg-cloudshield-prod \
  --query "{status:connectionStatus, protocol:connectionProtocol, bgp:enableBgp}"

# Routes BGP apprises
az network vnet-gateway list-learned-routes --name vpngw-hub-cloudshield -g rg-cloudshield-prod -o table
```

## Firewall

```bash
# Status Firewall
az network firewall show --name fw-hub-cloudshield -g rg-cloudshield-prod \
  --query "{provisioningState:provisioningState, threatIntelMode:threatIntelMode}"

# Lister les règles
az network firewall policy rule-collection-group list --policy-name fwpol-hub-cloudshield -g rg-cloudshield-prod -o table
```

## Bastion

```bash
# Connexion SSH via Bastion
az network bastion ssh --name bastion-cloudshield \
  --resource-group rg-cloudshield-prod \
  --target-resource-id $(az vm show -g rg-cloudshield-prod -n vm-web --query id -o tsv) \
  --auth-type ssh-key --username azureuser --ssh-key ~/.ssh/id_ed25519
```

## Monitoring

```bash
# Vérifier Log Analytics
az monitor log-analytics workspace show --workspace-name law-cloudshield -g rg-cloudshield-prod -o table

# Query KQL depuis CLI
az monitor log-analytics query -w <workspace-id> \
  --analytics-query "Syslog | where TimeGenerated > ago(1h) | summarize count() by Computer"
```

## Private Endpoints

```bash
# Vérifier les PE
az network private-endpoint list -g rg-cloudshield-prod -o table

# DNS resolution test (depuis vm-db via Bastion)
nslookup stcloudshielddata.blob.core.windows.net
# → Doit résoudre en 10.2.2.x (IP privée)
```

## Coûts

```bash
# Vérifier la consommation actuelle
az consumption usage list --start-date 2026-03-31 --end-date 2026-04-01 -o table

# Budget restant
az consumption budget list -o table
```
