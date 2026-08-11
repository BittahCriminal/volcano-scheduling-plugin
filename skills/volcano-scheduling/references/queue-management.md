# Queue Resource Management — Capacity, Proportion, Hierarchy

Sources: [Capacity Plugin User Guide](https://volcano.sh/docs/userguide/user_guide_how_to_use_capacity_plugin/),
[capacity-scheduling design doc](https://github.com/volcano-sh/volcano/blob/master/docs/design/capacity-scheduling.md),
[Volcano v1.10.0 release notes](https://volcano.sh/blog/volcano-1.10.0-release/),
[Hierarchical Queue guide](https://volcano.website.cncfstack.com/en/docs/hierarchical_queue/).
Last verified: 2026-08-11.

## capacity vs proportion — pick one, never both

| | `proportion` (legacy) | `capacity` (default since v1.10.0) |
|---|---|---|
| Queue field used | `weight` | `deserved` (per resource dimension) |
| Allocation model | Dynamic — `deserved = (weight/total-weight) * total-resource`, recalculated as weights/cluster size change | Static/explicit — admin sets exact `deserved` amount per resource type (cpu, memory, and even extended resources like `nvidia.com/a100`) |
| Granularity | Single scalar weight per queue | Independent quota per resource dimension |
| Hierarchical queues | Not supported | Supported (`enableHierarchy: true`) |
| Compatibility | Conflicts with `capacity` | Conflicts with `proportion` |

They are explicitly incompatible — "It is not supported to enable them
both." Pick one queue-quota plugin per cluster.

**If upgrading to v1.10.0+**: `capacity` became the default plugin. If you
were relying on `proportion`, you must now set `deserved` per queue instead
of `weight`, or quota enforcement will silently misbehave.

## Capacity plugin — setup

1. Install Volcano (`installation.md`).
2. Edit the scheduler config:

   ```
   kubectl edit cm -n volcano-system volcano-scheduler-configmap
   ```

3. Ensure `reclaim` is in `actions`, and `capacity` (not `proportion`) is
   enabled:

   ```yaml
   kind: ConfigMap
   apiVersion: v1
   metadata:
     name: volcano-scheduler-configmap
     namespace: volcano-system
   data:
     volcano-scheduler.conf: |
       actions: "enqueue, allocate, backfill, reclaim"  # reclaim required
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
         - name: capacity     # add this; remove proportion
         - name: nodeorder
         - name: binpack
   ```

4. Set each queue's `deserved` per resource dimension:

   ```yaml
   apiVersion: scheduling.volcano.sh/v1beta1
   kind: Queue
   metadata:
     name: queue1
   spec:
     reclaimable: true
     deserved:
       cpu: 2
       memory: 8Gi
   ---
   apiVersion: scheduling.volcano.sh/v1beta1
   kind: Queue
   metadata:
     name: queue2
   spec:
     reclaimable: true
     deserved:
       cpu: 6
       memory: 24Gi
   ```

   Extended resources work too:

   ```yaml
   spec:
     reclaimable: true
     deserved:
       cpu: 64
       memory: 128Gi
       nvidia.com/a100: 40
       nvidia.com/v100: 80
   ```

### Semantics (from the capacity-scheduling design doc)

Three fields, evaluated together:

- **`capability`** — hard upper quota per resource type; total for the queue
  can never exceed this.
- **`guarantee`** — lower quota per resource type; reserved and never lent
  to other queues, even when the queue is idle.
- **`deserved`** — the queue's fair-share quota per resource type; this
  portion may be lent to other queues when idle and reclaimed back later.

Reclaim-eligibility logic: a queue becomes a **reclaim victim** once its
`Allocated > Deserved` (stop choosing victims once `Allocated == Guarantee`
— guaranteed resources are never taken). A queue is only allowed to
**reclaim** (take back) when its own `Allocated < Deserved`.

Allocation admission check: a queue's total allocated resources plus a new
task's request must stay `<= capability`.

## Default queue priority (share-based)

By default, a queue's priority for scheduling purposes is derived from its
**`share`** value: `share = queue.allocated / queue.totalCapacity`. Lower
`share` (less-saturated queue) gets priority for new allocations — this
requires no manual configuration and applies automatically.

## Hierarchical (parent/child) queues

Built on the `capacity` plugin. Enable with `enableHierarchy: true`:

```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: volcano-scheduler-configmap
  namespace: volcano-system
data:
  volcano-scheduler.conf: |
    actions: "allocate, preempt, reclaim"
    tiers:
    - plugins:
      - name: priority
      - name: gang
        enablePreemptable: false
    - plugins:
      - name: drf
        enablePreemptable: false
      - name: predicates
      - name: capacity      # required for hierarchy
        enableHierarchy: true
      - name: nodeorder
```

- Volcano auto-creates a `root` queue as the root of the hierarchy on
  startup.
- Set a queue's `spec.parent` to nest it under another queue; unset defaults
  to a child of `root`.
- **Jobs can only be submitted to leaf queues.** Once a queue has jobs
  submitted directly to it, you cannot create child queues under it
  afterward — decide your hierarchy shape (which queues are leaves vs.
  parents) before submitting workloads.

## Design pattern for multi-tenant clusters

1. Decide leaf queues per team/tenant, parent queues per business unit if
   you need hierarchy.
2. Set `guarantee` per leaf queue to whatever floor that team must always
   have, even at full cluster contention.
3. Set `deserved` (capacity plugin) to each team's fair-share target — this
   is what gets lent out when idle and reclaimed back under demand.
4. Set `reclaimable: true` on queues that should lend out idle capacity
   (default); set `false` on queues that must never be reclaimed from even
   when idle (rare — usually only for hard-isolation compliance needs).
5. Use `priority` on the Queue to break ties between queues during
   allocation/preemption/reclamation beyond the default share-based
   ordering.
6. Enable `reclaim` in `actions` — without it, `deserved`/`capacity`
   borrowing has no reclaim path back.
