# Architectural Portfolio Index (`v1.0.0` Flagship Releases)

**Maintainer:** [Shruti Bawase](https://github.com/shrutibawase) — Lead DevSecOps Engineer & Enterprise Cloud Architect

---

## 1. [`agentic-devsecops-copilot`](https://github.com/shrutibawase/agentic-devsecops-copilot) (`v1.0.0`)
Autonomous SRE & DevSecOps Copilot connecting LLMs safely to Kubernetes and Terraform telemetry:
- **Model Context Protocol (MCP) Server**: JSON-RPC 2.0 `stdio` & HTTP SSE server exposing read-only cluster diagnostics, Terraform drift analysis, and sandboxed KQL queries.
- **Enterprise Hybrid RAG**: Recursive chunker, Okapi BM25 lexical ranker, and 256-dim vector cosine retrieval fused via Reciprocal Rank Fusion ($k=60$).
- **Zero-Trust LLMOps Gateway**: Multi-tier credential scrubber, Token Bucket rate limiter (TPM/RPM), FinOps cost tracker, and SHA-256 hash-chained audit ledger.
- **Autonomous Self-Healing & Multi-Agent Swarm**: AST-preserving YAML/HCL patcher, SLSA Level 3 in-toto provenance, Raft-inspired leader election with fencing tokens, and RBAC quorum consensus with SecurityAuditor veto.
- **Observability & Packaging**: Prometheus `/metrics`, W3C `traceparent` tracing, HMAC Alertmanager webhooks, multi-stage non-root Dockerfile, and Helm chart (`56/56` automated unit & E2E tests).

---

## 2. [`cloud-finops-sentinel`](https://github.com/shrutibawase/cloud-finops-sentinel) (`v1.0.0`)
Automated Multi-Cloud FinOps Discovery, Rightsizing & Shift-Left Budget Governance Engine:
- **Multi-Cloud Discovery**: Normalized Azure & AWS pricing catalog, orphaned disk/IP scanners, aged snapshot scanner, and zero-target gateway/ALB scanner.
- **Statistical P95/P99 Compute & K8s Rightsizing**: Linear-interpolated percentile utilization sizing, Kubernetes CPU/RAM slack reclamation, Savings Plan coverage gaps, and SHA-256 audited Waste Reaper.
- **Scheduling, Spot & Anomaly Detection**: Business calendar with freeze windows & `prod` guards, 80/20 Spot allocator, Z-Score/EWMA spend anomaly detector, and 12-month OPEX forecaster.
- **Shift-Left Governance & Packaging**: Infracost PR budget gates (`PASS`/`WARN`/`BLOCK`), tag compliance audits, proportional chargeback ledger, Prometheus OpenMetrics exporter (`/metrics`, `/audit`, `/healthz`), non-root Dockerfile, and Helm CronJob (`24/24` automated unit & E2E tests).

---

## 3. [`azure-enterprise-landing-zones`](https://github.com/shrutibawase/azure-enterprise-landing-zones) (`v1.0.0`)
Enterprise Azure Cloud Adoption Framework (CAF) Hub-and-Spoke Architecture in Terraform & Terragrunt:
- Hub-and-Spoke network topology with Azure Firewall Premium TLS inspection, UDR `0.0.0.0/0` forced tunneling, and Key Vault private endpoints.
- Enterprise Policy-as-Code, Log Analytics Workspace, Data Collection Rules (DCR), KQL runbooks, Infracost PR gating, Geo-Redundant Backup Vaults, and Cross-Region DR (`eastus2`/`centralus`) validated by 35+ automated E2E checks.

---

## 4. [`zero-trust-k8s-gitops`](https://github.com/shrutibawase/zero-trust-k8s-gitops) (`v1.0.0`)
Zero-Trust AKS GitOps & Software Supply Chain Security Reference Platform:
- Keyless OIDC container signing with Sigstore Cosign, SLSA Level 3 provenance, SBOM generation, Kyverno non-root/signature admission policies, Cilium eBPF L7 microsegmentation, and ArgoCD GitOps delivery.

---

## 5. [`azure-vm-app-deployment`](https://github.com/shrutibawase/azure-vm-app-deployment) (`v1.0.0`)
Modular Production Azure VM Application Stack in Terraform & Ansible:
- End-to-end hardened VM provisioning, NSG segmentation, automated configuration management, Key Vault secret injection, and CI/CD validation workflows.
