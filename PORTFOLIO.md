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

---

## 6. [`chaos-resilience-platform`](https://github.com/shrutibawase/chaos-resilience-platform) (`v1.0.0`)
Deterministic Kubernetes Fault-Injection Engine, Automated Steady-State SLO Hypothesis Validator & Continuous GameDay Scorer:
- **Steady-State SLO Hypothesis & Safety Guards**: Evaluates Availability (`>=99.5%`), P95 Latency (`<=250ms`), and 5xx rates across `baseline`/`turbulence`/`recovery` while blocking control-plane namespaces (`kube-system`, `argocd`, `kyverno`) and enforcing a `<=25%` replica blast cap.
- **Fault Drivers & Chaos Mesh CRDs**: 7 production fault drivers (`pod_kill`, `network_latency`, `packet_loss`, `cpu_stress`, `memory_stress`, `dns_blackhole`, `az_drain`) with rollback cleanup and `chaos-mesh.org/v1alpha1` YAML compilation.
- **GameDay Operations & Packaging**: Multi-window SRE error budget freeze gates (`14.4x`/`6.0x`), cascading SPOF topology detection, resilience scorecard (`0–100`, Grade `A+`–`F`), Prometheus metrics (`/metrics`, `/gameday`, `/healthz` on `:9108`), Grafana dashboard, non-root Dockerfile, and Helm weekly `CronJob` (`16/16` unit & E2E tests).

---

## 7. [`zero-trust-secrets-mesh`](https://github.com/shrutibawase/zero-trust-secrets-mesh) (`v1.0.0`)
Cryptographic SPIFFE SVID Workload Attestation, Dynamic Ephemeral JIT Secret Leasing & Mutual TLS Mesh Control Plane:
- **SPIFFE Identity & Dynamic JIT Secrets**: Issues/verifies HMAC-SHA256 JWT-SVID tokens (`spiffe://prod.zero-trust.local/ns/<ns>/sa/<sa>`) and leases short-lived PostgreSQL & Azure STS credentials with renewal/revocation.
- **Envelope KMS & Default-Deny RBAC**: 256-bit DEK/KEK separation with Encrypt-then-MAC integrity, `v1 -> v2` key re-wrapping, glob-based SPIFFE path policies, and MFA gates for break-glass access.
- **mTLS CA, OIDC Federation & ESO Packaging**: Short-lived X.509 workload certificates with CRL revocation, AWS STS / Azure Managed Identity OIDC exchange, Shannon entropy secret leak scanner, SHA-256 hash-chained audit ledger, `external-secrets.io/v1beta1` CRD generator, Prometheus (`/metrics`, `/status`, `/healthz` on `:9110`), non-root Dockerfile, and Helm chart (`12/12` unit & E2E tests).

---

## 8. [`ebpf-supply-chain-guardian`](https://github.com/shrutibawase/ebpf-supply-chain-guardian) (`v1.0.0`)
eBPF Kernel Runtime Security, CycloneDX 1.5 SBOM CVSS/EPSS/KEV Gating, SLSA v1.0 Level 3 Provenance & Kubernetes Admission Control Plane:
- **eBPF Syscall Enforcer & Tetragon Compiler**: Evaluates `openat`, `execve`, `ptrace`, `mount`, and `connect` syscalls (`ALLOW`/`ALERT`/`SIGKILL`) to stop credential reads, `CAP_SYS_ADMIN` escapes, `/tmp` binary drops, and reverse shells while compiling `cilium.io/v1alpha1` `TracingPolicy` YAML.
- **CycloneDX SBOM, SLSA L3 & Sigstore Rekor**: Enforces CISA KEV + CVSS/EPSS + copyleft license gates, validates in-toto `https://slsa.dev/provenance/v1` envelopes + RFC 6962 Rekor Merkle inclusion proofs, and generates `kyverno.io/v1` `ClusterPolicy` manifests.
- **Drift Detection, Live Webhook & Packaging**: Detects writable `/tmp` drops and ELF binary tampering into a SHA-256 hash-chained `SecurityIncidentLedger`, serves live `POST /validate` (`AdmissionReview v1`) + Prometheus `/metrics` on `:9112`, Grafana dashboard, non-root Dockerfile, and Helm Chart with `ValidatingWebhookConfiguration` (`11/11` unit & E2E tests).

---

## 9. [`otel-trace-rca-engine`](https://github.com/shrutibawase/otel-trace-rca-engine) (`v1.0.0`)
OpenTelemetry Distributed Trace DAG Processor, Tail-Based Error/Latency Sampler, Leaf-First Root-Cause Attribution & Live OTLP HTTP Receiver:
- **Trace DAG & Tail Sampling**: Computes interval-merged exclusive self-time across overlapping async child spans, extracts longest Critical Paths, and buffers traces for deterministic `ERROR` / `>=500ms` / `HTTP 5xx` tail sampling.
- **Root-Cause Attribution & Correlation**: Isolates `ORIGIN_FAULT` leaves over `DOWNSTREAM_CASCADE` callers, parses OTLP/HTTP `resourceSpans` JSON, checks W3C `traceparent`/`tracestate` continuity, links structured `ERROR` logs, and flags statistical latency regressions (`Z >= 3.0`).
- **Live OTLP Receiver, Collector & Helm Packaging**: Serves `POST /v1/traces`, `/healthz`, `/status`, and Prometheus `/metrics` on `:9114`, ships `otel-collector-config.yaml`, Grafana RCA dashboard, non-root Dockerfile, and Kubernetes Helm Chart (`10/10` unit & live OTLP E2E tests).

---

## 10. [`progressive-canary-mesh`](https://github.com/shrutibawase/progressive-canary-mesh) (`v1.0.0`)
Automated Progressive Delivery, Kayenta-Style Statistical Canary Judge, Multi-Region Failover & Istio/Argo Rollouts Traffic Controller:
- **Statistical Canary Judge & Rollout Machine**: Combines Welch's unequal-variance t-test, non-parametric Cliff's delta effect size, and hard SLA ceilings to output `PROMOTE`/`HOLD`/`ROLLBACK`, driving `5% -> 25% -> 50% -> 100%` ramps with instant rollback and SHA-256 transition receipts.
- **Mesh Compilation, Shadow Mirroring & Freeze Gates**: Compiles Istio `VirtualService`, Argo `Rollout`, and `mirrorPercentage` dark-launch YAML manifests while enforcing SRE burn-rate freezes (`14.4x` 1h / `6.0x` 6h), synthetic smoke probes, proportional regional draining, and `X-Canary-Signature-256` HMAC notifications.
- **Live Evaluation Server & Packaging**: Serves `POST /evaluate`, `/healthz`, `/status`, and Prometheus `/metrics` on `:9116`, ships a Grafana dashboard, non-root Dockerfile, and Kubernetes Helm Chart (`9/9` unit & live HTTP E2E tests).
