# Audit ANSSI — 5 Pratiques Défaillantes

## Résumé

42 violations du Guide d'hygiène ANSSI identifiées sur 5 pratiques critiques.

## Pratique A — Réseau plat (10.0.0.0/8)

| Champ            | Détail                                                                                    |
| ---------------- | ----------------------------------------------------------------------------------------- |
| **Description**  | Wi-Fi invité et BDD bancaires sur le même switch, aucune segmentation                     |
| **Règles ANSSI** | R19 (segmentation), R22 (passerelle sécurisée Internet), R9 (droits ressources sensibles) |
| **PCI-DSS**      | Exigence 1.2, 1.3                                                                         |
| **Risque**       | Mouvement latéral total — ransomware déployé en 1 saut                                    |
| **Remédiation**  | Hub & Spoke, NSG + ASG deny-all, micro-segmentation Zero Trust                            |

## Pratique B — IP publiques + SSH root + P@ssword123

| Champ            | Détail                                                                   |
| ---------------- | ------------------------------------------------------------------------ |
| **Description**  | BDD MySQL avec IP publique, SSH root, mot de passe trivial               |
| **Règles ANSSI** | R8 (comptes nominatifs), R10 (politique MDP), R13 (auth forte), R22, R28 |
| **PCI-DSS**      | Exigence 2.1, 8.2, 8.5                                                   |
| **Risque**       | Compromission immédiate par scanner automatisé (Shodan)                  |
| **Remédiation**  | Azure Bastion, clés SSH Ed25519, aucune IP publique, comptes nominatifs  |

## Pratique C — Tunnel GRE en clair

| Champ            | Détail                                                                  |
| ---------------- | ----------------------------------------------------------------------- |
| **Description**  | Lyon → Siège par GRE — aucun chiffrement, intégrité ni authentification |
| **Règles ANSSI** | R25 (chiffrement inter-sites), R19, R21 (protocoles réseaux sécurisés)  |
| **PCI-DSS**      | Exigence 4.1                                                            |
| **Risque**       | Interception totale du trafic par sniffer (Wireshark)                   |
| **Remédiation**  | VPN IPsec IKEv2 + BGP, AES-256-GCM, SHA-384, PFS                        |

## Pratique D — Logs en RAM uniquement

| Champ            | Détail                                                                             |
| ---------------- | ---------------------------------------------------------------------------------- |
| **Description**  | Logs routeurs en RAM, effacés au reboot, aucune centralisation                     |
| **Règles ANSSI** | R36 (journalisation), R37 (sauvegarde logs), R38 (audits), R40 (gestion incidents) |
| **PCI-DSS**      | Exigence 10.1, 10.5, 10.7                                                          |
| **Risque**       | Aveuglement total — forensique impossible, conformité invérifiable                 |
| **Remédiation**  | Log Analytics + NSG Flow Logs + AMA + DCR + Action Group + alertes                 |

## Pratique E — Accès Internet total depuis la production

| Champ            | Détail                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Description**  | Serveurs en production avec accès Internet complet et non filtré       |
| **Règles ANSSI** | R22 (passerelle sécurisée), R27 (interdiction accès Internet serveurs) |
| **PCI-DSS**      | Exigence 1.2, 1.3                                                      |
| **Risque**       | Le ransomware a contacté son serveur C2 pour télécharger le payload    |
| **Remédiation**  | Azure Firewall + UDR forced tunneling, FQDN whitelist uniquement       |

👉 Matrice complète : voir **[Livrable 1](../docs/Livrables/LIVRABLE-1-MATRICE-AUDIT.md)** dans le repo.
