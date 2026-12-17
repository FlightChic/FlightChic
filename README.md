<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/timeline-dark.svg" />
  <img src="./assets/timeline-light.svg" alt="NoraTiaramina Ayeni-Oke: career timeline" width="100%" />
</picture>

## The story so far

I've spent the last seven years moving security left and embedding it into cloud infrastructure from day one. Early on, I designed PCI-compliant AWS environments and identity governance for financial services; that taught me how to translate regulatory requirements into architecture. At Experian, I led a team of **5** engineers building defense-in-depth networks. Then at Petco, I owned the entire transformation—moving **15,000+** customer service agents to a cloud contact center on Amazon Connect, securing payment flows end-to-end, and hitting **99.97%** uptime.

Now I focus on scale and automation. At Vizio, I raised the cloud secure score from **30%** to **60%** in five months by implementing CSPM across three clouds. At HPE, I'm designing multi-cloud security architectures, hardening Kubernetes clusters, and building DevSecOps pipelines where **100%** of deployments pass a security gate.

## Milestone work

| Initiative | Scope | Outcome |
|---|---|---|
| AWS Production Security at HPE | Multi-AZ EKS, DevSecOps pipelines, 3x traffic growth | Incident response time fell **45%**; deployment cycles **85%** shorter; **100%** of deployments pass security gate |
| Cloud Secure Score at Vizio | CSPM across AWS, Azure, GCP; policy-as-code controls | Score rose from **30%** to **60%** in 5 months; custom detection rules for threat monitoring |
| Petco Amazon Connect Platform | Omnichannel contact center for **15,000+** agents | **99.97%** uptime; PCI-DSS compliant payment flows; P1 resolution time dropped **60%** |
| AWS Security Architecture at Makoni | Fortune 500 clients; NIST, PCI, FedRAMP, SOC 2 | Designed baselines, access controls, and compliance frameworks; led incident investigations and threat modeling |
| Multi-Account AWS at Experian | Team of **5** engineers; defense-in-depth VPCs | Hardened **200+** servers to CIS Benchmarks; automated provisioning and configuration with Ansible |

<details><summary>Behind AWS Production Security at HPE</summary>

I secured AWS production environments using IAM governance, GuardDuty threat detection, Security Hub monitoring, and automated remediation workflows. Incident response time fell **45%** because we had centralized observability and fast feedback loops.

I automated secure infrastructure provisioning with Terraform, Ansible, Python, PowerShell, and cloud-native APIs.

I built DevSecOps CI/CD pipelines with SonarQube, Trivy, and automated policy validation, so that **100%** of deployments pass a security gate before they reach production. I designed and hardened multi-AZ EKS clusters with Kubernetes security policies, network segmentation, secrets management, and container vulnerability scanning.

I set up cloud security guardrails using organizational policies, landing-zone controls, preventive and detective controls, and automated compliance enforcement.

</details>

## Credentials

- **B.S. Information Technology**, University of the People – Delaware
- **B.S. International Business-Law**, Southern Methodist University – Texas

## What's next

[LinkedIn](https://www.linkedin.com/in/nta-o/) · [GitHub](https://github.com/FlightChic)

## Projects

- [pipeline-guard](https://github.com/FlightChic/pipeline-guard) — A reusable GitHub Action plus CLI that gates PRs on container-image vulnerabilities and IaC misconfigurations, with a risk score, annotated PR comments, and…
- [leastpriv](https://github.com/FlightChic/leastpriv) — A Go tool that generates minimal AWS IAM policies from CloudTrail activity and proves each result is never broader than the original grant.
- [admitly](https://github.com/FlightChic/admitly) — A Kubernetes validating and mutating admission webhook with CEL policies, Audit and Enforce modes, securityContext defaulting and cosign-style signature checks.
- [netreach](https://github.com/FlightChic/netreach) — A Go network reachability analyser for AWS-style VPC snapshots that uses interval arithmetic over CIDR and port ranges to explain exactly why traffic is…
- [blastgraph](https://github.com/FlightChic/blastgraph) — Cloud IAM analysis that builds a privilege graph and finds multi-hop escalation paths to crown-jewel resources, instead of listing over-permissive policies one…
- [keylineage](https://github.com/FlightChic/keylineage) — A Python tool for cloud incident responders to trace leaked AWS credentials through CloudTrail, assess their impact and identify remaining persistence.
- [provenance-gate](https://github.com/FlightChic/provenance-gate) — A SLSA provenance verifier that checks attestations against policy, then rebuilds the artifact and diffs it to prove the binary came from the reviewed source.
- [plait](https://github.com/FlightChic/plait) — A compact declarative infrastructure-as-code engine in Go with an HCL-subset parser, dependency DAG, plan and apply, state locking, crash-safe recovery and…
- [controlmap](https://github.com/FlightChic/controlmap) — SOC 2 evidence automation that collects exports from GitHub, AWS, identity and HR systems, evaluates YAML controls, maps them to criteria and builds a hashed…
- [driftlens](https://github.com/FlightChic/driftlens) — Go library and CLI that classifies drift between Git desired state and live Kubernetes objects, separating pending Git changes from manual edits, hot-patches…
