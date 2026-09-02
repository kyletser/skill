# Skill Source Catalog

Downloaded sources are references only until their relevant skills and dependencies have been reviewed and the user asks to activate or install them.

| Source | Upstream | Local path | Retrieved | Pinned commit | License | Role | State |
|---|---|---|---|---|---|---|---|
| Nature Skills | https://github.com/Yuan1z0825/nature-skills | `upstream/nature-skills` | 2026-08-30 | `bd4e415c1dcaf6df4ca701f8f8492a97e4b49921` | Apache-2.0 | Academic research and Nature-style manuscript workflow reference | Downloaded; not installed |
| Matt Pocock Skills | https://github.com/mattpocock/skills | `upstream/mattpocock-skills` | 2026-08-30 | `6654f6b60cd9d5be8b54c6fafe44346dabeb3b76` | MIT | Composable engineering and product workflow reference | Downloaded; not installed |
| Lieflat Less AI Tone | https://github.com/larashero3-dotcom/lieflat-less-ai-tone | `upstream/lieflat-less-ai-tone` | 2026-09-02 | `27d29232f10124db904ca9c0536d0b67cb3b2833` | MIT | Evidence-informed, whitelist-based Chinese AI-tone cleanup | Reviewed; not installed |

## Review notes

### Lieflat Less AI Tone

- One instruction-only skill, supported by a research note and three optional corpus-analysis scripts.
- The scripts use only Python standard-library modules, recursively read Markdown files from user-supplied directories, and print aggregate measurements. No file writes, subprocess execution, credential access, telemetry, or network calls were found.
- No hooks, manifests, package manager files, dependency lockfiles, or automatic-update mechanisms are present.
- The documentation links to MoxtHub, `writing-dna-skill`, and `KKKKhazix/human-writing`, but the skill does not call those services or repositories automatically.
- The claimed 2.83-million-character comparison corpus is not included, so the published measurements cannot be independently reproduced from this checkout alone. The included scripts can be rerun with a separately supplied corpus.
- The skill deliberately limits edits to eleven enumerated rule families, preserves unmatched text and document structure, and requires information conservation. It is designed for completed Chinese prose rather than academic fact-checking or general rewriting.

## Review-state vocabulary

- **Downloaded; not installed**: preserved locally, but not yet approved for execution or agent discovery.
- **Reviewed**: relevant instructions, scripts, hooks, dependencies, and external access have been inspected.
- **Adapted**: a user-approved derived copy exists under `adapted/`.
- **Installed**: explicitly activated in a project or global agent skill directory.
