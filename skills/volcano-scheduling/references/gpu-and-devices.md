# GPU Sharing, vGPU, and Device Scheduling

Sources: [GPU sharing (deprecated) guide](https://volcano.sh/docs/v1.14.0/userguide/user_guide_how_to_use_gpu_sharing/),
[GPU virtualization / vGPU key feature](https://volcano.sh/docs/keyfeatures/gpuvirtualization/).
Last verified: 2026-08-11.

## Two generations of GPU sharing in Volcano

### Legacy GPU sharing (`volcano.sh/gpu-memory`, `volcano.sh/gpu-number`) — deprecated since v1.9

Volcano's original device-sharing mechanism let multiple containers share
one physical GPU by requesting **GPU memory** rather than whole GPUs, via
extended resources:

```yaml
resources:
  limits:
    volcano.sh/gpu-memory: 2000   # MiB
```

**This is deprecated as of v1.9.** The project recommends migrating to
[HAMi](https://github.com/Project-HAMi/HAMi) (a CNCF Sandbox project) for
vGPU-based sharing going forward — new clusters should not adopt the legacy
mechanism.

### Current: vGPU virtualization (HAMi-core and Dynamic MIG)

Two modes, selectable per-workload:

| Mode | Mechanism | Hardware requirement |
|---|---|---|
| **HAMi-core** | Software-level vCUDA slicing/interception | Any NVIDIA GPU |
| **Dynamic MIG** | Hardware-level Multi-Instance GPU partitioning | NVIDIA MIG-capable GPUs only (A100/H100-class) |

Both let a single physical GPU be split across multiple pods with per-pod
memory and (for HAMi-core) compute-percentage limits, unified through the
same resource names:

```yaml
resources:
  limits:
    volcano.sh/vgpu-memory: 3000   # MiB, new unified resource name
    volcano.sh/vgpu-number: 1
```

Legacy names (`volcano.sh/gpu-memory`, `volcano.sh/gpu-number`) still work
for backward compatibility but map onto the deprecated path.

**Forcing a specific mode** on a pod that would otherwise auto-select:

```yaml
metadata:
  annotations:
    volcano.sh/vgpu-mode: "mig"   # or "hami-core"
```

## `deviceshare` scheduler plugin

The plugin that makes vGPU/GPU-sharing decisions during scheduling — filters
nodes with sufficient shareable GPU capacity and scores them per its
`SchedulePolicy`.

```yaml
- name: deviceshare
  arguments:
    deviceshare.VGPUEnable: true
    deviceshare.SchedulePolicy: "binpack"   # or "spread"
```

- **`VGPUEnable: true`** — turn on vGPU-aware scheduling for this plugin
  instance.
- **`SchedulePolicy: binpack`** — pack vGPU workloads onto fewer physical
  GPUs (maximize per-GPU utilization, free whole GPUs for large/exclusive
  jobs). Pairs naturally with the `resource-strategy-fit` plugin's
  `MostAllocated` strategy for GPU resources (see `plugins.md`).
- **`SchedulePolicy: spread`** — spread vGPU workloads across more physical
  GPUs (lower per-GPU contention, better for latency-sensitive inference).

Historically (pre-v1.8.2) GPU-aware filtering lived in the `predicates`
plugin's `predicate.GPUSharingEnable` argument; that responsibility has
moved to `deviceshare`.

## Design guidance

- Prefer **vGPU (HAMi-core or Dynamic MIG)** over legacy `gpu-memory`
  sharing for any new deployment.
- Use **Dynamic MIG** when running on MIG-capable hardware (A100/H100) and
  you need hard hardware-level isolation between tenants sharing a GPU
  (e.g. for multi-tenant SLA or security reasons).
- Use **HAMi-core** when you need vGPU sharing on non-MIG hardware, or need
  finer-grained/more-flexible slicing than MIG's fixed partitions allow.
- Combine `deviceshare` with `binpack`/`resource-strategy-fit` in the same
  scheduler tier to consolidate GPU workloads (see `plugins.md` for tier
  ordering guidance).
- Always request `volcano.sh/vgpu-memory` (not just `volcano.sh/vgpu-number`)
  when workloads are memory-bound rather than compute-bound — number-only
  requests don't cap memory usage per pod, which risks OOM-style
  interference between co-located pods on the same physical GPU.
