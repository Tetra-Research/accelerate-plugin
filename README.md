# Accelerate

[![validate](https://github.com/Tetra-Research/accelerate-plugin/actions/workflows/validate.yml/badge.svg)](https://github.com/Tetra-Research/accelerate-plugin/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

A skill that pressure-tests automation and acceleration plans against Amdahl's Law before you commit engineering time. Stop picking automation targets by ease or demoability. Pick them by time-share of total wall-clock — the math that determines whether your investment moves the needle or just looks like it does.

> "The effort expended on achieving high parallel processing rates is wasted unless it is accompanied by achievements in sequential processing rates of very nearly the same magnitude." — Gene Amdahl, 1967

## What it does

Most proposals to automate or accelerate a process pick the wrong target. They pick the easiest step, the cleanest demo, or the most "automatable" piece — not the longest pole. The math (Amdahl's Law) is unforgiving: 100% automation of a 10% step caps end-to-end speedup at ~11%, while 30% acceleration of a 60% step buys you ~22%. The "easier" win is mathematically worse.

This skill runs a 6-step adversarial interview that:

1. **Establishes the proposal** — what step of what process, accelerated or automated
2. **Maps the end-to-end process** — every step, time-share, variance — refusing to skip
3. **Computes time-share** — sorts by share of total wall-clock, ranks the proposal
4. **Adversarially interrogates** — walks a catalog of Amdahl-flavored fallacies (demoability bias, easy-target bias, edge-case tail, Gustafson absorption, salience shift, sunk-demo trap, step-count fallacy)
5. **Forces the lever choice** — acceleration (human-in-loop) vs automation (autonomous), with explicit failure-rate / rollback / trust-budget questions
6. **Recommends a longest-pole-first plan** — concrete first-bite, estimated wall-clock impact, named alternative to the original proposal

It does not just push back. It produces a positive recommendation and explains the math.

## Install

One command, works across **Claude Code, Codex CLI, Cursor, Windsurf, Cline, Continue, Copilot, Gemini CLI, OpenCode, Goose, Amp, Roo, Trae, Warp**, and ~30 more agents:

```bash
npx skills add Tetra-Research/accelerate-plugin
```

The installer auto-detects which agents you have installed and asks which to configure. Files land in your agent's native skill directory (`.claude/skills/`, `.cursor/skills/`, `.codex/skills/`, etc.).

### Common variations

```bash
# Install globally (user-level) instead of per-project
npx skills add Tetra-Research/accelerate-plugin -g

# Target specific agents only
npx skills add Tetra-Research/accelerate-plugin --agent claude-code cursor

# Install everywhere, no prompts
npx skills add Tetra-Research/accelerate-plugin --all

# Update later
npx skills update accelerate

# Remove
npx skills remove accelerate
```

`npx skills` is the [vercel-labs/skills](https://github.com/vercel-labs/skills) CLI — the de facto package manager for agent skills.

## Usage

The skill triggers automatically when you describe a plan to automate or accelerate a process. You can also invoke it explicitly:

**Claude Code:** `/accelerate`
**Codex CLI:** `$accelerate`
**Other agents:** invoke per your tool's skill convention

Best results when you can name:

- The end-to-end process you're trying to improve
- The specific step you're proposing to act on
- A rough estimate of where time goes today (even an order-of-magnitude guess)

## Core principles

- **Time-share, not step-count** — automating 4 small steps loses to accelerating 1 big one
- **Acceleration over automation** — keep humans in the loop until trust and edge-case coverage justify upgrading
- **Longest pole first** — Amdahl's Law caps your speedup at the share you don't touch
- **Demoability is secondary** — measure impact in wall-clock, not in cleanness of before/after
- **Estimate, don't measure** — order-of-magnitude time-share beats no analysis; precision can come later
- **Name the constraint** — if you're skipping the longest pole, the reason has to be explicit and load-bearing

## Repo layout

```
skills/accelerate/
  SKILL.md              # 6-step adversarial workflow
  references/
    mental-model.md     # Amdahl math, worked examples, acceleration vs automation
    fallacies.md        # 7 Amdahl-flavored fallacies with counter-questions
    gotchas.md          # Failure modes of the skill itself
  agents/
    openai.yaml         # Codex UI metadata
```

## Attribution

The math is Gene Amdahl's (1967). The generalization to human-in-the-loop process design is folklore among practitioners; this skill is one packaging of it.

The interview-driven workflow shape is borrowed from [`dangerous-professional-plugin`](https://github.com/Tetra-Research/dangerous-professional-plugin), which adapts patio11's framework into a skill — same spiritual cousin.

## Contributing

Issues and PRs welcome. The highest-value contributions are:

- New entries in `references/fallacies.md` from real failure modes you've seen on automation roadmaps
- New entries in `references/gotchas.md` from cases where the skill itself failed (let users skip Step 2, accepted bad time-share estimates, etc.)
- Worked examples in `references/mental-model.md` from real processes (anonymized)

## License

MIT — see [LICENSE](./LICENSE).
