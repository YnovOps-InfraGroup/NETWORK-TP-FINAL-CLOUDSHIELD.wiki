# ☁️ Cloud Shield — Wiki Projet

> **Landing Zone Azure "Secure by Design"** — Cabinet de conseil mandaté pour sécuriser l'infrastructure d'une FinTech victime d'un incident cyber critique.

> 📖 **[Consulter la documentation complète sur GitHub Pages →](https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/)**

> 🖼️ **Schéma PNG avec icônes Azure officielles :**
> [Voir le schéma](https://raw.githubusercontent.com/YnovOps-InfraGroup/NETWORK-TP-FINAL-CLOUDSHIELD/main/docs/assets/diagrams/cloudshield-azure-icons.png)

---

## 🟢 Statut du Projet — 01/04/2026

| Composant                 | Statut        | Détail                                                             |
| ------------------------- | ------------- | ------------------------------------------------------------------ |
| **Terraform IaC**         | ✅ Validé     | 16 fichiers, `terraform validate` OK                               |
| **Déploiement Phase Éco** | ✅ Déployé    | 79 ressources dans `rg-cloudshield-prod` (francecentral)           |
| **Coût actuel**           | 💰 ~2 €/j     | Firewall/WAF/Bastion = OFF — activables en 1 ligne                 |
| **GitHub Pages**          | ✅ Live       | https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/ |
| **Wiki**                  | ✅ 11 pages   | Architecture, ANSSI, Commandes, FinOps                             |
| **Livrables**             | ✅ 4/4        | L1 Audit • L2 DAT • L3 Terraform • L4 Recette                      |
| **Captures ANSSI**        | ⏳ En attente | 10 preuves à faire après déploiement complet                       |
| **Soutenance**            | 📅 14/04/2026 | 10 min présentation + 5 min Q&A                                    |

### Ressources déployées

| VNet            | CIDR         | VMs                                   |
| --------------- | ------------ | ------------------------------------- |
| vnet-hub        | 10.0.0.0/16  | —                                     |
| vnet-spoke-prod | 10.1.0.0/16  | vm-web (10.1.1.4) • vm-app (10.1.2.4) |
| vnet-spoke-data | 10.2.0.0/16  | vm-db (10.2.1.4)                      |
| vnet-onprem-sim | 10.10.0.0/16 | vm-onprem (10.10.1.4)                 |

> **Private Endpoints :** blob → 10.2.2.4 • sql → 10.2.2.5

---

## 📦 Livrables du Projet

> Les 4 livrables obligatoires conformes au sujet Cloud Shield.

|   #    | Livrable                                      | Description                                                                                                | Accès                                                                                                    |
| :----: | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **L1** | 🔍 **Matrice d'Audit & Écarts**               | Analyse des 5 pratiques dangereuses (A→E) • Règles ANSSI violées • Risques cyber • Remédiation             | [[Audit ANSSI]]                                                                                          |
| **L2** | 🏗️ **DAT — Dossier d'Architecture Technique** | Schéma HLD Hub & Spoke • Plan IPAM • Matrice de flux • Justifications Azure • Chapitres FinOps & DevSecOps | [📄 DAT complet](https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/#/Livrables/LIVRABLE-2-DAT)     |
| **L3** | 💻 **Code Terraform (IaC)**                   | 16 fichiers `.tf` • Architecture Hub & Spoke • Zero Trust • Firewall • WAF • Bastion • VPN • PaaS sécurisé | [🔗 Code source](https://github.com/YnovOps-InfraGroup/NETWORK-TP-FINAL-CLOUDSHIELD/tree/main/terraform) |
| **L4** | ✅ **Cahier de Recette & 10 Preuves ANSSI**   | 10 règles ANSSI réseau/cloud • Configuration Azure correspondante • Méthode de preuve • Commandes de test  | [[Preuves ANSSI]]                                                                                        |

### 📋 Détail des Livrables

<details>
<summary><b>L1 — Matrice d'Audit (5 pratiques analysées)</b></summary>

| Pratique | Intitulé                                     | Règles ANSSI  | Niveau de Risque |
| :------: | -------------------------------------------- | :-----------: | :--------------: |
|  **A**   | Accès admin via IP publique sans MFA         |  R1, R2, R9   |   🔴 Critique    |
|  **B**   | Base de données exposée sur Internet         | R14, R22, R30 |   🔴 Critique    |
|  **C**   | Trafic inter-tiers non filtré (flat network) | R11, R12, R25 |     🟠 Élevé     |
|  **D**   | Logs et monitoring absents                   | R33, R34, R37 |     🟠 Élevé     |
|  **E**   | Secrets en clair dans le code                | R15, R20, R31 |   🔴 Critique    |

Détail complet : [[Audit ANSSI]]

</details>

<details>
<summary><b>L2 — Architecture Hub & Spoke</b></summary>

```
                    ┌─────────────────────┐
                    │    Azure Firewall    │
                    │    (Egress/DNAT)     │
                    └──────────┬──────────┘
                               │
               ┌───────────────┼───────────────┐
               │          VNet Hub             │
               │        10.0.0.0/16            │
               │  ┌─────────┐ ┌─────────────┐  │
               │  │ Bastion │ │ GatewaySubnet│  │
               │  └─────────┘ └──────┬──────┘  │
               └───────┬─────────────┼─────────┘
                       │             │
              Peering  │             │  VPN IPsec
          ┌────────────┤             ├────────────┐
          │            │             │            │
   ┌──────┴──────┐ ┌──┴───────┐ ┌───┴──────┐ ┌──┴──────────┐
   │ Spoke Prod  │ │Spoke Data│ │  OnPrem   │ │  (Future)   │
   │ 10.1.0.0/16 │ │10.2.0/16│ │10.3.0/16  │ │  QA / Pre   │
   │ Web│App│Mgmt│ │ DB │Mgmt│ │  Simulated│ │  Scalable   │
   └─────────────┘ └─────────┘ └───────────┘ └─────────────┘
```

Détail complet : [[Architecture]] • [[Plan Adressage IPAM]] • [[Matrice de Flux]]

</details>

<details>
<summary><b>L3 — Code Terraform (16 fichiers)</b></summary>

| Fichier                     | Rôle                                      |
| --------------------------- | ----------------------------------------- |
| `network.tf`                | VNets, Subnets, Peerings                  |
| `security.tf`               | NSG, ASG, micro-segmentation              |
| `firewall.tf`               | Azure Firewall + règles DNAT/Network/App  |
| `waf.tf`                    | Application Gateway + WAF v2              |
| `bastion.tf`                | Azure Bastion (accès sécurisé)            |
| `vpn.tf`                    | VPN Gateway + connexion IPsec/BGP         |
| `compute.tf`                | VMs Web, App, DB, jumpbox OnPrem          |
| `paas.tf`                   | Key Vault + SQL + Private Endpoints + DNS |
| `routing.tf`                | UDR — forçage trafic via Firewall         |
| `observability.tf`          | Log Analytics + diagnostics               |
| `resource_groups.tf`        | Resource Groups                           |
| `locals.tf`                 | Tags, conventions de nommage              |
| `variables.tf`              | Variables paramétrables                   |
| `outputs.tf`                | Sorties (IPs, FQDNs)                      |
| `providers.tf`              | Provider AzureRM 4.x                      |
| `terraform.tfvars.template` | Template des valeurs                      |

[Voir le code](https://github.com/YnovOps-InfraGroup/NETWORK-TP-FINAL-CLOUDSHIELD/tree/main/terraform)

</details>

<details>
<summary><b>L4 — 10 Preuves ANSSI</b></summary>

|  #  | Règle ANSSI                     | Test de Preuve                        |
| :-: | ------------------------------- | ------------------------------------- |
|  1  | R1 — Filtrage flux entrants     | WAF bloque injection SQL              |
|  2  | R11 — Cloisonnement réseau      | Ping Web→DB = timeout                 |
|  3  | R12 — Contrôle flux inter-zones | NSG deny-all par défaut               |
|  4  | R14 — Chiffrement transit       | TLS 1.2 forcé partout                 |
|  5  | R15 — Gestion secrets           | Key Vault + Private Endpoint          |
|  6  | R22 — Protection BDD            | SQL sans IP publique                  |
|  7  | R25 — Least privilege           | RBAC + ASG par tier                   |
|  8  | R30 — Accès admin sécurisé      | Bastion uniquement (0 port 22 ouvert) |
|  9  | R33 — Journalisation            | Log Analytics centralisé              |
| 10  | R37 — Supervision alertes       | Métriques Firewall + NSG flow logs    |

Détail complet : [[Preuves ANSSI]]

</details>

---

## 📚 Documentation Complète

## 🖼️ Schémas visibles (PNG)

- [Schéma Azure officiel (PNG)](https://raw.githubusercontent.com/YnovOps-InfraGroup/NETWORK-TP-FINAL-CLOUDSHIELD/main/docs/assets/diagrams/cloudshield-azure-icons.png)
- [Schéma InfraMap HCL (PNG)](https://raw.githubusercontent.com/YnovOps-InfraGroup/NETWORK-TP-FINAL-CLOUDSHIELD/main/docs/assets/diagrams/inframap-hcl.png)
- [Page architecture complète (GitHub Pages)](https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/#/Reference/ARCHITECTURE)

### 🏗️ Architecture & Conception

| Page                    | Contenu                                             |
| ----------------------- | --------------------------------------------------- |
| [[Cahier des Charges]]  | Exigences fonctionnelles, sécurité, opérationnelles |
| [[Architecture]]        | Hub & Spoke HLD, justifications techniques          |
| [[Plan Adressage IPAM]] | Tous les CIDRs, subnets, réservations               |
| [[Matrice de Flux]]     | Flux autorisés/refusés par zone et protocole        |

### 🔒 Sécurité & Conformité

| Page              | Contenu                                       |
| ----------------- | --------------------------------------------- |
| [[Audit ANSSI]]   | 5 pratiques A→E, règles violées, remédiations |
| [[Zero Trust]]    | Micro-segmentation NSG/ASG, deny-all, PoC     |
| [[Preuves ANSSI]] | 10 preuves exécutables avec commandes         |

### 🚀 Opérations & FinOps

| Page                    | Contenu                                         |
| ----------------------- | ----------------------------------------------- |
| [[Commandes Terraform]] | Cheat sheet : init, plan, apply, destroy        |
| [[Commandes Azure CLI]] | Cheat sheet : diagnostic, NSG, Firewall         |
| [[Stratégie FinOps]]    | Coûts estimés, optimisations, destroy quotidien |

---

## 🔗 Liens Rapides

| Ressource                           | Lien                                                                                                                            |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 📖 **GitHub Pages** (doc navigable) | [ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD](https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/) |
| 💻 **Code Terraform**               | [terraform/](https://github.com/YnovOps-InfraGroup/NETWORK-TP-FINAL-CLOUDSHIELD/tree/main/terraform)                            |
| 📊 **Rapport Infracost**            | [infracost-report.html](https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/infracost/infracost-report.html)                   |

---

| Info           | Valeur                |
| -------------- | --------------------- |
| **Région**     | France Central        |
| **IaC**        | Terraform AzureRM 4.x |
| **Conformité** | Guide ANSSI Hygiène   |
| **Approche**   | Zero Trust + FinOps   |
| **Soutenance** | 14 avril 2026         |
