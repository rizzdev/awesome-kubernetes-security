# Awesome Kubernetes Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools and resources for locking down Kubernetes, checked by hand.

Most "best Kubernetes security tools" roundups are a vendor's product page in disguise, or the same six CNCF projects copied from 2022 without anyone checking if they're still maintained. This is what I actually reach for: runtime detection, admission control, scanning, RBAC auditing, network policy, secrets management, supply chain security, pentest tooling, and the hardening references I keep going back to.

A tool earns a spot here by doing something specific well and being open about how it does it. I'll list a sixty-star project right next to a CNCF graduate if it solves a real problem, since the goal is usefulness, not popularity. What gets cut: anything archived, anything whose own maintainers say to use something else instead, and anything that's just a weaker copy of a tool already on the list.

🌿 means it's newer and still under 500 stars. Often worth a try, just less proven than the ones that have been around a while.

## Contents

<table>
<tr>
<td valign="top">

- [🛡️ Runtime Security &amp; Enforcement](#runtime-security)
- [⚖️ Admission Control &amp; Policy](#admission-control)
- [🔍 Scanning, Linting &amp; Benchmarks](#scanning-linting-benchmarks)
- [📦 Image &amp; Supply Chain Security](#image-supply-chain)

</td>
<td valign="top">

- [🌐 Network Security](#network-security)
- [🔐 Secrets Management](#secrets-management)
- [🔑 RBAC Tooling](#rbac-tooling)
- [🗡️ Pentest &amp; Attack Simulation](#pentest-attack-simulation)

</td>
<td valign="top">

- [🧱 Hardening &amp; Compliance](#hardening-compliance)
- [📚 Learning, Training &amp; Community](#learning-training-community)
- [📖 Books](#books)

</td>
</tr>
</table>

---

<a id="runtime-security"></a>
## 🛡️ Runtime Security & Enforcement

- **[Falco](https://github.com/falcosecurity/falco)** · CNCF graduated eBPF runtime threat detection for containers, Kubernetes and hosts
- **[Tetragon](https://github.com/cilium/tetragon)** · eBPF-based runtime observability and enforcement from the Cilium project
- **[Tracee](https://github.com/aquasecurity/tracee)** · Aqua Security's eBPF runtime security and forensics tool for spotting suspicious behavior
- **[KubeArmor](https://github.com/kubearmor/KubeArmor)** · CNCF sandbox runtime enforcement using LSMs (AppArmor, SELinux, BPF-LSM) to restrict pod file, process and network behavior
- **[Inspektor Gadget](https://github.com/inspektor-gadget/inspektor-gadget)** · CNCF framework of eBPF gadgets for deep system and network inspection on Kubernetes and Linux hosts
- **[Security Profiles Operator](https://github.com/kubernetes-sigs/security-profiles-operator)** · Official Kubernetes SIG operator for managing seccomp, SELinux and AppArmor profiles across a cluster
- **[gVisor](https://github.com/google/gvisor)** · Google's application kernel providing sandboxed container isolation as a lightweight VM alternative
- **[Kata Containers](https://github.com/kata-containers/kata-containers)** · VM-based container runtime giving pods hardware-level isolation instead of a shared kernel
- **[Contrast](https://github.com/edgelesssys/contrast)** · Runs confidential container workloads in hardware-isolated micro-VMs on top of Kata Containers, source-available under BSL 🌿
- **[StackRox (RHACS core)](https://github.com/stackrox/stackrox)** · Red Hat backed Kubernetes-native platform covering build, deploy and runtime protection
- **[NeuVector](https://github.com/neuvector/neuvector)** · SUSE backed container security platform with a Layer 7 container firewall and runtime protection
- **[Falcosidekick](https://github.com/falcosecurity/falcosidekick)** · Forwards Falco security events to 50+ downstream tools like Slack, SIEMs and webhooks
- **[Falco Talon](https://github.com/falcosecurity/falco-talon)** 🌿 · Response engine that takes automated remediation actions when Falco fires an alert
- **[kguardian](https://github.com/kguardian-dev/kguardian)** 🌿 · eBPF tool that watches pod traffic and syscalls to auto-generate NetworkPolicy and seccomp profiles
- **[Runtime Radar](https://github.com/Runtime-Radar/runtime-radar)** 🌿 · Runtime security monitoring and incident response for containerized environments

<a id="admission-control"></a>
## ⚖️ Admission Control & Policy

- **[Kyverno](https://github.com/kyverno/kyverno)** · Kubernetes-native policy engine that uses Kubernetes resources instead of a new policy language
- **[OPA Gatekeeper](https://github.com/open-policy-agent/gatekeeper)** · Policy controller built on Open Policy Agent, backs Azure Policy and GKE Policy Controller
- **[Kubewarden](https://github.com/kubewarden/adm-controller)** · CNCF sandbox policy engine that runs policies as WebAssembly modules, in any language that compiles to Wasm
- **[Polaris](https://github.com/FairwindsOps/polaris)** · Fairwinds policy engine with 30+ built-in checks, runs as dashboard, admission controller or CLI
- **[Rönd](https://github.com/rond-authz/rond)** 🌿 · Lightweight OPA-based sidecar that distributes policy enforcement through your application
- **[kube-review](https://github.com/anderseknert/kube-review)** 🌿 · CLI for testing OPA policies against AdmissionReview objects before deploying them as webhooks

<a id="scanning-linting-benchmarks"></a>
## 🔍 Scanning, Linting & Benchmarks

- **[Trivy](https://github.com/aquasecurity/trivy)** · Most-starred open source scanner for vulnerabilities, misconfigurations, secrets and SBOMs
- **[Kubescape](https://github.com/kubescape/kubescape)** · CNCF incubating all-in-one platform scanning against NSA-CISA, MITRE ATT&CK and CIS benchmarks
- **[kube-bench](https://github.com/aquasecurity/kube-bench)** · Checks whether Kubernetes is deployed according to the CIS Kubernetes Benchmark
- **[Checkov](https://github.com/bridgecrewio/checkov)** · Static analysis for Terraform, CloudFormation, Kubernetes, Helm and Dockerfile with 1000+ policies
- **[KubeLinter](https://github.com/stackrox/kube-linter)** · Static analysis for Kubernetes YAML and Helm charts against security and reliability best practices
- **[kubesec](https://github.com/controlplaneio/kubesec)** · Risk-scores Kubernetes manifests against a set of security best-practice rules, as CLI or admission controller
- **[KubeEye](https://github.com/kubesphere/kubeeye)** · KubeSphere cluster inspection tool detecting misconfigurations via OPA, PromQL and custom rules
- **[KICS](https://github.com/Checkmarx/kics)** · Checkmarx's IaC scanner covering Kubernetes manifests, Terraform, Helm and more
- **[Conftest](https://github.com/open-policy-agent/conftest)** · Tests structured config files, including Kubernetes YAML, against Rego policies outside the cluster
- **[kube-score](https://github.com/zegl/kube-score)** · Static analysis of Kubernetes object definitions with security and reliability recommendations
- **[kubeconform](https://github.com/yannh/kubeconform)** · Fast Kubernetes manifest schema validator supporting CRDs, useful as a pre-admission gate
- **[Popeye](https://github.com/derailed/popeye)** · Cluster sanitizer that scans live Kubernetes resources for misconfigurations and best-practice violations
- **[trivy-operator](https://github.com/aquasecurity/trivy-operator)** · Kubernetes operator that continuously runs Trivy scans and exposes results as CRDs
- **[Grype](https://github.com/anchore/grype)** · Vulnerability scanner for container images, filesystems and SBOMs
- **[cnspec](https://github.com/mondoohq/cnspec)** · Mondoo's policy-as-code scanner for cloud-native security posture, supports `cnspec scan k8s`
- **[Kubernetes Compliance mod (Steampipe/Powerpipe)](https://github.com/turbot/steampipe-mod-kubernetes-compliance)** 🌿 · Runs NSA/CISA hardening benchmarks across clusters via SQL-queryable Steampipe
- **[psachecker](https://github.com/stlaz/psachecker)** 🌿 · Determines the most restrictive Pod Security Standard level a workload can run under

<a id="image-supply-chain"></a>
## 📦 Image & Supply Chain Security

- **[Cosign](https://github.com/sigstore/cosign)** · Sigstore's tool for signing and verifying OCI containers and other artifacts, keyless or key-based
- **[Syft](https://github.com/anchore/syft)** · Anchore's SBOM generator for container images and filesystems in SPDX or CycloneDX, pairs with Grype
- **[Ratify](https://github.com/notaryproject/ratify)** · Admission-time verification engine for artifact signatures, SBOMs and attestations
- **[Connaisseur](https://github.com/sse-secure-systems/connaisseur)** 🌿 · Admission controller that verifies image signatures via Notary, Sigstore/Cosign or Notation before deployment
- **[Notation](https://github.com/notaryproject/notation)** 🌿 · CLI for signing and verifying OCI artifacts under the Notary Project
- **[Copacetic](https://github.com/project-copacetic/copacetic)** · CLI that patches known OS-package vulnerabilities directly in an image without a full rebuild
- **[in-toto](https://github.com/in-toto/in-toto)** · Framework for cryptographically attesting to and verifying each step of a software supply chain
- **[SLSA](https://github.com/slsa-framework/slsa)** · Specification of graduated supply-chain integrity levels, relevant to build provenance for Kubernetes workloads
- **[Zarf](https://github.com/zarf-dev/zarf)** · Declarative packaging tool for deploying software, including security tooling, into air-gapped clusters
- **[KBOM](https://github.com/rad-security/kbom)** 🌿 · Generates a Kubernetes Bill of Materials, a cluster inventory in JSON, YAML or CycloneDX

<a id="network-security"></a>
## 🌐 Network Security

- **[Cilium](https://github.com/cilium/cilium)** · eBPF-based networking, observability and security dataplane with L3-L7 identity-aware policy
- **[Calico](https://github.com/projectcalico/calico)** · Widely adopted container networking and security solution with multiple dataplanes and WireGuard encryption
- **[Antrea](https://github.com/antrea-io/antrea)** · CNCF graduated Open vSwitch-based CNI providing Kubernetes networking and NetworkPolicy enforcement
- **[BunkerWeb](https://github.com/bunkerity/bunkerweb)** · Open source WAF on NGINX/ModSecurity that also runs as a Kubernetes ingress controller with security-first defaults
- **[Network Policy API](https://github.com/kubernetes-sigs/network-policy-api)** 🌿 · Official SIG Network project extending NetworkPolicy beyond the built-in v1 resource
- **[SPIFFE/SPIRE](https://github.com/spiffe/spire)** · Toolchain issuing cryptographic workload identities for zero-trust service-to-service auth in Kubernetes
- **[cert-manager](https://github.com/cert-manager/cert-manager)** · Automates issuance and renewal of TLS certificates for workloads and the control plane
- **[Cyclonus](https://github.com/mattfenwick/cyclonus)** 🌿 · Tooling for testing and measuring the coverage of Kubernetes NetworkPolicy implementations
- **[ebfw](https://github.com/dvrkn/ebfw)** 🌿 · eBPF-based egress firewall giving pod-level traffic visibility and enforcement without sidecars
- **[fqdn-controller](https://github.com/konsole-is/fqdn-controller)** 🌿 · Lightweight operator managing FQDN-based egress NetworkPolicies for domain-name filtering
- **[netpol-analyzer](https://github.com/np-guard/netpol-analyzer)** 🌿 · Go library and CLI for analyzing and diffing NetworkPolicy connectivity configurations
- **[Otterize intents-operator](https://github.com/otterize/intents-operator)** 🌿 · Auto-generates NetworkPolicy, Kafka ACLs and IAM policies from declarative access intents
- **[Netchecks](https://github.com/hardbyte/netchecks)** 🌿 · Operator and CLI for asserting network conditions (DNS, HTTP, TCP, Postgres) behave as expected
- **[ZeroLog Proxy Converter](https://github.com/ZerologCH/proxy-converter)** 🌿 · Local-first Rust/WebAssembly CLI and web tool converting Kubernetes Ingress NGINX configs to Gateway API with fail-loud security-loss diagnostics

<a id="secrets-management"></a>
## 🔐 Secrets Management

- **[External Secrets Operator](https://github.com/external-secrets/external-secrets)** · Syncs secrets from AWS, GCP, Azure, Vault and others into native Kubernetes Secrets
- **[Sealed Secrets](https://github.com/bitnami/sealed-secrets)** · Encrypts Secrets into a SealedSecret CRD safe to store in git, only the in-cluster controller can decrypt
- **[HashiCorp Vault](https://github.com/hashicorp/vault)** · Secure secret storage, dynamic secret generation and encryption-as-a-service
- **[Secrets Store CSI Driver](https://github.com/kubernetes-sigs/secrets-store-csi-driver)** · Official SIG driver that mounts secrets from external vaults into pods as CSI volumes
- **[SOPS](https://github.com/getsops/sops)** · CNCF sandbox tool for encrypting YAML/JSON/env files with AWS KMS, GCP KMS, Azure Key Vault, age or PGP
- **[akv2k8s](https://github.com/SparebankenVest/azure-key-vault-to-kubernetes)** 🌿 · Injects and syncs Azure Key Vault secrets, keys and certificates into Kubernetes without exposing native Secrets

<a id="rbac-tooling"></a>
## 🔑 RBAC Tooling

- **[rbac-tool](https://github.com/alcideio/rbac-tool)** · Visualizes, queries and generates least-privilege RBAC policies, includes who-can and audit-log generation
- **[KubiScan](https://github.com/cyberark/KubiScan)** · CyberArk tool that scans a cluster's RBAC for risky roles, bindings, service accounts and tokens
- **[rakkess](https://github.com/corneliusweig/rakkess)** · kubectl plugin showing an access-rights matrix across all resources for the current or another user
- **[kubectl-who-can](https://github.com/aquasecurity/kubectl-who-can)** · kubectl plugin showing which subjects can perform a given action on a resource
- **[audit2rbac](https://github.com/liggitt/audit2rbac)** · Generates least-privilege RBAC role and binding objects from a Kubernetes audit log
- **[Krane](https://github.com/appvia/krane)** · Static analysis and visualization tool that flags risky RBAC configurations
- **[rback](https://github.com/team-soteria/rback)** 🌿 · Generates visual graphs of RBAC bindings to spot excessive permissions
- **[Paralus](https://github.com/paralus/paralus)** · All-in-one Kubernetes access manager with user-level credentials, RBAC, SSO and audit logs
- **[RBAC Lookup](https://github.com/FairwindsOps/rbac-lookup)** · CLI that finds every role or clusterrole bound to a given user, service account or group
- **[audicia](https://github.com/felixnotka/audicia)** 🌿 · Operator that watches audit logs and continuously generates least-privilege RBAC policies
- **[kubesplaining](https://github.com/0hardik1/kubesplaining)** 🌿 · RBAC and privilege-escalation path analysis that builds multi-hop attack chains with remediation

<a id="pentest-attack-simulation"></a>
## 🗡️ Pentest & Attack Simulation

- **[Peirates](https://github.com/inguardians/peirates)** · Kubernetes penetration testing tool for privilege escalation and lateral movement inside a cluster
- **[kdigger](https://github.com/quarkslab/kdigger)** 🌿 · Context-discovery toolkit with recon plugins run from inside a pod during a pentest
- **[Kubetap](https://github.com/soluble-ai/kubetap)** · kubectl plugin that deploys intercepting proxies in front of Services for traffic inspection
- **[KubeHound](https://github.com/DataDog/KubeHound)** · Datadog's tool for building and querying Kubernetes attack graphs to find privilege-escalation paths
- **[managed-kubernetes-auditing-toolkit](https://github.com/DataDog/managed-kubernetes-auditing-toolkit)** 🌿 · All-in-one toolkit for auditing security issues specific to EKS, GKE and AKS
- **[K8s-container_escape_audit](https://github.com/liamromanis101/K8s-container_escape_audit)** 🌿 · Runs 53 checks plus a CVE engine to find container escape vectors from inside a pod
- **[BOtB (Break out the Box)](https://github.com/brompwnie/botb)** · Container analysis and exploitation tool for breaking out of containers during assessments
- **[CDK](https://github.com/cdk-team/CDK)** · Zero-dependency toolkit for security testing of Docker, containerd and Kubernetes environments

<a id="hardening-compliance"></a>
## 🧱 Hardening & Compliance

- **[CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)** · Community-consensus secure configuration guidelines for vanilla Kubernetes, EKS, AKS, GKE and OpenShift
- **[Kubernetes Security Concepts (official docs)](https://kubernetes.io/docs/concepts/security/)** · Official documentation hub for control plane protection, Pod Security Standards, RBAC and auditing
- **[Kubernetes Security Checklist (official)](https://kubernetes.io/docs/concepts/security/security-checklist/)** · Official checklist covering auth, secrets, network policies, RBAC and workload hardening
- **[NSA/CISA Kubernetes Hardening Guidance](https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-257a)** · Joint advisory (AA22-257A) with detailed cluster hardening recommendations
- **[Zephyrus](https://github.com/DenizParlak/Zephyrus)** 🌿 · Auditing and hardening script for Kubernetes clusters
- **[kubernetes-security-checklist](https://github.com/Vinum-Security/kubernetes-security-checklist)** 🌿 · Community checklist covering authentication, authorization, networking and workloads

<a id="learning-training-community"></a>
## 📚 Learning, Training & Community

- **[Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat)** · Intentionally vulnerable Kubernetes cluster with 22 scenarios for hands-on security training
- **[CNCF Curriculum](https://github.com/cncf/curriculum)** · Official open source exam curricula for CKA, CKAD and CKS
- **[Certified Kubernetes Security Specialist Study Guide](https://github.com/stackrox/Kubernetes_Security_Specialist_Study_Guide)** 🌿 · StackRox's community study guide covering every CKS domain with hands-on exercises
- **[kubernetes-security.info](https://kubernetes-security.info/)** · Companion resource hub for the O'Reilly Kubernetes Security book, organized by hardening topic
- **[OWASP Kubernetes Top 10](https://owasp.org/www-project-kubernetes-top-ten/)** 🌿 · OWASP's ranked list of the ten most critical Kubernetes security risks with mitigations
- **[Threat Matrix for Kubernetes](https://microsoft.github.io/Threat-Matrix-for-Kubernetes/)** 🌿 · Microsoft's MITRE ATT&CK-style matrix of Kubernetes attack tactics and mitigations
- **[badPods](https://github.com/BishopFox/badPods)** · Collection of pod manifests demonstrating privileged and misconfigured pods for privilege-escalation training

<a id="books"></a>
## 📖 Books

- **[Kubernetes Security](https://www.oreilly.com/library/view/kubernetes-security/9781492039075/)** · O'Reilly book by Liz Rice and Michael Hausenblas on securing Kubernetes clusters end to end
- **[Hacking Kubernetes](https://www.oreilly.com/library/view/hacking-kubernetes/9781492081722/)** · O'Reilly book by Andrew Martin and Michael Hausenblas taking a threat-based approach to K8s security
- **[Kubernetes Security and Observability](https://www.oreilly.com/library/view/kubernetes-security-and/9781098107093/)** · O'Reilly book by Brendan Creane and Amit Gupta on security and observability for cloud native apps

---

*Last audited 2026-07-22 · 102 items · [Submit an entry](contributing.md)*
