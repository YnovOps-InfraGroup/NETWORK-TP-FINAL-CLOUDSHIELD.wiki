# ☁️ Cloud Shield — Wiki Projet

> **Landing Zone Azure "Secure by Design"** — Cabinet de conseil mandaté pour sécuriser l'infrastructure d'une FinTech victime d'un incident cyber critique.

> 📖 **[Consulter la documentation complète sur GitHub Pages →](https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/)**

> 🖼️ **Schéma PNG avec icônes Azure officielles :**
> [Voir le schéma](https://raw.githubusercontent.com/YnovOps-InfraGroup/NETWORK-TP-FINAL-CLOUDSHIELD/main/docs/assets/diagrams/cloudshield-azure-icons.png)

---

## 🟢 Statut du Projet — 10/04/2026

| Composant          | Statut        | Détail                                                             |
| ------------------ | ------------- | ------------------------------------------------------------------ |
| **Terraform IaC**  | ✅ Validé     | 16 fichiers, `terraform validate` OK, pre-commit hooks ✅          |
| **Infrastructure** | ✅ Détruite   | Déployée 01/04, détruite 09/04 (budget FinOps)                     |
| **Fixes Sécurité** | ✅ Appliquées | Bastion SSH (nsg_app + nsg_db), Ed25519 SSH, NSG port 22 OK        |
| **Documentation**  | ✅ Alignée    | SKU Standard_B1s, RG = 1 (PoC), tous livrables validés             |
| **GitHub Pages**   | ✅ Live       | https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/ |
| **Wiki**           | ✅ 11 pages   | Architecture, ANSSI, Commandes, FinOps                             |
| **Livrables**      | ✅ 4/4        | L1 Audit • L2 DAT • L3 Terraform • L4 Recette (33 preuves)         |
| **Soutenance**     | 📅 14/04/2026 | Prêt : infra détruite, docs statiques, PowerPoint 13 slides        |

### 📜 Historique du Statut

| Date           | État        | Événement                                                        |
| -------------- | ----------- | ---------------------------------------------------------------- |
| **01/04/2026** | ✅ Déployé  | Infrastructure complète — 79 ressources, Phase Éco validée       |
| **09/04/2026** | ✅ Détruit  | Audit pré-destruction complet, infrastructure détruite (FinOps)  |
| **10/04/2026** | ✅ Optimisé | Bastion SSH fixes, documentation SKU/RG alignée, prêt soutenance |

---

## 📦 Livrables du Projet

> Les 4 livrables obligatoires conformes au sujet Cloud Shield.

|   #    | Livrable                                      | Description                                                                                                | Accès                                                                                                          |
| :----: | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **L1** | 🔍 **Matrice d'Audit & Écarts**               | Analyse des 5 pratiques dangereuses (A→E) • Règles ANSSI violées • Risques cyber • Remédiation             | [[Audit ANSSI]]                                                                                                |
| **L2** | 🏗️ **DAT — Dossier d'Architecture Technique** | Schéma HLD Hub & Spoke • Plan IPAM • Matrice de flux • Justifications Azure • Chapitres FinOps & DevSecOps | [📄 DAT complet](https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/#/Livrables/LIVRABLE-2-DAT) |
| **L3** | 💻 **Code Terraform (IaC)**                   | 16 fichiers `.tf` • Architecture Hub & Spoke • Zero Trust • Firewall • WAF • Bastion • VPN • PaaS sécurisé | [🔗 Code source](https://github.com/YnovOps-InfraGroup/NETWORK-TP-FINAL-CLOUDSHIELD/tree/main/terraform)       |
| **L4** | ✅ **Cahier de Recette & 10 Preuves ANSSI**   | 10 règles ANSSI réseau/cloud • Configuration Azure correspondante • Méthode de preuve • Commandes de test  | [[Preuves ANSSI]]                                                                                              |

### 📋 Détail des Livrables

<details>
<summary><b>L1 — Matrice d'Audit (5 pratiques analysées)</b></summary>

| Pratique | Intitulé                                  | Règles ANSSI  | Niveau de Risque |
| :------: | ----------------------------------------- | :-----------: | :--------------: |
|  **A**   | Réseau plat unique (10.0.0.0/8)           | R19, R22, R9  |   🔴 Critique    |
|  **B**   | IP publiques + SSH root + MDP trivial     | R8, R13, R22  |   🔴 Critique    |
|  **C**   | Tunnel GRE en clair sur Internet          | R25, R19, R21 |   🔴 Critique    |
|  **D**   | Logs en RAM, aucune journalisation        | R36, R38, R40 |   🔴 Critique    |
|  **E**   | Accès Internet total depuis la production | R22, R23, R27 |   🔴 Critique    |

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

|  #  | Règle ANSSI                       | Test de Preuve                      |
| :-: | --------------------------------- | ----------------------------------- |
|  1  | R19 — Segmentation réseau         | 4 VNets isolés (Hub & Spoke)        |
|  2  | R22 — Passerelle sécurisée        | UDR + curl google.com → timeout     |
|  3  | R13 — Authentification forte      | Clés SSH Ed25519, zéro IP publique  |
|  4  | R25 — Chiffrement inter-sites     | VPN IPsec IKEv2 + BGP Connected     |
|  5  | R36 — Journalisation centralisée  | Log Analytics + Syslog + Flow Logs  |
|  6  | R19 — Micro-segmentation ZT       | Ping Web→DB = timeout               |
|  7  | R27 — Interdiction accès Internet | Azure Firewall FQDN deny-by-default |
|  8  | R28 — Admin sécurisée (Bastion)   | SSH tunnel, 0 port 22 ouvert        |
|  9  | R9 — Ressources sensibles (PE)    | Private Endpoints + DNS privées     |
| 10  | R40 — Gestion incidents           | Alert Rules + Action Group SecOps   |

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
| 📊 **Rapport Infracost**            | [infracost-report.html](https://ynovops-infragroup.github.io/NETWORK-TP-FINAL-CLOUDSHIELD/infracost/infracost-report.html)      |

---

| Info           | Valeur                |
| -------------- | --------------------- |
| **Région**     | France Central        |
| **IaC**        | Terraform AzureRM 4.x |
| **Conformité** | Guide ANSSI Hygiène   |
| **Approche**   | Zero Trust + FinOps   |
| **Soutenance** | 14 avril 2026         |
