# Installing Volcano & Scheduler Configuration

Sources: [Installation guide](https://volcano.sh/docs/gettingstarted/installation/),
[Capacity Plugin User Guide](https://volcano.sh/docs/userguide/user_guide_how_to_use_capacity_plugin/),
[Unified Scheduling / DRA key feature](https://volcano.sh/docs/keyfeatures/unifiedscheduling/).
Last verified: 2026-08-11.

## Prerequisites

Kubernetes 1.12 or later, with CRD (CustomResourceDefinition) support
enabled (default on any modern cluster).

## Install method 1 — plain YAML

```bash
kubectl apply -f https://raw.githubusercontent.com/volcano-sh/volcano/master/installer/volcano-development.yaml
```

Pin to a specific released version by swapping `master` for a tag/branch in
the URL, e.g. `.../v1.9.0/installer/volcano-development.yaml`.

## Install method 2 — from source (x86_64 only)

```bash
git clone https://github.com/volcano-sh/volcano.git
cd volcano
./hack/local-up-volcano.sh
```

Useful for local dev/test builds; not the recommended path for production
clusters.

## Install method 3 — Helm (recommended for production)

```bash
helm repo add volcano-sh https://volcano-sh.github.io/helm-charts
helm repo update
helm install volcano volcano-sh/volcano -n volcano-system --create-namespace
```

Helm lets you pass `--set` overrides for feature gates and other install
options — see the DRA example below.

## What gets deployed

In the `volcano-system` namespace: Deployments `volcano-admission`,
`volcano-controllers`, `volcano-scheduler`; a completed
`volcano-admission-init` Job (TLS cert generation for the admission
webhook); the `volcano-admission-service` Service; and the
`volcano-scheduler-configmap` ConfigMap.

## Scheduler configuration — `volcano-scheduler-configmap`

All scheduler behavior (which actions run, which plugins are active, how
they're tiered) is controlled by editing this ConfigMap — not by scheduler
CLI flags or a Helm value per plugin.

```bash
kubectl edit cm -n volcano-system volcano-scheduler-configmap
```

Structure:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: volcano-scheduler-configmap
  namespace: volcano-system
data:
  volcano-scheduler.conf: |
    actions: "enqueue, allocate, backfill, reclaim"
    tiers:
    - plugins:
      - name: priority
      - name: gang
        enablePreemptable: false
      - name: conformance
    - plugins:
      - name: drf
        enablePreemptable: false
      - name: predicates
      - name: capacity
      - name: nodeorder
      - name: binpack
```

- **`actions`** — ordered, comma-separated list from `actions.md`
  (`enqueue`, `allocate`, `backfill`, `preempt`, `reclaim`). Order matters:
  it's the pipeline sequence for each scheduling cycle.
- **`tiers`** — an ordered list of plugin groups. For each task, the
  scheduler tries tier 1's plugins first; if that tier's plugins fully
  satisfy scheduling, it stops there. Otherwise it falls through to the
  next tier. Put strict, cheap plugins (priority/gang/conformance) in tier 1
  and heavier scoring/quota plugins (drf/predicates/capacity or
  proportion/nodeorder/binpack/deviceshare/network-topology-aware) in a
  later tier — this is the pattern in every official example.
- Restart is not required for most ConfigMap edits — the scheduler
  hot-reloads config on a watch, but always verify with
  `kubectl logs -n volcano-system deployment/volcano-scheduler` after
  editing that the new config was picked up without errors.

## Dynamic Resource Allocation (DRA) feature gate

Part of "Unified Scheduling" — lets Volcano schedule against the newer K8s
DRA resource model (for exotic/shared devices) in addition to classic
extended resources. Requires three coordinated changes:

1. **containerd** — enable CDI support in `/etc/containerd/config.toml`:

   ```toml
   [plugins."io.containerd.cri.v1.runtime"]
     enable_cdi = true
   ```

2. **kube-apiserver** — enable the DRA API:

   ```
   --runtime-config=resource.k8s.io/v1beta1=true
   ```

3. **Volcano Helm install/upgrade** — enable the matching feature gate:

   ```bash
   helm install volcano volcano-sh/volcano -n volcano-system --create-namespace \
     --set custom.scheduler_feature_gates="DynamicResourceAllocation=true"
   ```

All three must be applied together — DRA scheduling will not work correctly
with only a subset enabled.

## Upgrade notes

- If upgrading from a pre-v1.10.0 install that used the `proportion`
  plugin: v1.10.0+ defaults to `capacity`. Either explicitly keep
  `proportion` in your tiers config, or migrate to `capacity` and set
  `deserved` per queue (see `queue-management.md`) — don't assume the
  upgrade preserves your old quota behavior automatically.
- If upgrading GPU-sharing workloads off the deprecated
  `volcano.sh/gpu-memory` mechanism, see `gpu-and-devices.md` for the vGPU
  migration path.
