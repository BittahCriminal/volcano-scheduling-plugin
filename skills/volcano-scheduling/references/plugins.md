# Volcano Scheduler — Plugins

Source: [volcano.sh scheduler plugins, v1.7.0](https://volcano.sh/docs/v1.7.0/Scheduler/Plugins),
plus [network-topology-aware](https://volcano.sh/docs/keyfeatures/networktopologyaware/) and
[resource-strategy-fit](https://volcano.sh/docs/v1.15.0/UserGuide/user_guide_how_to_use_resource_strategy_fit_plugin)
user guides. Last verified: 2026-08-11.

Plugins implement the actual scheduling logic that actions (see `actions.md`)
call into. Configured per-tier in the `volcano-scheduler-configmap` (see
`installation.md`). `capacity`/`proportion` and GPU/device-sharing plugins
are large enough to have their own reference files — `queue-management.md`
and `gpu-and-devices.md`.

## Gang

**Core "all or nothing" algorithm.** Observes whether the scheduled pod
count for a Job has met its minimum run count (`minMember`/`minAvailable`).
Only when the minimum is satisfied does the scheduling action execute for
*all* pods under the job; otherwise none of them are scheduled.

**Use for**: any multi-process/multi-container job where partial scheduling
wastes resources or deadlocks — AI pipelines (ingestion, analysis, splitting,
training, serving, logging all needing to run together), MPI-style
master/slave computation. Under resource pressure, Gang meaningfully
improves effective cluster utilization versus arbitrary/partial scheduling.

## Binpack

**Goal**: pack as many pods as possible onto existing nodes rather than
spreading them onto blank nodes. Scores candidate nodes by resource
utilization (weighted per-resource-type, admin-configurable) — higher
utilization scores higher.

**Use for**: small jobs you want packed tightly — single big-data queries,
e-commerce order-generation bursts, single AI inference jobs, high-concurrency
web services. Reduces fragmentation and keeps idle nodes fully free for
larger pods that need contiguous capacity — this is what makes cluster
autoscaler scale-down effective.

## Priority

Implements job/task sorting and `PreemptableFn` (which jobs/tasks are
"sacrificial" under pressure). Jobs sort by `priorityClassName`; tasks sort
by `priorityClassName`, then `createTime`, then `id`.

**Use for**: preventing the default-scheduler failure mode where a job with
more pods simply grabs a disproportionate share of cluster resources.
Financial, IoT-monitoring, or other real-time-sensitive workloads can be
guaranteed scheduling priority via `priorityClassName`.

## DRF (Dominant Resource Fairness)

Scheduling by each job's **dominant resource** — the resource type
representing the largest share of that job's total request. DRF prioritizes
scheduling the job whose dominant resource share is currently smallest.

**Effect**: prevents one resource-heavy ("fat") business from starving many
small jobs, and keeps multiple resource types (CPU-heavy vs GPU-heavy vs
memory-heavy jobs) fairly represented.

**Use for**: batch small-job scenarios — single AI training runs, single
big-data computations/queries — where throughput fairness across many small
jobs matters more than raw priority.

## Proportion

Legacy queue-quota plugin (see `capacity` plugin in `queue-management.md`
for the modern default as of v1.10.0). Allocates cluster resources by
queue **weight** as a proportion of the total — e.g. team A 40%, team B 30%,
team C 30% — with queueing once a team exceeds its share.

**Use for**: straightforward department/team resource splits on a shared
cluster where a soft, weight-based split (rather than explicit
per-resource-dimension quotas) is good enough. **Cannot** be combined with
the `capacity` plugin.

## Task-topology

Computes task/node scheduling priority from affinity/anti-affinity rules
**between tasks within the same job**.

- **Affinity** — colocate related tasks (e.g. TensorFlow `ps` and `worker`)
  on the same node to cut inter-task network latency and boost distributed
  training throughput. Also relevant to HPC/MPI tasks needing high-speed,
  low-latency IO between tightly-coupled processes.
- **Anti-affinity** — spread related tasks apart (e.g. `ps`-to-`ps`
  anti-affinity, or primary/backup replicas in an e-commerce service) for
  disaster tolerance — ensuring a standby survives if the node running the
  primary fails.

Note: for cross-*node* (rather than cross-*task*) network-topology-aware
placement at rack/switch scale, use the **network-topology-aware** plugin
below instead (or in combination).

## Predicates

Filters/pre-selects nodes, notably via `PredicateGPU` for GPU-aware
filtering with pod + nodeInfo as inputs.

**Use for**: AI scenarios needing fast pre-filtering to GPU-capable nodes
before scoring. See `gpu-and-devices.md` for the full GPU scheduling picture
(this plugin historically also carried the `predicate.GPUSharingEnable`
argument pre-v1.8.2 — deviceshare has since taken over that role).

## Nodeorder

Scores candidate nodes across multiple simulated-assignment dimensions —
`Affinity`, `reqResource`, `LeastReqResource`, `MostResource`,
`balanceReqResource` — combinable per admin configuration.

**Use for**: fine-tuning *how* nodes get scored once Predicates has filtered
candidates; typically paired with Binpack/DRF/Proportion/Capacity rather
than used alone.

## SLA

Lets you set Service Level Agreement-style constraints per job or
cluster-wide, most notably longest-pending-time, to prevent starvation.

**Use for**: real-time-sensitive clusters (set `JobWaitingTime` low so jobs
don't sit Pending long) vs. bulk/batch-computing clusters (set
`JobWaitingTime` higher, tolerating longer queue waits for better overall
packing). Tune the actual parameter values against your workload's real
performance data — there's no universal default.

## TDM (Time Division Multiplexing)

For co-located environments where some nodes participate in *both* a
Kubernetes cluster and a YARN cluster and need to time-share. TDM marks
these as `revocable nodes`, dispatches `preemptable task`s onto them during
each node's revocable time window, and evicts those tasks once the window
ends (so YARN/other-cluster workloads can reclaim the node on schedule).

**Use for**: ToB/cloud-vendor scenarios where merchants run mixed
orchestration frameworks (Kubernetes + YARN) on shared underlying nodes and
you want to raise the time-sharing efficiency of those nodes.

## Numa-aware

Addresses two gaps the kubelet-level CPU Manager / Topology Manager can't
solve alone: (1) the *scheduler* isn't topology-aware, so a pod can be bound
to a node and only then fail due to the node's own Topology Manager
constraints — unacceptable for gang-scheduled distributed training where one
failed worker/ps fails the whole job; (2) kubelet-level managers are
node-local, so they can't pick the *best* node cluster-wide for NUMA
topology. The Numa-aware plugin supports CPU-resource topology scheduling
and pod-level topology policies to close both gaps.

**Use for**: CPU-parameter- and scheduling-latency-sensitive workloads —
scientific computing, video decoding, animation rendering, big-data offline
processing.

## Network-topology-aware

Schedules communication-intensive distributed-training tasks to minimize
cross-switch hops using the **HyperNode** CRD (a tree of network
performance domains). Full detail — including the `networkTopology`
hard/soft job field, HyperNode CRD fields, and auto-discovery — is in
`network-topology.md`, since it's substantial enough to warrant its own
reference. Config snippet:

```yaml
- name: network-topology-aware
  # arguments:
  #   weight: 10   # optional scoring weight, default 1
```

Commonly paired with `binpack` for compact placement inside the chosen
HyperNode.

## Resource-strategy-fit

Per-resource-type scoring strategy: `LeastAllocated` (prefer nodes with more
free capacity — general load-balancing) or `MostAllocated` (prefer nodes
already more utilized — good for consolidating GPU workloads onto fewer
nodes to free others entirely). Configurable globally per resource type
*and* per-pod via annotations (`volcano.sh/resource-strategy-scoring-type`,
`volcano.sh/resource-strategy-weight`).

```yaml
- name: resource-strategy-fit
  arguments:
    resourceStrategyFitWeight: 10
    resources:
      cpu:
        type: "LeastAllocated"
        weight: 1
      memory:
        type: "LeastAllocated"
        weight: 1
      nvidia.com/gpu:
        type: "MostAllocated"
        weight: 2
```

**Use for**: mixed-resource clusters where you want general workloads
spread out (`LeastAllocated` for cpu/memory) but GPU workloads consolidated
(`MostAllocated` for `nvidia.com/gpu`) to keep whole GPU nodes free for
larger jobs or to enable node-level scale-down.

Debugging: `kubectl logs -n volcano-system deployment/volcano-scheduler |
grep "resource-strategy-fit"` should show plugin init with your configured
arguments; if scoring looks wrong, verify resource names are exact and
case-sensitive.

## Plugin compatibility notes

- `capacity` and `proportion` are **mutually exclusive** (queue quota
  plugins) — see `queue-management.md`.
- `enqueue` action can conflict with `preempt`/`reclaim` actions if enqueue
  blocks Pending-pod creation for a job those actions would otherwise act
  on — see `actions.md`.
- Plugins are grouped into **tiers** in the scheduler config; a task is
  scheduled by the first tier whose combined plugins fully satisfy it,
  falling through to the next tier otherwise. Put strict/cheap filters
  (priority, gang, conformance) in an early tier and scoring/heavier plugins
  (drf, predicates, capacity/proportion, nodeorder, binpack) in a later
  tier — matches every official example in `installation.md` and
  `queue-management.md`.
