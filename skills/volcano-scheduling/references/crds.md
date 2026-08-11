# Volcano CRDs — Queue, PodGroup, VolcanoJob

Sources: [Queue](https://volcano.sh/docs/concepts/queue/),
[PodGroup](https://volcano.sh/docs/concepts/podgroup/),
[VolcanoJob](https://volcano.sh/docs/concepts/volcanojob/). Last verified: 2026-08-11.

## Queue (`scheduling.volcano.sh/v1beta1`, kind `Queue`)

A Queue is a collection of PodGroups (FIFO) and the basis for resource
division/multi-tenancy. Cluster-scoped.

```yaml
apiVersion: scheduling.volcano.sh/v1beta1
kind: Queue
metadata:
  name: test
spec:
  capability:
    cpu: "8"
    memory: 16Gi
  # deserved is only used by the capacity plugin
  deserved:
    cpu: "4"
    memory: 8Gi
  guarantee:
    resource:
      cpu: "2"
      memory: 4Gi
  priority: 100
  reclaimable: true
  # weight is only used by the proportion plugin
  weight: 1
status:
  allocated:
    cpu: "0"
    memory: "0"
  state: Open
```

### Key fields

- **`capability`** (optional) — hard upper limit of resources the queue can
  use. If unset, defaults to `realCapability` (total cluster resources minus
  the total `guarantee` of other queues).
- **`deserved`** (optional, **capacity plugin only**) — the expected resource
  amount for the queue. If allocated resources exceed `deserved`, the excess
  can be reclaimed by other queues. Must be `<= capability`. Not used by the
  proportion plugin (which derives an equivalent value from `weight`).
- **`weight`** (optional, **proportion plugin only**) — relative weight in
  cluster resource division. `deserved = (weight / total-weight) *
  total-resource`. Defaults to `1` if unset. It's a **soft** constraint: a
  queue can exceed its deserved share by borrowing idle resources from other
  queues, but must return borrowed resources once those queues need them.
- **`guarantee.resource`** (optional) — resources reserved exclusively for
  this queue's PodGroups; other queues cannot use them. Must be `<=
  deserved` if `deserved` is set.
- **`reclaimable`** (optional, default `true`) — whether other queues may
  reclaim this queue's resource usage above its allocated/deserved amount.
- **`priority`** (optional) — queue priority; higher-priority queues get
  precedence during allocation/preemption/reclamation.
- **`parent`** (optional) — parent queue for hierarchical queues. Defaults to
  the `root` queue if unset. Jobs can only be submitted to **leaf** queues;
  once a queue has jobs, it cannot have children created under it. See
  `queue-management.md` for the full hierarchical-queue workflow.

### Status values

- `Open` — accepting new PodGroups.
- `Closed` — unavailable, cannot accept new PodGroups.
- `Closing` — transient state moving toward `Closed`; cannot accept new
  PodGroups.
- `Unknown` — status unknown (e.g. network jitter).

### Defaults created at startup

- **`default`** queue, `weight: 1` — jobs not assigned to a queue land here.
- **`root`** queue — used as the top of the hierarchy when hierarchical
  queues are enabled; `default` is a child of `root`.

## PodGroup (`scheduling.volcano.sh/v1beta1`, kind `PodGroup`)

A group of strongly-associated pods scheduled together — e.g. ps/worker in a
TensorFlow job. Namespaced. If a VolcanoJob doesn't specify a PodGroup,
Volcano auto-creates one with the same name as the Job.

```yaml
apiVersion: scheduling.volcano.sh/v1beta1
kind: PodGroup
metadata:
  name: test
  namespace: default
spec:
  minMember: 1
  minResources:
    cpu: "3"
    memory: "2048Mi"
  priorityClassName: high-priority
  queue: default
status:
  phase: Running
  running: 1
```

### Key fields

- **`minMember`** — minimum number of pods/tasks that must run for the
  PodGroup to be considered schedulable at all (gang semantics). If the
  cluster can't meet this minimum, **none** of the PodGroup's pods are
  scheduled. Useful when a job can be considered "done enough" once N of M
  tasks finish (e.g. ML training with stragglers).
- **`queue`** — the Queue this PodGroup belongs to; the queue must be `Open`.
- **`priorityClassName`** — used for sorting PodGroups within a queue during
  scheduling, and in preemption. `system-node-critical` and
  `system-cluster-critical` are reserved and mean highest priority. Defaults
  if unset.
- **`minResources`** — minimum aggregate resources required before any pod
  in the group is scheduled (distinct from `minMember`, which counts pods
  not resource quantities). Useful for scenarios like big-data analytics
  where a job only makes sense with a resource floor.
- **`running`/`succeed`/`failed`** — counts of pods in each terminal/running
  state.
- **`conditions`** — status/event log for the PodGroup's lifecycle.

### Status (`phase`) values

- `pending` — accepted by Volcano, resource requirement not yet satisfied.
- `inqueue` — passed validation, waiting to bind to a node (transient,
  between `pending` and `running`).
- `running` — at least `minMember` pods/tasks are running.
- `unknown` — some but not all of `minMember` pods are running/scheduled,
  typically due to a resource shortfall; the scheduler retries via the
  ControllerManager.

## VolcanoJob / vcjob (`batch.volcano.sh/v1alpha1`, kind `Job`)

A richer alternative to a plain Kubernetes Job: specified scheduler, minimum
member count, multi-task definitions, lifecycle policies, target queue, and
priority. Ideal for ML training, big-data, and scientific-computing jobs.

```yaml
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: test-job
spec:
  minAvailable: 3
  schedulerName: volcano
  priorityClassName: high-priority
  policies:
    - event: PodEvicted
      action: RestartJob
  plugins:
    ssh: []
    env: []
    svc: []
  maxRetry: 5
  queue: default
  volumes:
    - mountPath: "/myinput"
    - mountPath: "/myoutput"
      volumeClaimName: "testvolumeclaimname"
      volumeClaim:
        accessModes: ["ReadWriteOnce"]
        storageClassName: "my-storage-class"
        resources:
          requests:
            storage: 1Gi
  tasks:
    - replicas: 6
      name: "default-nginx"
      template:
        metadata:
          name: web
        spec:
          containers:
            - image: nginx
              imagePullPolicy: IfNotPresent
              name: nginx
              resources:
                requests:
                  cpu: "1"
          restartPolicy: OnFailure
```

### Key fields

- **`schedulerName`** — `volcano` (default) or `default-scheduler`. Must be
  `volcano` to get gang/queue/priority semantics.
- **`minAvailable`** — minimum number of running pods across the whole job
  for it to be considered `running`. Drives the auto-created PodGroup's
  `minMember` when no PodGroup is specified explicitly.
- **`tasks[].replicas`** — pod replica count for that task (e.g. `ps` vs
  `worker`).
- **`tasks[].template`** — the pod template for that task (standard K8s pod
  spec).
- **`tasks[].policies`** — per-task lifecycle policy, overriding the job's
  default `policies` for that task only (e.g. mark job complete once N
  `worker` tasks finish, independent of `ps`).
- **`policies`** — job-wide default lifecycle policy (event → action), used
  when a task doesn't define its own. Example: `PodEvicted` → `RestartJob`.
- **`plugins`** — Volcano-provided helpers injected at job scheduling time,
  e.g. `ssh` (passwordless SSH between task pods), `env` (injects
  `VK_TASK_INDEX` etc. env vars), `svc` (per-task headless Service +
  hostfile for peer discovery — used to build `PS_HOST`/`WORKER_HOST` in the
  TensorFlow example below).
- **`queue`** — target Queue for the job.
- **`priorityClassName`** — used in preemptive scheduling.
- **`maxRetry`** — max retries before the job is marked `failed`.
- **`volumes`** — job-level volume mounts, following standard K8s volume
  semantics (supports inline `volumeClaim` templates too).

### Status values

`pending` → `running` (≥ `minAvailable` pods running) → `completing` →
`completed`; or `restarting` (after a policy-triggered restart);
`aborting`/`aborted` (external trigger); `terminating`/`terminated`
(internal trigger, waiting for pods to release resources);
`failed` (exhausted `maxRetry`).

### Usage patterns

**TensorFlow ps/worker job** — one `ps` task (replicas: 1) and a `worker`
task (replicas: 2), `minAvailable: 3` so the job only counts as running once
all three are up; a task-level policy marks the job `completed` once the
`worker` task's pods finish (`TaskCompleted` → `CompleteJob`), independent
of `ps`. The `env`/`svc` plugins are what let each pod build a `TF_CONFIG`
using `/etc/volcano/ps.host` and `/etc/volcano/worker.host` peer-discovery
files.

**Argo integration** — Argo Workflow steps can each `create` a VolcanoJob
resource via the `resource: action: create` step type, with
`successCondition`/`failureCondition` watching the VolcanoJob's `status.state.phase`.
This is how Volcano composes with Argo's DAG/step orchestration while
Volcano handles the actual pod placement/gang semantics for each step.

**MindSpore job** — flat single-task job (`replicas: 8`), `minAvailable: 1`
(any 1 of 8 replicas running counts as job running) — appropriate for
embarrassingly-parallel or fault-tolerant batch work rather than strict
gang semantics.

Full list of frameworks Volcano supports natively via VolcanoJob: Spark,
TensorFlow, PyTorch, Flink, Argo, MindSpore, PaddlePaddle, OpenMPI, Horovod,
MXNet, Kubeflow, KubeGene, Cromwell.
