# Volcano — Overview & Architecture

Source: [volcano.sh introduction](https://volcano.sh/docs/home/introduction) and
[volcano.sh architecture](https://volcano.sh/en/docs/architecture/). Last verified: 2026-08-11.

## What Volcano is

Volcano is a cloud-native system for high-performance workloads, accepted by
the Cloud Native Computing Foundation (CNCF) as its first and only official
container **batch scheduling** project. It extends and enhances the
capabilities of the standard `kube-scheduler` rather than replacing
Kubernetes wholesale — Volcano CRDs and the Volcano scheduler run alongside
the default scheduler.

It supports mainstream computing frameworks non-intrusively: Spark,
TensorFlow, PyTorch, Flink, Argo, Ray, MindSpore, PaddlePaddle, OpenMPI,
Horovod, MXNet, Kubeflow, KubeGene, Cromwell.

## Why Volcano exists

Batch/HPC/AI scheduling on plain Kubernetes runs into problems the default
scheduler doesn't solve:

- Diverse scheduling algorithms (gang, binpack, fairness) aren't pluggable in
  kube-scheduler out of the box.
- Multi-tenant clusters need queue-level quota, borrowing, and preemption —
  not just per-pod priority.
- Distributed training/HPC frameworks need "all pods or none" (gang)
  semantics and network-topology-aware placement.
- Multi-architecture and heterogeneous-device (GPU/NPU) scheduling needs
  first-class resource models.

## Feature summary

- **Unified scheduling**: native K8s workloads plus full framework support
  (PyTorch/TensorFlow/Spark/Flink/Ray) via VolcanoJob; online (microservice)
  and offline (batch) workloads share a cluster with unified scheduling.
- **Rich scheduling policies**: Gang, Binpack, heterogeneous device
  scheduling (GPU CUDA/MIG, NPU), Proportion/Capacity queue scheduling,
  NodeGroup affinity, DRF (fair multi-dimensional resource sharing), SLA,
  Task-topology (communication-aware), NUMA-aware. Custom plugins/actions
  are supported for anything not built in.
- **Queue resource management**: multi-dimensional quota (CPU/memory/GPU),
  multi-level (hierarchical) queue structure with resource inheritance,
  cross-queue borrowing/reclaiming/preemption, multi-tenant isolation and
  priority control.
- **Multi-architecture compute**: x86, Arm, Kunpeng, Ascend, and GPU with
  multiple virtualization technologies (dynamic MIG hardware partitioning,
  vCUDA software virtualization, fine-grained per-instance memory/compute
  control, multi-container GPU sharing, unified GPU monitoring).
- **Network topology-aware scheduling**: schedules communication-intensive
  distributed training onto nodes that minimize cross-switch hops (see
  `network-topology.md`).
- **Online/offline colocation**: online (latency-sensitive) and offline
  (batch) workloads share nodes with QoS guarantees via dynamic resource
  overcommitment, CPU burst, and resource isolation.
- **Multi-cluster scheduling**: cross-cluster job scheduling for larger
  resource pools (see the separate `volcano-global` project).
- **Descheduling**: dynamic descheduling to rebalance load (separate
  `descheduler` project).
- **Observability**: logging, Prometheus metrics, and an optional dashboard.

## Architecture — four components

Volcano is designed for high-performance workloads on Kubernetes and follows
Kubernetes' own design and mechanisms. It consists of:

### Scheduler (`volcano-scheduler`)

Schedules jobs to the most suitable node based on **actions** and
**plugins** (see `actions.md` and `plugins.md`). This is what supplements
Kubernetes to support multiple scheduling algorithms for jobs — it is a
distinct scheduler (`schedulerName: volcano`) that plugs into the same
apiserver as `default-scheduler`.

### ControllerManager (CM) (`volcano-controllers`)

Manages the lifecycle of the Volcano Custom Resource Definitions. Internally
composed of the Queue CM, PodGroup CM, and VCJob CM — one controller per CRD
type.

### Admission (`volcano-admission`)

A validating/mutating webhook responsible for CRD API validation (e.g.
rejecting malformed Queue/PodGroup/VolcanoJob specs before they're
persisted).

### vcctl

The Volcano command-line client, used for operational tasks against the
cluster (job/queue inspection and management) beyond what `kubectl` alone
exposes for the CRDs.

## Deployed resources

A standard install creates, in the `volcano-system` namespace:

- Deployments: `volcano-admission` (webhook manager), `volcano-controllers`
  (controller manager), `volcano-scheduler`.
- A completed `volcano-admission-init` Job (generates TLS certs for the
  webhook).
- The `volcano-admission-service` Service.
- The `volcano-scheduler-configmap` ConfigMap (scheduler `actions`/`tiers`
  config — see `installation.md`).
