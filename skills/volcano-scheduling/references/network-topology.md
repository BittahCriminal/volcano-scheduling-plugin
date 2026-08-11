# Network Topology-Aware Scheduling

Source: [volcano.sh network-topology-aware key feature](https://volcano.sh/docs/keyfeatures/networktopologyaware/). Last verified: 2026-08-11.

## Problem it solves

Distributed training (large-scale LLM/deep-learning jobs) is highly
sensitive to inter-node network latency and bandwidth. Placing a job's tasks
on nodes that are topologically far apart (many switch hops between them)
can dominate end-to-end training time even when compute placement is
otherwise optimal. Standard Kubernetes/Volcano scheduling has no concept of
network distance between nodes — this feature adds one.

## HyperNode CRD

A `HyperNode` represents one level ("tier") of network locality — a
performance domain such as a single switch, a rack, or a larger network
block. HyperNodes nest into a tree (leaf HyperNodes contain physical Nodes;
parent HyperNodes contain child HyperNodes), forming the cluster's network
topology map.

```yaml
apiVersion: topology.volcano.sh/v1alpha1
kind: HyperNode
metadata:
  name: hypernode-tier1-a
spec:
  tier: 1
  members:
    - type: Node
      selector:
        exactMatch:
          name: node-1
    - type: Node
      selector:
        regexMatch:
          pattern: "node-1[0-9]"
    - type: Node
      selector:
        labelMatch:
          matchLabels:
            rack: "rack-a"
```

### Key fields

- **`spec.tier`** — the topology level; lower tiers are closer/faster
  (e.g. tier 1 = same switch, tier 2 = same rack/spine, tier 3 = same
  datacenter block). Tiers form the hierarchy depth.
- **`spec.members[].type`** — `Node` (leaf-level, references physical
  nodes) or `HyperNode` (references child HyperNodes, building the tree
  upward).
- **`spec.members[].selector`** — how members are matched:
  - `exactMatch` — exact node/HyperNode name.
  - `regexMatch` — regex over names. **Only valid on leaf HyperNodes**
    (i.e. when `type: Node`).
  - `labelMatch` — label selector. **Only valid on leaf HyperNodes.**

HyperNodes can be created manually, or auto-discovered via pluggable
**Discoverers** — UFM (InfiniBand fabric), RoCE, or plain node-label-based
discovery — so the topology map can be generated from existing
infrastructure metadata rather than hand-authored.

## Requesting topology-aware placement on a Job/PodGroup

```yaml
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: distributed-training
spec:
  networkTopology:
    mode: hard              # "hard" or "soft"
    highestTierAllowed: 2   # only used in "hard" mode
  tasks: [...]
```

- **`mode: hard`** — the job's tasks *must* all fit within a HyperNode at
  tier `highestTierAllowed` or lower (tighter/closer than that tier is fine,
  looser is rejected). Use when training throughput is highly sensitive to
  cross-tier latency and you'd rather the job wait/fail to schedule than run
  suboptimally placed.
- **`mode: soft`** — the scheduler *prefers* the tightest HyperNode grouping
  it can find but will still schedule the job across a looser grouping if
  needed to avoid starvation. Use when you want the performance benefit
  without risking the job never scheduling on a busy cluster.

## Scheduler configuration

Enable the `network-topology-aware` plugin (typically alongside `binpack` to
keep placements compact within the chosen HyperNode):

```yaml
data:
  volcano-scheduler.conf: |
    actions: "enqueue, allocate, backfill"
    tiers:
    - plugins:
      - name: priority
      - name: gang
      - name: conformance
    - plugins:
      - name: drf
      - name: predicates
      - name: network-topology-aware
      - name: binpack
      - name: nodeorder
```

## Design guidance

- Author (or auto-discover) HyperNodes to reflect your actual physical
  network — inaccurate topology makes this feature actively harmful (it
  will confidently place jobs "well" according to a wrong map).
- Use `hard` mode + a specific `highestTierAllowed` for latency-critical
  large-scale training runs where you'd rather queue than run at a
  degraded network tier.
- Use `soft` mode for most other distributed-training jobs — gets the
  benefit opportunistically without the scheduling-failure risk of `hard`.
- Pair with `gang` (job must place as a whole) since network-topology
  benefits only materialize when *all* of a job's tasks land compactly —
  a partially-placed job gets none of the locality benefit.
