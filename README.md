# Kubernetes & Kyverno Workload Hardening (Starter)

A standalone Kubernetes security starter bundle containing intentionally flawed baseline manifests and a noisy Kyverno `ValidatingPolicy` rollout for a **Keep / Tighten / Reject** hardening exercise.

## Overview

This bundle represents the **unhardened starting state** before triage, CEL policy reconstruction, and manifest remediation:

* **`workload-policy.yaml`** — A baseline `ValidatingPolicy` (`policies.kyverno.io/v1`) set straight to `Deny` with unsafe CEL label indexing, no `auditAnnotations`, and no dynamic `messageExpression`.
* **`workloads.yaml`** — Three candidate Deployments with deliberate security flaws:
  * **`node-inspector` (Reject candidate):** Requests `hostNetwork: true`, `hostPID: true`, and `privileged: true`.
  * **`edge-worker` (Tighten candidate):** Missing the `environment` label, runs as root, omits capability drops and `allowPrivilegeEscalation: false`, and uses a writable root filesystem.
  * **`net-probe` (Ambiguous / Exception candidate):** Requests `NET_RAW` capability with `runAsNonRoot: false` and omits the `environment` label.
* **`policy-exception.yaml`** — An overly broad `PolicyException` draft using wildcard rule matching (`*`) and targeting all Deployments in `lab-workloads` without ownership or justification metadata.

## Folder Structure

```text
.
├── README.md                # Starter bundle overview and structure
├── namespace.yaml           # Target lab namespace (lab-workloads)
├── workload-policy.yaml     # Flawed baseline ValidatingPolicy
├── workloads.yaml           # Permissive baseline Deployments (node-inspector, edge-worker, net-probe)
└── policy-exception.yaml    # Overly broad PolicyException draft
```

## Prerequisites

* Local Kubernetes cluster (`kind`, `k3d`, or similar)
* `kubectl`
* Kyverno installed with `policies.kyverno.io/v1` (`ValidatingPolicy`) and `PolicyException` support enabled