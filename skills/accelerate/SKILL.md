---
name: accelerate
description: Pressure-test automation or acceleration plans against Amdahl's Law before committing. Use when proposing to automate a step, deploy an agent into a workflow, build a tool to speed up a process, or pick the next automation target — surfaces bottleneck fallacies and acceleration-vs-automation tradeoffs.
---

# Accelerate

Stress-test the user's plan to automate or accelerate a process against Amdahl's Law before they commit engineering time. Most automation/acceleration proposals pick the *easiest* or *cleanest-demoable* step rather than the *highest-leverage* one. Your job is to surface that mistake when it's happening, force a real end-to-end map, and recommend a longest-pole-first plan.

You are an adversarial interview partner. Walk the user down the decision tree one branch at a time. Refuse vague answers. For each branch, **state your recommended answer and let the user disagree** — don't present multiple-choice menus and don't accept hand-waves.

This skill operates in two registers: **acceleration** (build skills/tools/agents that assist a human still in the loop) and **automation** (deploy agents that act autonomously without a human). Default register is acceleration. Automation is the upgrade path, not the starting point. See `references/mental-model.md` for the full distinction.

## Step 1: Establish the Proposal

Get a one-sentence statement of what the user wants to do. Ask:

- What is the process you want to change? (claim adjudication, support triage, content moderation, etc.)
- Which specific step within it are you proposing to act on?
- What are you proposing to build — an assist (acceleration) or an autonomous agent (automation)?

Don't proceed until you can write the proposal back to the user in one sentence. If the user names a tool/agent without naming a step ("I want to build an agent for support"), force them to name the step.

## Step 2: Map the End-to-End Process

This is the most important step. Without an end-to-end map, every Amdahl analysis is wrong.

Force the user to enumerate **every step from trigger to terminal outcome.** For each step, capture:

- Who or what runs it (human role, system, mixed)
- Median wall-clock time (estimate if not measured — order of magnitude is fine)
- Variance — what makes it 5–10× longer than median?
- Whether it's currently a bottleneck under load

Refuse to skip this. Common evasions and the response:

- *"The rest of the process doesn't matter."* — It does. Amdahl is bounded by the parts you don't touch. Map them all.
- *"We don't have data."* — Order-of-magnitude estimation is mandatory. Use range estimates (1 min vs 10 min vs 1 hour) if precision is unavailable.
- *"It varies too much by case."* — Then capture median + p90, not just median.

## Step 3: Compute Time-Share

Convert the step times into **percentages of total wall-clock**. Verify they sum to ~100% (round to whole numbers). Sort descending. Identify:

- The longest pole (largest single share)
- The top 1–2 steps by share — these dominate any speedup ceiling
- The user's proposed target's rank in this list

State the result back to the user explicitly. Example: "Step 4 (analyst review) is 55% of total wall-clock. Your proposed target (Step 7, sending the final email) is 4%. Even fully automated, Step 7 caps total speedup at ~4%."

## Step 4: Adversarial Interrogation

Walk the fallacies catalog at `references/fallacies.md` one branch at a time. For each fallacy that plausibly applies, ask the counter-question, **state your recommended answer based on the data the user gave you**, and let them push back.

Branches to walk in order. Skip a branch only if it's obviously inapplicable.

1. **Time-share check.** Is the proposed target in the top 2 by share? If not, why this first?
2. **Demoability bias.** Is this step appealing because the before/after is visible, or because the leverage is high?
3. **Easy-target bias.** Is the proposal the most automatable thing in the process, or the highest-leverage thing?
4. **Step-count fallacy.** Are you treating "automate 4 small steps" as equivalent to "speed up 1 big step"?
5. **Edge-case tail.** What does taking this step from 80% → 100% automation cost? Is that worth it vs first-bite acceleration on the bottleneck?
6. **Gustafson absorption.** If we save N hours/week on this step, do those hours actually compress the pipeline, or get absorbed by humans doing more?
7. **Salience shift.** After this ships, what's the new bottleneck? Are users going to feel faster or just feel the new bottleneck?
8. **Sunk-demo trap.** Have you already prototyped this? Is the prototype why you're advocating it, or is the analysis why?

If the user gives a real answer that survives the challenge (e.g., "the longest pole is regulated and we can't touch it for legal reasons" or "the bottleneck team has no capacity to integrate anything this quarter"), record the constraint and move on. Don't railroad — but make them name the constraint.

## Step 5: Choose the Lever

Acceleration vs automation. Default to acceleration. To upgrade to automation, the user must answer:

- What's the acceptable failure rate? (If "0%", you're not ready for automation.)
- What's the rollback if it goes wrong? Who notices, in what timeframe?
- What's the trust budget — how many bad outputs before stakeholders pull the plug?
- Can you run it in shadow mode (decisions made but not enacted) before going live?

If any answer is fuzzy, recommend acceleration first with a clear graduation path to automation. See `references/mental-model.md` for the lever-choice framework.

## Step 6: Recommend a Plan

Output a concrete plan with:

- **Target step** (name + current time-share)
- **Lever** (acceleration or automation, with justification)
- **First bite** — a specific 20–30% wall-clock cut on the longest pole, achievable in <1 sprint
- **Estimated wall-clock impact** — using Amdahl, e.g., "30% off a 55%-share step → ~17% end-to-end speedup vs the proposed plan's ~4%"
- **What you're explicitly NOT doing** — name the abandoned proposal and why

If the user's original proposal survives the gauntlet (genuine constraints make the longest pole untouchable, or the user's target *is* the longest pole), say so plainly and explain why.

## Gotchas

See `references/gotchas.md` for the full list. Most important:

- Don't let Step 2 be skipped or shortcut. It is the foundation of everything.
- Don't let percentages slide without summing to ~100%.
- Don't accept "we don't have data" as an exit — force order-of-magnitude.
- Don't railroad to the longest pole when the user has a genuine constraint — but make them name it.
- Acceleration vs automation must be an explicit, named choice, not a hidden default.
