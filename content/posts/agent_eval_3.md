---
title: "Golden Sets, Judges, and the Eval Loop: Grading AI Agents Continuously"
date: "2026-12-12"
description: "Turn agent traces into verdicts: a small golden set, the right mix of graders, and one eval loop that runs in CI and production."
---

You have the traces. Now what? The previous post covered making an agent observable. This post turns that trace data into a verdict, then into a loop that runs on every change. It is the part that separates a clever demo from a system you trust in production, and it is the final post in the series.

## Start with a golden set, and start small

Every evaluation needs a reference for what "good" looks like. For subjective work, that reference is human-curated. There is no shortcut around it. Before automation can do anything useful, a person has to define the gold standard.

The good news is that you do not need hundreds of examples. Anthropic's guidance, which matches what I have seen, is that 20 to 50 tasks drawn from real failures is plenty to start. In early development each change has a large, obvious effect, so a small sample is enough to detect it. The fastest way to build this set is to mine your own history. For an agent that explains forecast deviations, that means pulling past investigations where an analyst already nailed the root cause. Those become your reference cases. Cover the typical, the edge, and the adversarial. A good test case is one where two domain experts would independently reach the same pass or fail verdict. If they would not, the task is too vague and will just add noise to your metrics.

## Three kinds of judges

Once you have reference cases, you need to score against them. Three grader types, each with a job:

- **Code-based graders.** Deterministic checks. Did the response cite the exact figure $8,333.33? Does the output match the required format? Fast, cheap, reproducible, and the right tool whenever the check does not need language understanding. Use these first.
- **LLM-as-a-judge.** A capable model scores against a rubric. Scalable and good at nuance ("was this explanation clear and grounded?"). The catch: it is non-deterministic and needs calibration against human judgment before you trust it. Prefer pairwise comparison ("is A or B better?") over absolute 1-to-5 scores, which are noisy.
- **Human-in-the-loop.** The gold standard for subjective or high-stakes calls, and the way you calibrate your LLM judges. Expensive and slow, so use it deliberately, not for every run.

One trap to avoid: do not grade the agent's exact path. It is tempting to assert "the agent must call tool A, then B, then C." Agents regularly find valid routes you did not anticipate, and rigid path-matching punishes that creativity. Grade what the agent produced, not the steps it took, and build in partial credit. An agent that identified the right root cause but cited a slightly stale number is better than one that failed outright, and your scores should show that.

## The AWS worked example: AgentCore Evaluations

On AWS, you do not have to build this scoring infrastructure yourself. Amazon Bedrock AgentCore Evaluations (generally available since March 2026) is a managed service that reads the same OpenTelemetry traces covered in the previous post and scores them. The pieces that matter:

**It evaluates at three levels.** Session (did the whole conversation meet the user's goals?), trace (a single request and response), and tool (individual tool calls). This is the practical version of the outside-in idea from the first post. When a score drops, the level tells you whether the problem is planning, response generation, or tool use. An agent can pick the right tool with the right parameters and still synthesize the result into a poor answer, and you only see that when each level is scored on its own.

**It ships 13 built-in evaluators.** Goal Success Rate at the session level. Helpfulness, Correctness, Faithfulness, Coherence, Instruction Following, and others at the trace level. Tool Selection Accuracy and Tool Parameter Accuracy at the tool level. Start with three or four that match your agent's purpose and expand later.

**It supports three scoring approaches.** LLM-as-a-judge (every score comes with written reasoning, not just a number), ground truth (you supply the expected response, the expected tool trajectory, or natural-language assertions about the outcome), and custom code evaluators (an AWS Lambda for deterministic checks). You can mix them in one run.

The evaluator distinctions are worth learning, because they turn scores into diagnosis. Correctness asks if the answer is factually right. Faithfulness asks if it is consistent with the source, so an agent can be faithful to flawed retrieval and still be wrong. Helpfulness asks if the response advanced the user's goal. Response Relevance asks if it answered the question asked, so an agent can answer the wrong question thoroughly. Reading these together tells you where the failure lives. Some evaluators also depend on others: Tool Parameter Accuracy only means something once Tool Selection Accuracy is high, so fix selection first.

## Closing the loop

The point of all this is not a one-time score. It is a loop. AgentCore Evaluations runs in two modes that share the same evaluators, which is the key design choice:

- **On-demand** evaluation for development and CI/CD. Gate a deployment on a quality threshold, run regression tests across builds, and validate a prompt change before it ships.
- **Online** evaluation for production. Continuously sample a configurable fraction of live traffic, score it, and surface results in the same CloudWatch observability dashboard. Because operational dashboards stay green during silent quality failures, this is what catches the rot.

Same evaluators in both modes means what you test in CI is what you monitor in production. Set CloudWatch alarms on the quality metrics so a drop pages someone before it reaches a wide audience. Run at least 10 trials per question, because a single pass tells you what can happen, not what typically happens. Every new failure you find becomes a new test case. That is the flywheel: each turn of the loop makes the next regression harder to ship. AWS extended this in June 2026 with optimization features that turn production traces into recommendations, plus batch evaluations and A/B tests.

## Key takeaways

- Start your golden set with 20 to 50 real cases mined from past work. A test case only counts if two experts would agree on the verdict.
- Use three grader types deliberately: code for deterministic checks, LLM-as-a-judge for nuance (calibrated against humans, scored pairwise), and human review to set the standard.
- Grade the outcome, not the exact path, and give partial credit. Rigid trajectory matching punishes agents for finding valid routes you did not plan.
- On AWS, AgentCore Evaluations scores your existing traces at session, trace, and tool levels with built-in, ground-truth, and code evaluators. Read related evaluators together to diagnose where a failure lives.
- Run the same evaluators on-demand in CI and online in production. Gate deploys, alarm on drift, and turn every new failure into a test case.

## Wrapping the series

Three posts, one argument: evaluation is the engineering work of building a trustworthy agent, not a QA step at the end. Define what good looks like, make the agent observable so you have evidence to judge, then grade it continuously and close the loop. Agents with ambiguous answers, like root-cause analysis, make the golden-set problem genuinely hard, but hard is not the same as optional. Start with 20 cases this week. The flywheel only spins once you give it the first push.

## References

- **Agent Quality** by Meltem Subasioglu, Turan Bulmus, Wafae Bakkali, and Anant Nawalgaria (Google Cloud whitepaper, updated May 2026) — grader types, the golden-set discipline, grading outcomes over paths with partial credit, the LLM-as-a-Judge and Agent-as-a-Judge patterns, and the Agent Quality Flywheel.
- [Build reliable AI agents with Amazon Bedrock AgentCore Evaluations](https://aws.amazon.com/blogs/machine-learning/build-reliable-ai-agents-with-amazon-bedrock-agentcore-evaluations/) by AWS, March 2026 — the session / trace / tool hierarchy, 13 built-in evaluators, ground-truth and online vs on-demand evaluation, and the evaluator distinctions used for diagnosis.
- [Build custom code-based evaluators in Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/build-custom-code-based-evaluators-in-amazon-bedrock-agentcore/) by AWS, 2026 — when deterministic Lambda evaluators beat an LLM judge.
- [Amazon Bedrock AgentCore introduces new optimization capabilities](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-agentcore-new-optimization-capabilities/) by AWS, June 2026 — recommendations, batch evaluations, and A/B tests that close the observe-evaluate-improve loop.
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) by Anthropic Engineering, January 2026 — starting with 20-50 real-failure tasks, grading outputs over paths, pass@k vs pass^k, and calibrating LLM judges against humans.
- [What is AI Agent Evaluation?](https://www.databricks.com/blog/what-is-agent-evaluation) by Databricks — the evaluation maturity model and LLM-as-judge calibration guidance.
