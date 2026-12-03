---
titulo: "Infrastructure as Code: Terraform y CloudFormation"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Cloud, contenedores y CI/CD"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - Cloud y movil]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Infrastructure as Code: Terraform y CloudFormation — Guía exhaustiva 🧰

> Cloud, contenedores y CI/CD. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En cloud, contenedores y ci/cd, infrastructure as code: terraform y cloudformation es una competencia core del pentester. La mentalidad es metódica: entender el protocolo/sistema, identificar la superficie, validar hipótesis con evidencia, documentar para reproducibilidad.

Cada técnica tiene su contexto: no se aplica fuerza bruta donde basta enumeración pasiva; no se escala privilegios sin antes mapear el grafo de confianza. El pentester profesional prioriza signal over noise.

## 2. Base teórica

AWS: IAM (users, groups, roles, policies), S3 (buckets, ACLs, policies), EC2 (IMDSv2, SSRF), Lambda (env vars, layers), CloudFormation (stacks, drift), Secrets Manager. Azure: Entra ID (users, groups, apps), RBAC (owner, contributor, reader), Managed Identities, Key Vault, Storage, AD Connect. GCP: IAM (roles, bindings), Service Accounts, Metadata Server, GKE (nodes, pods, RBAC), Cloud Storage, Workload Identity. K8s: API server, etcd, kubelet, scheduler, controller-manager, admission controllers, RBAC, network policies. Container escape: runc (CVE-2019-5736), privileged pods, hostPath, docker.sock. CI/CD: GitHub Actions (workflows, secrets, runners), GitLab CI (pipelines, variables, runners), Jenkins (jobs, credentials, script console). Secrets: trufflehog, gitleaks, OIDC tokens. IaC: Terraform (state, providers, modules), CloudFormation. Serverless: Lambda, Cloud Functions, Cloud Run, EventArc. Detection: CloudTrail, GuardDuty, Security Hub, Defender, Chronicle. Multi-cloud: identity federation, cross-account roles.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `aws iam list-users` | enum IAM |
| `aws s3 ls s3://bucket` | enum S3 |
| `aws sts get-caller-identity` | identity |
| `az ad user list` | Azure AD |
| `gcloud iam service-accounts list` | GCP SA |
| `kubectl auth can-i --list` | K8s RBAC |
| `trivy image nginx:latest` | container scan |
| `tfsec .` | IaC scan |
| `prowler aws` | cloud audit |

## 4. Flujo práctico en Kali

1. AWS IAM enum + privilege escalation (Pacu)
2. S3 bucket enum + public access test
3. EC2 IMDSv2 SSRF test
4. Azure Entra ID conditional access test
5. GCP Workload Identity Federation test
6. K8s RBAC + NetworkPolicy + admission test
7. Container escape (privileged pod, hostPath, docker.sock)
8. CI/CD: GitHub Actions workflow_dispatch + secrets
9. Terraform plan + tfsec + drift detection
10. CloudTrail multi-region + GuardDuty findings.

## 5. Profundidad: qué pasa por dentro

Cloud: shared responsibility model (provider: physical, network, hypervisor; customer: data, identity, config, app). AWS IAM: policies (identity-based, resource-based, permissions boundaries, SCPs, session policies). S3: bucket policies, ACLs, block public access, encryption (SSE-S3, SSE-KMS, SSE-C). EC2 IMDSv2: token required (PUT /latest/api/token), SSRF -> metadata. Lambda: env vars (secrets), layers, VPC, execution role. Azure Entra ID: PIM (privileged identity management), Conditional Access, Identity Protection. GCP: IAM conditions, Workload Identity Federation, Organization Policy. K8s: API server (authN/authZ/admission), etcd (encrypted), kubelet (TLS), RBAC (Role/ClusterRole, Binding), NetworkPolicy (CNI), PSP/OPA/Gatekeeper. Container escape: runc CVE-2019-5736 (host path), privileged pod (--privileged), hostPath mount, docker.sock access. CI/CD: GitHub Actions (workflow_dispatch, pull_request_target, secrets, environments), GitLab CI (variables, protected, rules), Jenkins (script console, credentials, agents). Secrets: trufflehog (entropy + regex + verification), gitleaks (rules), OIDC tokens (short-lived). IaC: Terraform state (remote backend, locking, encryption), plan (review changes), drift detection. Serverless: Lambda@Edge, Cloud Functions, Cloud Run, EventArc triggers. Detection: CloudTrail (management/data events), GuardDuty (threat intel, ML), Security Hub (findings aggregation), Defender for Cloud, Chronicle (SIEM). Multi-cloud: identity federation (AWS IAM Roles Anywhere, Azure Arc, GCP WIF), cross-account roles.

## 6. Configuración avanzada y rendimiento

AWS: Pacu (exploitation framework), CloudFox (enum), ScoutSuite (audit). Azure: Stormspotter (graph), MicroBurst (enum), PowerZure. GCP: GCPFirewallEnum, gcp-audit. K8s: kube-hunter, kube-bench, kubescape, Popeye. CI/CD: GitHub Actions (permissions: read-only default), GitLab (protected variables), Jenkins (CSRF, script console disable). Terraform: tfsec, checkov, terrascan, driftctl. Cloud detection: Sigma rules -> CloudTrail/GuardDuty -> SIEM.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| AWS IAM policy wildcards | overprivileged | condition keys + boundary |

## 8. Seguridad, legal y alcance

Cloud: solo cuentas/proyectos de prueba. AWS/Azure/GCP: sandbox/billing alerts. K8s: cluster dedicado. Container escape: solo lab. CI/CD: repo/fork de prueba. Secrets: rotar tras prueba. IaC: plan/apply solo en test. Serverless: funciones de prueba. Detection: solo logs de prueba.

---

## 9. Ejercicios

1. AWS IAM enum + privilege escalation (Pacu)
2. S3 bucket enum + public access test
3. EC2 IMDSv2 SSRF test
4. Azure Entra ID conditional access test
5. GCP Workload Identity Federation test
6. K8s RBAC + NetworkPolicy + admission test
7. Container escape (privileged pod, hostPath, docker.sock)
8. CI/CD: GitHub Actions workflow_dispatch + secrets
9. Terraform plan + tfsec + drift detection
10. CloudTrail multi-region + GuardDuty findings.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - Cloud y movil]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
