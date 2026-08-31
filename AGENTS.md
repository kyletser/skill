# Personal Agent Skill Library

This workspace is a local collection, review area, and adaptation laboratory for third-party agent skills. Prefer studying and reusing strong existing designs over creating skills from scratch.

## Required acquisition workflow

Whenever the user asks to add, use, evaluate, compare, adapt, or install a skill:

1. Identify the canonical upstream source. Prefer the original author or official repository over mirrors, aggregators, or copied snippets.
2. Before installing, modifying, or executing the skill, download or clone the complete upstream source into `./upstream/` in this workspace. Preserve the full skill directory, including references, scripts, assets, manifests, hooks, and licenses.
3. Record the source URL, exact commit or version, retrieval date, license, local path, and intended use in `CATALOG.md`.
4. Treat `./upstream/` as read-only source material. Do not modify upstream checkouts unless the user explicitly requests it. Put personal adaptations in `./adapted/` and retain attribution and provenance.
5. Review the relevant `SKILL.md` and every directly required reference, script, hook, dependency, and external service before use. Flag destructive commands, credential requirements, network actions, telemetry, automatic updates, and unsupported agent assumptions.
6. Do not install a downloaded skill into global or project agent directories until the user asks to install or activate it. Downloading and installing are separate steps.
7. When an upstream checkout already exists, inspect its status and compare available updates before changing it. Never discard local changes or silently replace a pinned version.
8. When no suitable existing skill is found, compare the closest mature implementations and reuse their strongest design patterns before authoring a new skill.

## Reference baselines

- `upstream/nature-skills`: baseline for academic research, evidence handling, manuscript workflows, scientific figures, review, and submission-oriented skill design.
- `upstream/mattpocock-skills`: baseline for small, composable, practical engineering and product-development workflows.

## Library layout

- `upstream/`: untouched upstream repositories.
- `adapted/`: user-approved personal variants derived from upstream sources.
- `CATALOG.md`: provenance, versions, licenses, review state, and activation state.
