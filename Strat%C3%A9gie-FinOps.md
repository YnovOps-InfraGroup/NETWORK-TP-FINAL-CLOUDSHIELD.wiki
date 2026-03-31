# Stratégie FinOps

## Estimation des coûts

| Ressource                  | Coût/heure    | Coût/jour (8h) | Coût/mois (22j) |
| -------------------------- | ------------- | -------------- | --------------- |
| Azure Firewall Standard    | ~1,30 €       | ~10,40 €       | ~228 €          |
| VPN Gateway VpnGw1 ×2      | ~0,76 €       | ~6,08 €        | ~134 €          |
| Application Gateway WAF v2 | ~0,25 €       | ~2,00 €        | ~44 €           |
| Azure Bastion Basic        | ~0,12 €       | ~0,96 €        | ~21 €           |
| VMs Standard_B1s ×4        | ~0,04 €       | ~0,32 €        | ~7 €            |
| Log Analytics + Storage    | —             | —              | ~1 €            |
| **TOTAL**                  | **~2,47 €/h** | **~19,76 €**   | **~435 €**      |

## Leviers d'économie

| Levier                                           | Impact                 | Commande                          |
| ------------------------------------------------ | ---------------------- | --------------------------------- |
| `terraform destroy` chaque soir                  | **-70%**               | `terraform destroy -auto-approve` |
| `terraform apply` chaque matin                   | ~30 min de déploiement | `terraform apply -auto-approve`   |
| Phase 1 sans VPN (`deploy_vpn_gateways = false`) | **-0,76 €/h**          | Variable dans tfvars              |
| VMs B1s (burstable)                              | Plus petit SKU         | Suffisant pour PoC                |
| WAF `min_capacity = 0`                           | Coût nul au repos      | Autoscale natif                   |
| Bastion Basic (pas Standard)                     | -50% vs Standard       | SKU = "Basic"                     |

## Budget réel estimé

| Scénario                                       | Durée          | Coût         |
| ---------------------------------------------- | -------------- | ------------ |
| **PoC 2 semaines** (8h/j, destroy chaque soir) | 80h effectives | **~200 €**   |
| Phase 1 seule (sans VPN)                       | 80h            | **~135 €**   |
| Phase 2 complète (VPN activé 2 jours)          | 80h + 16h VPN  | **~210 €**   |
| 1 mois complet 24/7 (NE PAS FAIRE)             | 720h           | **~1 780 €** |

## Règles d'or

1. **Jamais laisser tourner la nuit** — Azure Firewall seul = 1,30 €/h × 16h = 20,80 € gaspillés
2. **VPN uniquement pour la recette** — Les 2 gateways = 0,76 €/h = 18 €/jour de plus
3. **Vérifier les coûts chaque matin** — `az consumption usage list`
4. **Destroy le vendredi soir** — Le week-end = 48h × 2,47 €/h = 118 € économisés
