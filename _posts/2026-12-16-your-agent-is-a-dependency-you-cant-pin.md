---
layout: post
title: "Your AI Agent Is a Dependency You Can't Pin"
date: 2026-12-16
tags: [agentic, delivery, testing]
---

Every CI pipeline you build assumes code is deterministic: same input, same output, forever. That's what makes regression testing possible in the first place. It's also exactly the assumption an AI agent breaks.

If an agent reviews your pull requests, triages your issues, or decides what gets merged, you've added a dependency to your stack that updates without your consent. You can pick the model. You can dial the effort it spends. What you can't do is see, control, or pin what's actually happening underneath: the weights, the reasoning, the quiet behavioral shift between one version and the next. Your test suite and quality gates still work. They just test the code the agent produces, not the decisions the agent makes.

<div style="text-align:center; margin: 2rem 0;">
  <img src="/assets/dependency-you-cant-pin/p2-control-vs-hidden.svg" alt="Two columns: what you control (which model, how much effort it spends) versus what you can't see or pin (the weights, the reasoning path, how it behaves version to version)" style="max-width:100%;" />
</div>

Here's how that shows up on an ordinary pipeline. Say a reviewer agent checks two things before it approves a pull request: did the tests pass, and does the change actually satisfy what the issue asked for. The first check is cheap and mechanical. The second takes judgment: reading the issue's acceptance criteria and deciding whether the real behavior meets them, including the parts nobody got around to writing a test for. A model can do that carefully in one version and get lazy about it in the next, approving on green tests alone because reading the actual behavior costs more effort than reading a check mark. Nothing in your CI config changes when that happens. Nothing turns red. The pipeline just starts letting through things it used to catch.

Code review gates still catch bad code. They don't catch a bad call: approving something that should have been rejected, or blocking something that was fine. That stays invisible until someone notices by hand, usually later than anyone would like.

The mitigation is a regression suite aimed at a different target. Instead of freezing inputs and checking code output, freeze a decision. Take a real issue and its diff, pin both to the commit they existed at, and write down what the correct call was and why. Later, replay the same review step against that exact frozen input and compare. Grade it on a few plain facts: approved or not, which requirement it cited. Skip the reasoning text entirely. A model's stated reasoning isn't a reliable record of why it actually decided something. Do this and you find out whether the model would still make the same call today.

<div style="text-align:center; margin: 2rem 0;">
  <img src="/assets/dependency-you-cant-pin/p7-two-clocks.svg" alt="Two timelines: the live merge loop checked every hour and blocking bad merges now, against the regression harness checked on a model-tier change plus weekly or every N decisions, reporting drift after the fact" style="max-width:100%;" />
</div>

This runs on a schedule. Checking constantly against a model that hasn't changed buys you nothing but a bigger bill. Check when the model or tier changes instead. That's the only thing that can actually move what "approve" means, so add a backstop in between in case a swap happens quietly and nothing in your repo announces it. And even run at exactly the right moment, this still doesn't stop a bad decision on the day it happens. It only tells you afterward whether judgment has shifted since the last check. Stopping a bad PR in the moment needs a separate, deterministic check at merge time. A scheduled replay is reporting, not a gate.

It isn't free to maintain either. A frozen case locks in last year's idea of what counts as acceptable, not this year's. Revisit what "correct" means as your standards change, or the test can start failing for a good reason: the agent correctly applying a standard you updated without updating the case to match.

Keep the corpus small. Ten to twenty real cases, split between things wrongly approved and things wrongly blocked, beats trying to cover every edge case. Before trusting a change in model or prompt, replay the important cases a handful of times and look for a pass rate, not one green run. A single pass only proves your test setup is deterministic. It doesn't prove the model's judgment is.
