# [Numéro]. [Nom du projet]

> 🟢/🟡/🔵 Niveau : Débutant / Intermédiaire / Avancé

## 🎯 Objectif

*Une phrase claire sur ce que ce projet démontre en termes de compétence sécurité.*

Exemple : Ce projet démontre la capacité à sécuriser un bucket S3 selon les bonnes pratiques AWS (accès privé, chiffrement, versioning) et à automatiser ce déploiement via Terraform.

## 🏗️ Architecture

*Insère ici ton diagramme (draw.io / Lucidchart), ou un lien vers `architecture.png` dans ce dossier.*

```
[Schéma simple en ASCII ou image]
```

## ⚙️ Ce qui a été implémenté

- [ ] Élément 1 (ex : bucket S3 privé)
- [ ] Élément 2 (ex : encryption SSE-S3/KMS activée)
- [ ] Élément 3 (ex : versioning activé)
- [ ] Élément 4 (ex : IAM policy restrictive)

## 📸 Preuves visuelles (Screenshots)

| Capture | Description |
|---------|-------------|
| `screenshots/01-xxx.png` | Description de ce que montre le screenshot |
| `screenshots/02-xxx.png` | ... |

## 🧪 Tests de sécurité réalisés

*Décris un test concret que tu as fait pour valider que la sécurité fonctionne.*

**Test 1 : [nom du test]**
- Action : *ce que tu as essayé de faire*
- Résultat attendu : *✅ autorisé / ❌ refusé*
- Résultat obtenu : *...*
- Preuve : `screenshots/test-xxx.png`

## ⚙️ Déploiement (Terraform)

```bash
cd terraform/
terraform init
terraform plan
terraform apply
```

**Ressources principales créées :**
- `aws_xxx` — description
- `aws_xxx` — description

> ⚠️ Pense à faire `terraform destroy` après tes tests pour éviter des coûts inutiles (voir section Coûts ci-dessous).

## 💡 Pourquoi c'est important (Security Impact)

*2-4 phrases expliquant le risque que ce projet adresse, et pourquoi cette pratique est utilisée en entreprise.*

## 💰 Coûts AWS

| Ressource | Coût Free Tier ? | Notes |
|-----------|-------------------|-------|
| Ex: S3 | ✅ Gratuit (5 GB / 12 mois) | — |
| Ex: NAT Gateway | ❌ Payant | ~0.045$/h — détruire après usage |

## 🧠 Ce que j'ai appris

- Point clé 1
- Point clé 2

## 🚀 Améliorations futures

- Idée d'amélioration 1
- Idée d'amélioration 2
