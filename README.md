# ☁️ AWS Cloud Security Portfolio

Portfolio de projets pratiques en sécurité Cloud AWS, construits progressivement du niveau débutant (CCP) au niveau avancé (Security Specialty). Chaque projet inclut infrastructure-as-code (Terraform), documentation, preuves visuelles et tests de sécurité réels.

## 🎯 Objectif

Démontrer des compétences concrètes en :
- **IAM & Least Privilege** — gestion fine des accès
- **Sécurité réseau** — VPC, subnets, security groups
- **Chiffrement** — KMS, encryption at rest / in transit
- **Détection de menaces** — GuardDuty, Security Hub
- **Audit & forensic** — CloudTrail, CloudWatch
- **Automatisation de la sécurité** — Lambda, réponse à incident
- **Infrastructure as Code** — Terraform

## 🗂️ Projets

| # | Projet | Niveau | Statut | Lien |
|---|--------|--------|--------|------|
| 1 | Secure S3 Bucket Lab | 🟢 Débutant | ⬜ | [`01-s3-secure-bucket`](./01-s3-secure-bucket) |
| 2 | IAM Least Privilege | 🟢 Débutant | ⬜ | [`02-iam-least-privilege`](./02-iam-least-privilege) |
| 3 | CloudTrail Monitoring | 🟢 Débutant | ⬜ | [`03-cloudtrail-monitoring`](./03-cloudtrail-monitoring) |
| 4 | Secure VPC Architecture | 🟡 Intermédiaire | ⬜ | [`04-secure-vpc`](./04-secure-vpc) |
| 5 | Multi-layer Security Web App | 🟡 Intermédiaire | ⬜ | [`05-secure-web-app`](./05-secure-web-app) |
| 6 | Centralized Logging System | 🟡 Intermédiaire | ⬜ | [`06-centralized-logging`](./06-centralized-logging) |
| 7 | Threat Detection (GuardDuty) | 🔵 Avancé | ⬜ | [`07-threat-detection`](./07-threat-detection) |
| 8 | KMS Encryption Project | 🔵 Avancé | ⬜ | [`08-kms-encryption`](./08-kms-encryption) |
| 9 | Incident Response Automation | 🔵 Avancé | ⬜ | [`09-incident-response`](./09-incident-response) |
| 10 | Zero Trust Architecture (Capstone) | 🔵 Avancé | ⬜ | [`10-zero-trust`](./10-zero-trust) |

> Statuts : ⬜ à faire · 🟨 en cours · ✅ terminé

## 🛠️ Stack technique

- **IaC** : Terraform
- **Scripting** : Python (boto3), Bash
- **Documentation** : Markdown, diagrammes d'architecture
- **Cloud** : AWS (Free Tier)

## 🚀 Comment lire ce portfolio

Chaque dossier de projet contient :
- `README.md` — objectif, architecture, ce qui a été implémenté, impact sécurité
- `terraform/` — code d'infrastructure
- `policies/` — policies IAM en JSON
- `screenshots/` — preuves visuelles (AWS Console)

## 👨‍💻 Auteur

Aspirant Cloud Security Engineer — en formation active (AWS Cloud Quest + projets pratiques).

[LinkedIn](#) · [Contact](#)
