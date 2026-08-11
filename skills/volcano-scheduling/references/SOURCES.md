# Reference Sources

This file maps every bundled reference/asset file to the volcano.sh (or
GitHub) page it was derived from, and the date it was last verified against
the live site. **Only consult this file, and only fetch these URLs, when the
user has explicitly asked to update/refresh the Volcano references.** Normal
use of this skill should never fetch any of these URLs.

| File | Source URL | Last verified |
|---|---|---|
| `architecture.md` | https://volcano.sh/docs/home/introduction | 2026-08-11 |
| `architecture.md` | https://volcano.sh/en/docs/architecture/ | 2026-08-11 |
| `crds.md` (Queue) | https://volcano.sh/docs/concepts/queue/ | 2026-08-11 |
| `crds.md` (PodGroup) | https://volcano.sh/docs/concepts/podgroup/ | 2026-08-11 |
| `crds.md` (VolcanoJob) | https://volcano.sh/docs/concepts/volcanojob/ | 2026-08-11 |
| `actions.md` | https://volcano.sh/docs/scheduler/actions/ | 2026-08-11 |
| `plugins.md` (core plugins) | https://volcano.sh/docs/v1.7.0/Scheduler/Plugins | 2026-08-11 |
| `plugins.md` (network-topology-aware) | https://volcano.sh/docs/keyfeatures/networktopologyaware/ | 2026-08-11 |
| `plugins.md` (resource-strategy-fit) | https://volcano.sh/docs/v1.15.0/UserGuide/user_guide_how_to_use_resource_strategy_fit_plugin | 2026-08-11 |
| `queue-management.md` (capacity plugin) | https://volcano.sh/docs/userguide/user_guide_how_to_use_capacity_plugin/ | 2026-08-11 |
| `queue-management.md` (capacity design) | https://github.com/volcano-sh/volcano/blob/master/docs/design/capacity-scheduling.md | 2026-08-11 |
| `queue-management.md` (v1.10.0 release) | https://volcano.sh/blog/volcano-1.10.0-release/ | 2026-08-11 |
| `queue-management.md` (hierarchical queues) | https://volcano.website.cncfstack.com/en/docs/hierarchical_queue/ | 2026-08-11 |
| `gpu-and-devices.md` (legacy GPU sharing) | https://volcano.sh/docs/v1.14.0/userguide/user_guide_how_to_use_gpu_sharing/ | 2026-08-11 |
| `gpu-and-devices.md` (GPU virtualization) | https://volcano.sh/docs/keyfeatures/gpuvirtualization/ | 2026-08-11 |
| `network-topology.md` | https://volcano.sh/docs/keyfeatures/networktopologyaware/ | 2026-08-11 |
| `installation.md` (install) | https://volcano.sh/docs/gettingstarted/installation/ | 2026-08-11 |
| `installation.md` (capacity plugin config) | https://volcano.sh/docs/userguide/user_guide_how_to_use_capacity_plugin/ | 2026-08-11 |
| `installation.md` (DRA) | https://volcano.sh/docs/keyfeatures/unifiedscheduling/ | 2026-08-11 |
| `assets/job-templates.yaml` | Synthesized from `crds.md` sources above (Queue/PodGroup/VolcanoJob examples), plus TensorFlow/Argo/MindSpore usage patterns documented at https://volcano.sh/docs/concepts/volcanojob/ | 2026-08-11 |

## How to refresh (only when explicitly asked)

1. Pick the row(s) that need updating (usually all of them, for a full
   refresh, or a subset if the user names a specific feature/plugin).
2. Fetch each source URL.
3. Re-derive the corresponding reference file's content — preserve the
   existing file's structure/headers where the source hasn't materially
   changed, and call out anything that changed (new plugin, deprecated
   field, renamed CRD, etc.) in your summary back to the user.
4. Update the "Last verified" date for every row you actually re-checked.
5. Bump `version` in `.claude-plugin/plugin.json`.
6. Commit with a message like `docs: refresh volcano references (YYYY-MM-DD)`.
