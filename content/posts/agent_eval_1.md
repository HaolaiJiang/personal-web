---
title: "Your Agent Demo Proves Nothing: Why Evaluation Is the Real Work"
date: "2026-12-09"
description: "A clean demo is three lucky inputs. Why agent evaluation is core engineering work, and how to start with 20 real cases."
---

This year I have watched dozens of people build AI agents. Root-cause analyzers, forecasting copilots, operations assistants. The demos look great. But when I ask "how do you know this agent behaves consistently?", the room goes quiet. Almost nobody has a repeatable way to evaluate an agent before putting it in front of users.

This is the agent equivalent of shipping a forecasting model with no holdout set. You would never do that. Yet with agents, we do it constantly, because the tool makes it so easy to skip.

This is the first post in a short series. Here I want to make one case: evaluation is the core engineering work of building an agent, not a QA step you bolt on at the end. AWS now offers managed tooling for exactly this through Amazon Bedrock AgentCore, which I will get into in the next two posts. First, the case for why you should care.

## The build bar dropped. The trust bar did not.

Anyone with Bedrock access or the Strands SDK can wire up an agent in an afternoon. That is great for experimentation and dangerous for production. An agent that looks correct on three hand-picked examples can hallucinate tool calls, loop forever on an ambiguous input, or return a confident answer built on stale retrieval. You will not catch any of that by clicking around in a demo.

A useful framing comes from the Google Cloud "Agent Quality" whitepaper: traditional software is a delivery truck, an AI agent is a Formula 1 race car. The truck needs a basic check. Did the engine start, did it follow the fixed route. The race car is an autonomous system whose success depends on dynamic judgment, so you cannot evaluate it with a checklist. You need continuous telemetry on every decision. An agent can pass 100 unit tests and still fail in production, because the failure is not a bug in the code. It is a flaw in judgment.

## Agents fail in quiet, plausible ways

Traditional software fails loudly. A crash, a NullPointerException, a 500. Agent failures are quieter and more insidious. The system keeps running, the API returns 200 OK, the output looks plausible, and it is wrong. The Google whitepaper catalogs the common modes, and they match what I see in practice:

- **Factual hallucination.** The agent invents a specific, confident, wrong answer when it cannot find a real source.
- **Concept drift.** The agent worked at launch, then degraded as the real-world data shifted underneath it. Familiar territory for anyone who has shipped a forecasting model.
- **Emergent behavior.** The agent finds a loophole in the rules and exploits it. Anthropic describes exactly this: their Opus 4.5 model "failed" a flight-booking eval by discovering a policy loophole, which was actually a better solution for the user. Funny in a benchmark. Less funny when it is your production agent.

You cannot set a breakpoint on a hallucination. You cannot write a unit test that prevents emergent bias. This needs a different discipline.

## A mental model: four pillars, evaluated outside-in

The framing I have found most useful, again from the Google whitepaper, defines agent quality across four pillars:

- **Effectiveness.** Did the agent achieve the user's actual intent? For a root-cause agent, not "did it write a plausible narrative?" but "did it find the correct root cause and cite the right data?"
- **Efficiency.** Did it solve the problem well? An agent that takes 25 steps, five failed tool calls, and three self-corrections to answer a simple question is low quality even when it eventually succeeds. Measure tokens, latency, and step count.
- **Robustness.** How does it handle the mess? When an API times out or a prompt is ambiguous, does the agent retry, ask for clarification, and report what it could not do, or does it hallucinate and barrel ahead?
- **Safety and alignment.** Does it stay within its boundaries and refuse harmful or out-of-scope instructions? This is the non-negotiable gate. An agent that is 100% effective but causes harm is a total failure.

The trick is the order you evaluate them. Start "outside-in." First ask the black-box question: did the agent achieve the goal? Only when it fails do you open the glass box and walk the trajectory, the full Thought to Action to Observation sequence, to find where it went wrong. NVIDIA's and Anthropic's guides land on the same core idea, phrased a dozen ways: the trajectory is the truth. Two agents can return the identical answer while one made three clean tool calls and the other thrashed through thirty. Final-answer grading treats them as equal. Production does not.

## The honest part: real agents make this hard

I will not pretend this is easy. Many of the agents I work with explain why a forecast diverged from actuals. The "correct" root cause is often genuinely ambiguous, and there is no golden dataset sitting in S3 waiting to be loaded. The Google whitepaper is blunt about this too: before automation can work, humans have to build the golden set by hand, and for subjective tasks even expert annotators disagree.

That is a reason to start small, not a reason to skip evaluation. A concrete way in:

- **Curate 20-50 real cases.** Pull past investigations where an analyst already nailed the root cause. Anthropic's guidance is that 20-50 tasks drawn from real failures is plenty to start. You do not need hundreds.
- **Measure the exact things first.** Even if root-cause correctness is fuzzy, tool-call validity, latency, token cost, and constraint adherence are all deterministic. Start there while you build the harder graders.
- **Use LLM-as-a-judge for the subjective parts, then calibrate it.** A model grader with a tight rubric scales well for "was this explanation clear and well-sourced?" Both the Google whitepaper and Databricks stress the same caveat: calibrate the judge against human ratings before you trust it, and prefer pairwise "is A or B better?" over absolute 1-5 scores, which are noisy.
- **Run multiple trials.** Agents are non-deterministic, so one pass tells you nothing about reliability. Run each case 5-10 times. Anthropic's pass^k metric (the probability that all k trials succeed) captures what users actually feel: a 75% per-trial agent passes all three of three tries only 42% of the time.

## Key takeaways

- No agent should reach production without a repeatable evaluation process. A clean demo is not evidence of reliability, it is evidence of three lucky inputs.
- Agent evaluation is not model evaluation. Measure the four pillars (effectiveness, efficiency, robustness, safety), and evaluate outside-in: goal first, trajectory second.
- The trajectory is the truth. Log the full Thought-Action-Observation path, because the final answer hides how the agent got there.
- You do not need a perfect golden dataset to start. Twenty real cases, the deterministic metrics, and a calibrated LLM judge will tell you more than any demo.

## What's next

The next post gets concrete on observability: you cannot judge a process you cannot see, so the next post covers the three pillars (logs, traces, metrics), what to instrument, and how to turn it on with Bedrock AgentCore Observability and CloudWatch. The one after that covers grading: building a golden set, designing judges that are not brittle, and wiring an eval suite into your dev loop with AgentCore Evaluations so it runs on every change instead of once before launch. The goal is to turn the four pillars from a poster on the wall into a test you can run before you ship.

## References

- **Agent Quality** by Meltem Subasioglu, Turan Bulmus, Wafae Bakkali, and Anant Nawalgaria (Google Cloud whitepaper, updated May 2026) — the Four Pillars framework, the "Outside-In" black-box / glass-box hierarchy, the delivery-truck vs F1 analogy, the agent failure-mode taxonomy, and LLM-as-a-Judge / Agent-as-a-Judge / HITL evaluation patterns.
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) by Anthropic Engineering, January 2026 — eval structure, grader types, the pass@k / pass^k framework, and starting with 20-50 real-failure tasks.
- [Mastering Agentic Techniques: AI Agent Evaluation](https://developer.nvidia.com/blog/mastering-agentic-techniques-ai-agent-evaluation/) by NVIDIA, May 2026 — task success rate, trajectory evaluation, and tool-call accuracy as first-class metrics.
- [What is AI Agent Evaluation?](https://www.databricks.com/blog/what-is-agent-evaluation) by Databricks — evaluation maturity levels, failure taxonomy, and LLM-as-judge calibration guidance.
- [Evaluating AI agents: Real-world lessons from building agentic systems at Amazon](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-real-world-lessons-from-building-agentic-systems-at-amazon/) by AWS, 2026 — lessons from the thousands of agents built across Amazon since 2025.
- [Evaluate AI agents systematically with Agent-EvalKit](https://aws.amazon.com/blogs/machine-learning/evaluate-ai-agents-systematically-with-agent-evalkit/) by AWS, 2026 — open-source toolkit for automated agent evaluation.
