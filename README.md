# Volcano Scheduling

Claude Code plugin for [Volcano](https://volcano.sh) — the CNCF batch-scheduling
system for Kubernetes. Helps design queues, PodGroups, and VolcanoJobs, pick the
right scheduler actions/plugins, and troubleshoot gang/GPU/topology-aware
scheduling for AI, big-data, and HPC workloads on K8s.

## Why this plugin is offline-first

This plugin is meant to run in network-restricted environments (air-gapped or
locked-down clusters). All Volcano concepts, CRD field references, scheduler
action/plugin behavior, and job templates are distilled into local files under
`skills/volcano-scheduling/references/` and `skills/volcano-scheduling/assets/`.

The skill must **not** call volcano.sh at runtime. It only does so when the
user explicitly asks to refresh/update the references (see
[`references/SOURCES.md`](skills/volcano-scheduling/references/SOURCES.md) for
the source URL and last-verified date behind every file).

## Skills

| Skill | What it covers |
|---|---|
| `volcano-scheduling` | Architecture, Queue/PodGroup/VolcanoJob CRDs, scheduler actions & plugins, queue capacity/hierarchy, GPU & device sharing, network-topology-aware (HyperNode) scheduling, install/config, and ready-to-adapt job/queue YAML templates |

## Install

```
/plugin marketplace add BittahCriminal/plugin-hub
/plugin install volcano-scheduling
```

## Layout

```
.claude-plugin/plugin.json                          # manifest
skills/volcano-scheduling/SKILL.md                  # entry point / triage guide
skills/volcano-scheduling/references/               # offline reference docs (read as needed)
skills/volcano-scheduling/references/SOURCES.md      # file -> source URL + last-verified date
skills/volcano-scheduling/assets/job-templates.yaml  # ready-to-adapt VolcanoJob/Queue/PodGroup manifests
```

## Updating references

Only do this when the user explicitly asks to update/refresh the Volcano
reference material (network access required):

1. Open `skills/volcano-scheduling/references/SOURCES.md`.
2. For each row, fetch the listed URL and re-derive the corresponding
   reference file's content from the live page.
3. Update that row's "Last verified" date to today.
4. Bump `version` in `.claude-plugin/plugin.json` (patch bump is enough for a
   docs refresh).
