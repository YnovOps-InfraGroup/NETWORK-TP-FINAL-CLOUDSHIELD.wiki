# Cahier des Charges

## 1. Contexte

FinTech Global, société de transactions B2B, a subi :

- **Exfiltration** de données bancaires
- **Ransomware** déployé sur l'ensemble du SI
- **4 jours** d'arrêt total de production
- **Audit flash** Banque de France

## 2. Mandat

Construire une architecture Cloud Azure complète :

- Conforme au **Guide d'hygiène ANSSI** (42 règles)
- Modèle **Hub & Spoke** avec Zero Trust
- 100% **Infrastructure as Code** (Terraform)
- Optimisée **FinOps** (crédits étudiants)

## 3. Objectifs de sécurité

| #    | Objectif                                  | Référentiel         |
| ---- | ----------------------------------------- | ------------------- |
| OS-1 | Segmentation réseau stricte (4 VNets)     | ANSSI R19           |
| OS-2 | Zero Trust — deny-all par défaut          | ANSSI R19, R22      |
| OS-3 | Inspection centralisée (Azure Firewall)   | ANSSI R23           |
| OS-4 | Chiffrement inter-sites (IPsec IKEv2/BGP) | ANSSI R25, R21      |
| OS-5 | Admin sécurisée (Azure Bastion, clés SSH) | ANSSI R13, R22, R28 |
| OS-6 | PaaS sanctuarisé (Private Endpoints)      | ANSSI R9, R23       |
| OS-7 | Journalisation centralisée (SIEM)         | ANSSI R36, R37, R40 |
| OS-8 | Protection web (WAF OWASP 3.2)            | OWASP Top 10        |

## 4. Périmètre

### In-Scope

- 4 VNets (Hub, Spoke-Prod, Spoke-Data, OnPrem-Sim)
- Azure Firewall Standard + WAF v2
- 4 VMs Linux (B1s, sans IP publique)
- VPN IPsec IKEv2 + BGP
- Private Endpoints + DNS privées
- Azure Bastion + Log Analytics + AMA + Alertes

### Out-of-Scope

- Azure Sentinel, DDoS Standard, Azure AD P2, Backup/DR, CI/CD Pipeline

## 5. Contraintes

| Contrainte   | Valeur                                 |
| ------------ | -------------------------------------- |
| Subscription | _(voir terraform.tfvars)_              |
| Tenant       | `3c4107f0-14b9-4991-84e8-0f60a9add6d8` |
| Région       | France Central                         |
| Budget       | ~200 € (crédits étudiants)             |
| Deadline     | 14 avril 2026                          |

## 6. Livrables

| #   | Livrable        | Contenu                          |
| --- | --------------- | -------------------------------- |
| L1  | Matrice d'Audit | 5 pratiques A→E vs règles ANSSI  |
| L2  | DAT             | HLD, IPAM, matrices flux, FinOps |
| L3  | Terraform       | 16 fichiers .tf déployables      |
| L4  | Cahier Recette  | 10 preuves ANSSI techniques      |

👉 Voir le [[Cahier des Charges complet|docs/Reference/CAHIER-DES-CHARGES.md]] dans le repo.
