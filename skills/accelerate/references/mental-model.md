# Mental Model: Amdahl's Law for Process Automation

## The Law

Gene Amdahl, 1967. Speedup of a process is bounded by the share that *isn't* sped up.

```
S = 1 / ((1 - p) + p/s)
```

Where:
- `p` = fraction of total runtime that gets sped up (0 to 1)
- `s` = how much faster that fraction gets
- `S` = overall speedup

The unimproved fraction `(1 - p)` is the ceiling. If 80% of a process is untouched, you can never go faster than 5×.

## The Generalization for Human Workflows

In compute, "speedup" means parallelism or faster instructions. In human-in-the-loop processes, the same math applies to *any* intervention — automation, AI assists, tooling, training, headcount. The lesson:

> The ROI of any process intervention is bounded by the share of total wall-clock time it touches, NOT by how completely or how easily it transforms that share.

100% automation of a 10% step buys at most ~11% speedup. 30% acceleration of a 60% step buys ~22%. The smaller, easier intervention is mathematically worse — and that's before you account for the long tail of edge cases in full automation.

## Worked Examples

**Example 1 — The auto-tagging trap.** Support workflow: triage (15%) → diagnose (60%) → resolve (20%) → close-out tagging (5%). Proposal: build an agent that auto-tags every message. Best-case impact on wall-clock: ~5%. Compare to a 30% acceleration of the diagnose step → ~22% end-to-end. The auto-tagger is ~4× worse despite being "fully automated."

**Example 2 — The refund-bot trap.** E-commerce returns: identify fraud (5%) → approve refund (10%) → process payment (15%) → notify customer (3%) → reconcile inventory (67%). Proposal: agent that approves and notifies end-to-end. Even 100% automation of approve+notify caps at ~13%. A 25% cut on inventory reconciliation gets ~17%. And the refund bot has tail risk; the inventory acceleration doesn't.

**Example 3 — The genuine longest-pole.** Analyst writes 8-hour reports; 6 hours is drafting (75%) and 2 hours is data gathering, formatting, review (25% combined). Proposal: AI assist for drafting. 30% off drafting = ~22% end-to-end. The proposal is correctly aimed; spend cycles on first-bite execution, not on redirection.

## Acceleration vs Automation

**Acceleration:** human-in-loop tools, agents-as-assistants, skills, copilots. The human stays accountable for the output. Examples: a skill that drafts a first pass, an agent that proposes 3 options for the human to choose from, a tool that pre-fills a form.

**Automation:** autonomous deployed action. The human is not in the loop for individual decisions. Examples: an agent that books refunds end-to-end, a system that auto-replies to customer emails, a pipeline that ships PRs unattended.

### Properties

| Property | Acceleration | Automation |
|---|---|---|
| Speed ceiling | Bounded by human review | Unbounded |
| Tail risk | Low (human catches errors) | High (errors ship) |
| Time to ship | Days–weeks | Months (edge cases) |
| Trust budget | Cheap to spend, easy to recover | Expensive to spend, hard to recover |
| Edge case tax | Paid by humans | Paid by engineers |
| Reversibility | High | Low (once stakeholders distrust, hard to win back) |

### Why Acceleration is the Default

1. **Faster wall-clock to first value** — ship in days, not months
2. **Preserves trust budget** — early failures are caught before they damage stakeholder confidence
3. **Reveals the real edge cases** — humans handling the long tail is the cheapest way to discover what automation needs to handle later
4. **Same Amdahl ceiling** — for the dominant step, partial acceleration captures most of the available speedup

### When to Upgrade to Automation

Upgrade only when:
- Acceptable failure rate is genuinely > 0% and quantified
- Rollback path exists with a known detection time
- You can run shadow mode (decisions logged but not enacted) for N weeks first
- The trust budget can absorb a ~5% bad-output rate during burn-in
- The volume justifies the engineering tax of edge-case coverage

If any of these is fuzzy, ship acceleration first. Graduate to automation when shadow-mode metrics are clean and stakeholders are asking for it.
