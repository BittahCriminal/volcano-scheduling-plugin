# Volcano Scheduler — Actions

Source: [volcano.sh scheduler actions](https://volcano.sh/docs/scheduler/actions/). Last verified: 2026-08-11.

Actions are the ordered pipeline steps of a single scheduling cycle,
configured as a comma-separated `actions` string in the
`volcano-scheduler-configmap` (see `installation.md`). Each action calls into
the enabled plugins (see `plugins.md`) for the actual decision logic.

## Enqueue

**What it does**: filters which **jobs** (PodGroups) are allowed into the
"to be scheduled" queue. A PodGroup moves `Pending` → `Inqueue` only once its
minimum resource size (gang constraint) is met — and only after entering
`Inqueue` does the ControllerManager create the actual Pods for that
PodGroup.

**Why it matters**: without this gate, a cluster under resource pressure
would accumulate huge numbers of unschedulable Pending pods, hurting
scheduler performance. Enqueue prevents that by not even creating pods for
jobs that can't meet their gang minimum yet — important at AI/MPI/HPC scale.

**Conflict to know**: enqueue and preempt/reclaim can conflict. If enqueue
decides a job can't be queued, no Pending pods get created for it — and with
no Pending pods, preempt/reclaim has nothing to trigger on for that job. If
you're relying on preemption/reclaim to free capacity for a job, verify
enqueue isn't blocking it upstream first.

## Allocate

**What it does**: binds `<task, node>` pairs. Runs pre-selection
(`PredicateFn` — filters out nodes a task cannot go on) then scoring
(`NodeOrderFn` — ranks the remaining nodes to pick the best fit).

**Gang-gated commit**: satisfying one pod's resource request doesn't
automatically bind it. Binding only commits if the **job's** gang constraint
is satisfied — i.e., enough of the job's other tasks can also be placed.
Otherwise nothing in that job binds this cycle.

**Typical use**: the core placement step for pods that specify resource
requests — namespace-based fast filtering/sorting/scheduling for
AI/big-data/HPC workloads sharing a cluster, and per-task node selection
across the multiple tasks of a TensorFlow/MPI-style job.

## Backfill

**What it does**: schedules **BestEffort** pods (no explicit resource
requests). Same node-traversal mechanics as Allocate, but for workloads that
didn't declare resource requirements.

**Typical use**: filling in schedulable positions for loosely-specified
workloads alongside the resource-request-driven Allocate pass.

## Preempt

**What it does**: **within**-scope resource preemption — either between
jobs in the **same queue**, or between tasks **within the same job** — driven
by priority.

**Scenarios**:
- *Jobs in the same queue*: e.g. multiple teams mapped to a shared queue by
  namespace; higher-priority jobs in that queue can preempt lower-priority
  ones without crossing queue boundaries (queue isolation is preserved).
- *Tasks in the same job*: e.g. a TF job with `ps` and multiple `worker`
  tasks — preemption among workers when internal priority differs.

## Reclaim

**What it does**: **cross-queue** resource reclamation — distinct from
Preempt, which never crosses queue boundaries. When a job in queue A needs
resources and A is under its allotment, Volcano can reclaim resources from
other queues that are marked reclaimable and currently over their
own allotment.

**Scenarios**:
- *Cross-department fairness*: an online-business queue can reclaim from an
  offline-computing queue when it needs capacity, but offline queues
  shouldn't reclaim from each other (typical policy — enforce via `priority`
  and `reclaimable` on the queues).
- *Utilization optimization*: lets a cluster stay highly utilized (low-priority
  queues borrow idle capacity) while still guaranteeing high-priority queues
  get resources back when they need them.

**Preconditions checked before reclaiming** (all must hold):
1. the target queue's `reclaimable` field is `true`;
2. the specific task being reclaimed from is preemptable;
3. the requesting job's resource needs are actually satisfiable after the
   reclaim.

This is the mechanism behind the `capacity` plugin's `deserved`/borrow-and-return model — see `queue-management.md`.

## Typical `actions` strings by scenario

- Minimal / no queue quota enforcement: `"enqueue, allocate, backfill"`
- With cross-queue elastic capacity (capacity plugin): `"enqueue, allocate, backfill, reclaim"`
- With hierarchical queues + reclaim: `"allocate, preempt, reclaim"` (see `queue-management.md` for the full hierarchical example)
- With the resource-strategy-fit plugin: `"reclaim, allocate, backfill, preempt"`

Always check the plugin's own doc (`plugins.md`, `queue-management.md`) for
which actions it requires — some plugins are inert unless their action is
also enabled.
