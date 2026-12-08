# m31a-frontend-design

An M31A extension packaging the Apache-2.0 licensed `frontend-design` skill from [Anthropic's skills repository](https://github.com/anthropics/skills), providing structured guidance for intentional visual design, typography, layout, color systems, and UI copywriting.

## What This Extension Provides

- **1 Agent Skill** under `skills/`:
  - `frontend-design` — Two-pass visual design workflow (brief grounding, palette/type/layout token plan, anti-generic self-critique, restrained motion, and concise UI copy).

## Installation

```bash
m31a extensions install https://github.com/eshanized/m31a-frontend-design
```

View on the [M31A Extension Catalogue](https://m31a.tonmoyinfrastructure.org/extensions/m31a-frontend-design) or browse interactively inside M31A via `/extensions explore`.

Manage the installed extension with:

```bash
m31a extensions list
m31a extensions update m31a-frontend-design
m31a extensions uninstall m31a-frontend-design
```

## Usage Examples

- `"Design a clean, distinctive dashboard for an observability CLI"` → activates `frontend-design`
- `"Review this landing page layout and typography so it doesn't look templated"` → activates `frontend-design`

Inspect loaded skills with:

```bash
m31a skills list
```

## Prerequisites & Configuration

- **Prerequisites**: M31A (`>=0.2.4`).
- **Configuration**: None required.

## Compatibility

- Pure Markdown `SKILL.md` with no scripts, hooks, or proprietary tool dependencies; compatible with M31A's `loadSkillsFromDir` and `activate_skill`.

## Upstream Attribution

Authored by **Anthropic** and redistributed under Apache License 2.0 from:

- Repository: https://github.com/anthropics/skills
- Upstream path: `skills/frontend-design`
- Upstream commit: `c82f95bc9d46711013adb11f692bcd915f559ce0`
- See [`UPSTREAM.md`](./UPSTREAM.md) for provenance details.

## License

Apache License 2.0 — see [`LICENSE`](./LICENSE) and [`skills/frontend-design/LICENSE.txt`](./skills/frontend-design/LICENSE.txt).

## Security Considerations

- Contains Markdown instructions and license text only; executes no scripts, external binaries, or network callbacks.
