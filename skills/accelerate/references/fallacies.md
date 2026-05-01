# Amdahl Fallacies — A Catalog

Each entry has the same shape:
- **Definition** — what the fallacy is
- **Telltale signs** — how to spot it in a user's proposal
- **Counter-question** — what to ask
- **Recommended frame** — how to redirect

---

## 1. Demoability Bias

**Definition.** Picking the intervention with the cleanest before/after demo over the one with the highest leverage.

**Telltale signs.** User describes the proposal in terms of "you used to have to do X, now the agent just does it." The framing emphasizes visibility of the change, not impact on wall-clock.

**Counter-question.** "If this shipped tomorrow but no one outside your team noticed, would you still pick it as the next investment?"

**Recommended frame.** Demo value is real — it builds momentum, sells the program, recruits believers — but it's a *secondary* objective. Don't trade meaningful end-to-end impact for it. If the longest-pole intervention is too unflashy to demo, instrument the impact and visualize it; don't change the target.

---

## 2. Easy-Target Bias

**Definition.** Picking the most *automatable* step rather than the most *impactful* step.

**Telltale signs.** User says things like "this part is just structured data" or "this part is a simple if/then." The justification leans on tractability of the step itself, not on its share of total cost.

**Counter-question.** "If the longest pole could be automated for the same engineering cost as this proposal, would you switch? If yes, then the real obstacle is engineering cost — let's price out a partial intervention on the longest pole instead of full automation here."

**Recommended frame.** Automatability is a constraint, not the objective. The objective is wall-clock impact. Use partial acceleration as the bridge when full automation of the bottleneck is too hard.

---

## 3. Step-Count Fallacy

**Definition.** Treating steps as equal-weight units regardless of time-share. "Automating 4 of 6 steps" sounds great but might address only 15% of total runtime.

**Telltale signs.** User counts steps automated rather than wall-clock saved. Roadmap framed as "remove these N manual steps."

**Counter-question.** "Sum the wall-clock time of the steps you're proposing to automate. What percent of total is that?"

**Recommended frame.** A single step at 60% share dominates four steps at 5% each. Always compute time-share before committing.

---

## 4. Edge-Case Tail

**Definition.** Underestimating the cost of taking a step from "mostly automated" to "fully automated." The last 20% of cases is often more engineering than the first 80%.

**Telltale signs.** Estimates of "we can fully automate this" without an explicit edge-case audit. Plan assumes 100% automation as the target rather than 80% acceleration with human handoff.

**Counter-question.** "What's your current error rate estimate? At what error rate do you stop the automation? How many edge cases produce that rate, and how long does each take to handle?"

**Recommended frame.** Most "full automation" projects are actually "85% automation + escalation to humans." Plan for that explicitly. Often the right play is to ship the 80% as acceleration first, then graduate.

---

## 5. Gustafson Absorption

**Definition.** Time saved on a non-bottleneck step gets absorbed — humans do more of that step, or slack expands — and never reaches end-to-end wall-clock.

**Telltale signs.** Proposal saves time on a step where the team is not currently saturated. Downstream is the actual constraint.

**Counter-question.** "If we cut this step's time in half, will the pipeline get shorter, or will the team just do more of this step / use the time elsewhere?"

**Recommended frame.** Saving time on a non-bottleneck rarely shortens wall-clock. It shortens *that step's* time, which managers like, but throughput depends on the bottleneck. Spend on the bottleneck.

---

## 6. Salience Shift

**Definition.** After small wins, the un-automated big step *feels* worse, not better — pain is now concentrated. Stakeholders perceive less progress than the metrics show.

**Telltale signs.** Roadmap is "easy wins first, big problem later." Strategy assumes momentum from small wins makes the big problem easier to fund.

**Counter-question.** "After we automate the small steps, the big step is now 80% of remaining pain. Will that be easier or harder to fund — and is the team going to want to ship something next quarter that takes 6 months?"

**Recommended frame.** Easy wins compound credibility, but they also concentrate pain. If the big problem requires multiple quarters, plant the flag now and let the small wins be supporting evidence, not prerequisites.

---

## 7. Sunk-Demo Trap

**Definition.** The user already prototyped the easy-target intervention and is now defending it because the work exists, not because the analysis supports it.

**Telltale signs.** The proposal arrives with a working demo. Resistance to redirecting feels disproportionate to the analysis.

**Counter-question.** "If you hadn't already built the prototype, and were starting from a blank page with this analysis, is this what you'd build first?"

**Recommended frame.** Sunk cost. The prototype's existence is information about feasibility, not about priority. Repurpose it as a smaller bet that runs alongside the longest-pole work, or shelve it. Don't let it eat the next quarter.
