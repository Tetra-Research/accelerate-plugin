# Gotchas

Failure modes of this skill itself. Highest-signal section per `/improve` best practices.

## Don't let Step 2 be skipped

The end-to-end process map is the foundation of the entire skill. Without it, time-share is unknowable and Amdahl is unusable. Common evasions to watch for:

- "The rest of the process doesn't matter" — it does; Amdahl is bounded by what you don't touch
- "We can come back to that" — no, it's prerequisite
- "Just trust me on the times" — capture them anyway; the act of writing them down surfaces miscalibration

If the user pushes hard on skipping, name the cost: "Without the map, I can only guess at the speedup ceiling, which means we'd be picking the target by feel — which is the exact failure mode this skill exists to prevent."

## Don't accept percentages that don't sum to ~100%

Round to whole numbers, but require the rounded sum to land in [95%, 105%]. If the user's estimates sum to 60%, you're missing steps. If they sum to 150%, time-share is being double-counted (often handoffs or rework loops counted twice).

## Don't accept "we don't have data" as an exit

Order-of-magnitude estimation is always possible. Use brackets if the user resists: "Is this step closer to 1 minute, 10 minutes, or 1 hour?" The skill is about the math, and the math doesn't need precision — it needs ranks.

## Force the acceleration vs automation choice

Don't let it stay implicit. Many users describe a proposal in language that conflates the two ("we want an agent that handles X" — does the human approve, or does the agent ship?). Name the distinction, force the call, and tie it to the trust-budget questions in Step 5.

## Don't railroad to the longest pole

If the user has a genuine reason to skip the longest pole — regulated, blocked by another team, capacity-constrained, dependency-locked, contractually frozen — *accept it* and move to the next pole down. But require them to *name* the constraint explicitly. The point is to surface real constraints, not to force one specific answer.

## Don't let the user negotiate down the math

When the time-share analysis says the proposal caps at 5% impact, don't soften it. The number is the number. The user's job is to react to it; your job is to give it to them straight. If they want to proceed anyway, they can — but they should do so knowing the ceiling.

## Don't skip Step 6

Adversarial pressure-testing without a positive recommendation leaves the user worse off than when they started — they've abandoned a plan with no replacement. Always close with a concrete first-bite alternative, even if it's "your original proposal still wins, here's why."

## Watch for the meta-fallacy

A user invoking this skill on their *own* proposal is already self-selecting for openness to redirection. A user invoking it on someone *else's* proposal may be using it as ammunition. The skill works the same way either way — but if the framing is adversarial-toward-a-third-party, surface the framing and ask whether the goal is collaboration or persuasion. They're different skills.

## Don't let "we'll measure later" defer Step 3

Time-share computation must happen before Step 4. Users will sometimes try to skip to fallacies discussion ("yes, yes, demoability bias, I get it") without committing to the numbers. Don't let them. The fallacies are mostly invisible until the time-share data is on the table.
