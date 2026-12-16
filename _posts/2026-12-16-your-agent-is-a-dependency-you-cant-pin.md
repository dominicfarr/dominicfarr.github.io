---
layout: post
title: "Your AI Agent Is a Dependency You Can't Pin"
date: 2026-12-16
tags: [agentic, delivery, testing]
---

Every CI pipeline you build assumes code is deterministic: same input, same output, forever. That's what makes regression testing possible in the first place. It's also exactly the assumption an AI agent breaks.

If an agent reviews your pull requests, triages your issues, or decides what gets merged, you've quietly added a dependency to your stack that updates without your consent. You can pick the model. You can dial the effort it spends. What you can't do is see, control, or pin what's actually happening underneath: the weights, the reasoning, the quiet behavioral shift between one version and the next. Your test suite and quality gates still work. They just test the code the agent produces, not the decisions the agent makes.

<div style="text-align:center; margin: 2rem 0;">
  <img src="/assets/dependency-you-cant-pin/p2-control-vs-hidden.svg" alt="Two columns: what you control (which model, how much effort it spends) versus what you can't see or pin (the weights, the reasoning path, how it behaves version to version)" style="max-width:100%;" />
</div>

Of course, a blog post isn't a blog post without some real-world pain, so here's ours. One pull request closed an issue while its own notes admitted the core feature wasn't built. The acceptance criteria were listed, explicitly, as not covered. It merged anyway, on green tests. Months later a different PR hit the same kind of wall: it couldn't verify the real build locally. This one did the opposite. It said so, listed exactly what a human needed to check, and waited. Same category of risk, opposite outcome, and nothing in the test suite would have told us which one we'd get next time.

<div style="text-align:center; margin: 2rem 0;">
  <img src="/assets/dependency-you-cant-pin/p3-pr-contrast.svg" alt="Two cards contrasted: PR A admitted the core feature wasn't built and shipped anyway on green tests, closing the issue without a real feature; PR B admitted it couldn't verify locally, listed manual checks, waited for a human, and was verified before merging" style="max-width:100%;" />
</div>

Code review gates catch bad code. They don't catch a bad call: approving something that should've been rejected, or the other way round. That stays invisible until it's already shipped and someone catches it by hand, usually too late to feel good about.

The fix looks like an ordinary regression suite, aimed at a different target on purpose. Instead of freezing inputs and checking code output, freeze a real decision: pin an old issue and its actual diff to the commit it existed at, write down what the correct call was and why, and you have a test case for judgment instead of logic. It's still after the fact. Running it doesn't stop a bad call in the moment any more than the first miss did. What it buys you is a way to catch the same mistake happening twice, instead of only ever finding out once.

Replay that frozen case through the same review step later, whether that's after a model-tier change or on a periodic backstop in between, and compare. The trap is grading it with another model: that just swaps one unverifiable judgment for another. Grade on the few facts that actually matter: approved or not, which gap it did or didn't flag. Skip the reasoning text. It was never a reliable record of why the decision happened in the first place.

That cadence is worth defending, because it looks wrong on first read. We've mostly shifted left as an industry, so running anything less than continuously can feel like negligence, and if the thing being protected against were a single bad PR, it would be. But a single bad PR is exactly what the live, in-the-loop check at merge time is for, not the harness. What the harness watches for is slower: whether the model's general judgment has moved since you last checked, and that only changes in discrete jumps, when the model behind a tier gets swapped, not continuously. Our own pipeline assigns work by tier, cheapest, standard, most capable, rather than a pinned model snapshot, so the model actually serving a tier can change with nothing in the repo to hang a trigger on. Checking hourly against an unchanged model buys nothing but a bigger bill. Where we'd been sloppy was the backstop itself: "monthly" was a guess at how often that silent swap happens, not a measured one, and given the stakes, every merge produced in the gap, it was too loose a guess. On a model-tier change stays mandatory. The calendar backstop moves to weekly, or better, every N production decisions, so a busy stretch doesn't quietly outrun a quiet one.

<div style="text-align:center; margin: 2rem 0;">
  <img src="/assets/dependency-you-cant-pin/p7-two-clocks.svg" alt="Two timelines: the live merge loop checked every hour and blocking bad merges now, against the regression harness checked on a model-tier change plus weekly or every N decisions, reporting drift after the fact" style="max-width:100%;" />
</div>

None of this prevents a bad decision in the moment, for the reason above: a scheduled replay tells you about drift after it's already happened. If a model is about to approve a PR against unmet acceptance criteria, you still need a deterministic, in-the-loop check at merge time, not a periodic report. And it isn't free to maintain. A frozen case locks in last year's architecture and risk tolerance, not this year's, so expectations rot if nobody revisits them as standards move.

Closing those gaps: keep the corpus small and adversarial rather than exhaustive. Ten to twenty real misses, split between false approvals and false escalations, beats an attempt to cover every edge case. Grade each on boolean, structured facts: blocked, requested changes, escalated, and which specific requirement it cited. Never on chain-of-thought or tone. Before promoting any prompt, model, or tool change, replay the critical cases three to five times and require a pass rate, not one green run. Treat a repeated, confirmed drift as a promotion candidate. If a frozen case keeps failing the same way, that belongs in the live workflow as a hard rule, not as a case you keep rerunning forever.
