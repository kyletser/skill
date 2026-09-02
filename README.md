# Personal Agent Skill Library

A source-first library for collecting, reviewing, and adapting high-quality agent skills.

## Principles

- Download the canonical upstream repository before evaluating or adapting a skill.
- Preserve upstream sources unchanged and pin the exact reviewed revision.
- Review instructions, scripts, hooks, dependencies, network access, and licenses before activation.
- Keep personal variants separate under `adapted/` with clear attribution.
- Treat downloading, adapting, and installing as separate decisions.

See [`AGENTS.md`](AGENTS.md) for the operating rules and [`CATALOG.md`](CATALOG.md) for source provenance and review status.

## Reference repositories

- `upstream/nature-skills`: academic research and Nature-style publication workflows.
- `upstream/mattpocock-skills`: small, composable engineering and product workflows.
- `upstream/lieflat-less-ai-tone`: whitelist-based cleanup of detectable AI-writing patterns in completed Chinese prose.

The upstream repositories are pinned as Git submodules. Clone this library with:

```bash
git clone --recurse-submodules https://github.com/kyletser/skill.git
```

For an existing clone:

```bash
git submodule update --init --recursive
```
