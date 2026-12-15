# ediiiz/skills

A curated [scilla](https://github.com/ediiiz/scilla) Collection of agent skills for Svelte, shadcn-svelte, and Matt Pocock's engineering & productivity workflows.

## Install

Install into the current project:

```sh
bunx scilla-cli add ediiiz/skills
```

Or install globally (for every project):

```sh
bunx scilla-cli add ediiiz/skills -g
```

Non-interactive install (recommended skills):

```sh
bunx scilla-cli add ediiiz/skills -y
```

Keep installed skills up to date:

```sh
bunx scilla-cli update ediiiz-skills
```

## Own Skills

Skills that live in this repo under [`skills/`](skills):

- `grilling` — run Matt Pocock’s design interview with fenced code examples in questions and recommendations
- `self-grilling` — run a grilling session where a fresh-context sub-agent answers in the user's seat; only decisions that need the user get parked
- `ship-specs` — hands-off: take every `ready-for-agent` spec from spec to merged (self-grill, ticket, implement, verify in a headless browser)
- `ux-design` — core UI/UX design rules for building, styling, or reviewing interfaces
- `layerchart` — build and fix charts with LayerChart v2 (Svelte 5 + D3)
- `idiot-walk` — walk a site in a real browser as a hurried, distracted, non-technical visitor and report where they get lost

## Included Sources

All references float to the latest upstream commits on their default branch:

- **Matt Pocock Skills** ([`mattpocock/skills`](https://github.com/mattpocock/skills))
  - `mattpocock/skills/skills/engineering` — engineering workflows (grilling, specs, tickets, TDD, code review, domain modeling, etc.)
  - `mattpocock/skills/skills/productivity` — productivity & agent workflows (`grill-me`, `handoff`, `writing-for-agents`, etc.), excluding `grilling`
- **Svelte Official Skills** ([`sveltejs/ai-tools`](https://github.com/sveltejs/ai-tools))
  - `sveltejs/ai-tools/tools/skills` — `svelte-code-writer`, `svelte-core-bestpractices`, `svelte-mcp-feedback`
- **shadcn-svelte Skills** ([`huntabyte/shadcn-svelte`](https://github.com/huntabyte/shadcn-svelte))
  - `huntabyte/shadcn-svelte/skills` — `shadcn-svelte`

## Managing this Collection

```sh
bunx scilla-cli check .
```
