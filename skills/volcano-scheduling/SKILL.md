---
name: volcano-scheduling
description: "Use for Volcano batch-scheduling work on Kubernetes clusters — designing or debugging Queues, PodGroups, and VolcanoJob (vcjob) CRDs, choosing scheduler actions/plugins (gang, binpack, proportion, capacity, DRF, preemption/reclaim, priority, task-topology, SLA, NUMA, deviceshare, network-topology-aware), configuring GPU/vGPU/MIG sharing, setting up HyperNode network-topology-aware scheduling, or installing/upgrading Volcano. Runs fully offline from bundled references; only touches volcano.sh when the user explicitly asks to refresh references."
metadata:
  author: L. Richard
  version: "0.1.0"
---

# Volcano Scheduling

Volcano is the CNCF batch-scheduling system that extends the Kubernetes
scheduler for AI/ML, big-data, and HPC workloads — gang scheduling, queue
quotas, GPU sharing, and network-topology-aware placement that the default
kube-scheduler doesn't do.

## Offline-first rule

**Do not fetch volcano.sh (or any other URL) while doing normal work with
this skill.** Everything needed for day-to-day design, review, and debugging
is in `references/` and `assets/` in this skill directory — read those files
instead. Only fetch from the network when the user explicitly says to
update/refresh the Volcano references (e.g. "update the volcano skill
references", "refresh volcano docs"). In that case follow
`references/SOURCES.md` — it maps every reference file to its source URL and
the date it was last verified.

## Reference map — read only what you need

| File | Read when the task involves |
|---|---|
| `references/architecture.md` | Understanding the four Volcano components (scheduler, controllermanager, admission, vcctl) or explaining Volcano at a system level |
| `references/crds.md` | Writing/reviewing a `Queue`, `PodGroup`, or `VolcanoJob` (vcjob) manifest — full field reference with examples |
| `references/actions.md` | Choosing or debugging scheduler **actions**: enqueue, allocate, backfill, preempt, reclaim |
| `references/plugins.md` | Choosing or debugging scheduler **plugins**: gang, binpack, priority, DRF, proportion, task-topology, predicates, nodeorder, SLA, TDM, NUMA-aware, resource-strategy-fit |
| `references/queue-management.md` | Multi-tenant queue quotas, `capacity` vs `proportion` plugin, hierarchical (parent/child) queues, resource borrowing/reclaim |
| `references/gpu-and-devices.md` | GPU sharing, vGPU (HAMi-core / dynamic MIG), the volcano device plugin, `deviceshare` plugin |
| `references/network-topology.md` | HyperNode CRD, network-topology-aware scheduling for distributed training (`networkTopology` field, hard/soft mode) |
| `references/installation.md` | Installing/upgrading Volcano (Helm or YAML) and the scheduler ConfigMap format (`actions` + `tiers` structure) |
| `assets/job-templates.yaml` | Need a starting-point manifest: VolcanoJob (single-task, TF ps/worker, MPI-style), Queue (flat and hierarchical), PodGroup, and scheduler-configmap snippets per plugin combo |
| `references/SOURCES.md` | Only when explicitly asked to refresh references — maps each file above to its source URL and last-verified date |

## Quick triage

1. **"Why isn't my job scheduling?"** → check `references/crds.md` for
   `minAvailable`/`minMember` and queue state (must be `Open`), then
   `references/actions.md` for `enqueue` (gang-gated Pending→Inqueue
   transition) and `references/plugins.md` for `gang`/`predicates`.
2. **"How do I give team A 40% of the cluster?"** → `references/queue-management.md`
   (proportion plugin + `weight`, or capacity plugin + `deserved`).
3. **"Jobs from team A should be able to use team B's idle capacity but get it
   back when B needs it"** → `references/queue-management.md` (`reclaimable`,
   `guarantee`, `capacity` plugin + `reclaim` action).
4. **"I need all pods of a distributed training job to land together / not
   start until all can run"** → `gang` plugin + `enqueue`/`allocate` actions,
   `references/plugins.md` + `references/actions.md`.
5. **"Multiple pods are fighting for a GPU" / "I want to share one GPU across
   containers"** → `references/gpu-and-devices.md`.
6. **"Distributed training is slow because workers land far apart in the
   network"** → `references/network-topology.md` (HyperNode + `networkTopology`
   field).
7. **"How do I install/upgrade Volcano or change scheduler behavior
   cluster-wide?"** → `references/installation.md` (Helm/YAML install, the
   `volcano-scheduler-configmap` `actions`/`tiers` structure).

## Working notes

- Volcano's four components: **scheduler** (actions + plugins decide
  placement), **controllermanager** (owns Queue/PodGroup/VolcanoJob CRD
  lifecycle), **admission** (CRD API validation webhook), **vcctl** (CLI).
  Full detail in `references/architecture.md`.
- A `VolcanoJob` auto-creates a matching `PodGroup` if none is specified.
  Gang semantics live on the PodGroup (`minMember`/`minResources`), even when
  authored via the Job's `minAvailable`.
- `capacity` and `proportion` are **mutually exclusive** queue-quota plugins —
  never enable both. As of Volcano v1.10.0, `capacity` is the default; if
  upgrading from `proportion`, queues need a `deserved` field or quota
  behavior breaks. See `references/queue-management.md`.
- The scheduler is configured by editing the `volcano-scheduler-configmap`
  ConfigMap in the `volcano-system` namespace — not by CLI flags. It has an
  `actions` string (ordered list) and a `tiers` list of plugin groups
  (evaluated tier-by-tier, first tier that fully schedules a task wins).
  Template snippets for common combinations are in `assets/job-templates.yaml`
  and `references/installation.md`.
- GPU sharing via `volcano.sh/gpu-memory` is deprecated since v1.9 in favor of
  vGPU (HAMi-core or dynamic MIG) — steer new work there; see
  `references/gpu-and-devices.md`.

## As an agent

When reviewing or authoring Volcano manifests or scheduler config:

1. Identify whether the ask is about the **workload** (VolcanoJob/PodGroup —
   gang semantics, task topology, retries) or the **cluster policy** (Queue —
   quotas, priority, preemption/reclaim) or the **scheduler config**
   (which actions/plugins are enabled, in what tiers).
2. Pull only the relevant reference file(s) from the map above — don't load
   everything for a narrow question.
3. Cross-check plugin/action compatibility notes before recommending a
   config change (e.g. capacity vs proportion conflict, enqueue vs
   preempt/reclaim conflict noted in `references/actions.md`).
4. When producing a manifest, start from the closest template in
   `assets/job-templates.yaml` and modify only what the user's scenario
   requires, rather than writing one from scratch.
5. If the user's question requires information not covered in the bundled
   references (a newer Volcano feature, a plugin not documented here), say so
   explicitly and offer to fetch and refresh the references — do not silently
   fall back to a live fetch.
