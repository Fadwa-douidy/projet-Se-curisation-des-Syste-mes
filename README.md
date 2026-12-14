# Audit de sécurité et hardening d'un environnement Active Directory (Secuvia)

Projet réalisé en binôme dans le cadre du Mastère Cybersécurité, SUPINFO Paris (PGE.4 2025-2026).

**Auteures :** Nadia Loukdache · Fadwa Douidy

> Projet réalisé dans un laboratoire virtualisé isolé. Aucune action n'a été menée sur des machines hors périmètre.

## Contexte

Secuvia est une entreprise fictive de 600 employés répartis sur 4 sites. Son infrastructure hybride repose sur Windows Server 2022 (Active Directory, DNS, DHCP, ADCS) et sur des serveurs applicatifs Linux. Elle présente une forte dette technique : configurations par défaut dangereuses, pas de segmentation des accès administrateurs et pas de journalisation centralisée.

**Objectif :** auditer l'existant, corriger les failles avec des preuves avant/après, puis proposer une stratégie de gouvernance.

## Résultat de l'audit

Un chemin d'attaque de **4 étapes** permettait d'atteindre un niveau de privilège élevé dans le domaine, à partir d'un simple compte utilisateur.

| Domaine | Constat | Statut |
|---|---|---|
| Active Directory | Chemin d'attaque en 4 hops, absence de tiering administratif | À traiter |
| DNS | Transfert de zone (AXFR) non restreint | Corrigé |
| ADCS | Web Enrollment activé en HTTP (vulnérabilité ESC8, relais NTLM) | Corrigé |
| DHCP | Aucun filtre d'autorisation des équipements | Réduit |
| Serveur Linux | Pas de HTTPS (port 443 fermé) | Corrigé |
| Journalisation | Pas de journalisation centralisée | À traiter |

## Méthodologie

1. **Phase offensive :** énumération, scans et analyse des vulnérabilités.
2. **Phase défensive :** hardening des services critiques, avec preuves avant/après.

**Outils :** Nmap, BloodHound, Certipy, testssl.sh, dig.

## Répartition du travail

| Phase | Tâche | Réalisée par |
|---|---|---|
| Audit | Énumération AD (BloodHound) et audit ADCS (Certipy) | Nadia |
| Audit | Scans Nmap, audit DNS (AXFR) et audit TLS (testssl.sh) | Fadwa |
| Remédiation | Hardening ADCS | Nadia |
| Remédiation | Restriction DNS, activation HTTPS/TLS, filtrage DHCP | Fadwa |
| Gouvernance | Registre des risques et plan d'actions à 90 jours | Binôme |
| Gouvernance | Matrice RACI et infographie de synthèse | Nadia |

## Remédiations appliquées

- **DNS :** transferts de zone restreints. `dig axfr` retourne désormais `Transfer failed`.
- **ADCS :** Web Enrollment désactivé. Certipy retourne `Connection refused`, ce qui réduit le risque ESC8.
- **DHCP :** filtrage d'autorisation activé dans le lab. DHCP Snooping recommandé en production.
- **TLS :** HTTPS activé sur le serveur Linux. TLS 1.2/1.3 confirmé par testssl.sh avec une réponse `HTTP 200 OK`.

## Limites et perspectives

- Le tiering administratif (Tier 0/1/2) et la réduction des sessions privilégiées sur les contrôleurs de domaine restent à mettre en œuvre.
- La journalisation centralisée (ELK, rsyslog) est planifiée mais pas déployée.
- Le certificat TLS du serveur Linux est auto-signé. Il est à remplacer, avec HSTS.
- Le DHCP Snooping n'est pas applicable dans le lab. Il est documenté comme recommandation pour la production.

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `4SYSE – Sécurisation des Systèmes d'Entreprise.pdf` | Rapport complet |
| `Registre_des_risques_4SYSE_Secuvia.xlsx` | Registre des risques (Top 10) |
| `Plan_Actions_90Jours_Secuvia.xlsx` | Plan d'actions priorisé sur 90 jours |
| `Matrice_RACI_4SYSE_Secuvia.xlsx` | Matrice RACI |
| `Capture_Secuvia_Audit_Proofs/` | Preuves avant/après (captures) |
| `bh-graph-*.json` et archive BloodHound | Exports BloodHound du chemin d'attaque |

## Compétences mobilisées

Audit de sécurité Active Directory · Hardening Windows Server et Linux · Sécurité DNS, DHCP et PKI (ADCS) · TLS · Analyse de risques · Plan d'actions et gouvernance (RACI)
