---
title: "You Can't Evaluate What You Can't See: Observability for AI Agents"
date: "2026-12-11"
description: "Green dashboards, wrong answers. How logs, traces, and metrics make an agent's decisions visible enough to evaluate."
---

The most dangerous agent failures are the quiet ones. Your latency is green, your error rate is near zero, every API call returns 200 OK, and the agent is calmly giving users wrong answers. Nobody gets paged, because nothing crashed. The quality just rotted.

This is the second post in a series on agent evaluation. The first post made the case that evaluation is the core work of building an agent, and introduced the four pillars: effectiveness, efficiency, robustness, and safety. This post is about the thing that has to come first. You cannot judge a process you cannot see. Before you can grade an agent, you have to make its decisions observable.

## Monitoring tells you it is running. Observability tells you if it is thinking.

Traditional monitoring answers a checklist question: is the service up, is latency acceptable, what is the error rate? That is necessary and not sufficient for an agent. An agent can be perfectly healthy by every operational metric and still be making bad decisions, because its failures live in its judgment, not its uptime.

The Google Cloud "Agent Quality" whitepaper has a good analogy for this. Traditional software is a line cook following a laminated recipe card. You verify the steps. An AI agent is a chef in a mystery-box challenge, handed a goal and a basket of tools with no single correct recipe. To judge the chef, you do not just taste the final dish. You want to see the reasoning: why pair these ingredients, how did they adapt when an ingredient ran out. For agents, that means capturing the full decision trail, not just the final answer.

## The three pillars: logs, traces, metrics

Observability for agents rests on three kinds of evidence. Each answers a different question.

**Logs are the agent's diary.** Timestamped, immutable records of discrete events. "At 10:01:32 I was asked a question. At 10:01:33 I decided to call the get_forecast_deviation tool." A structured JSON log is the standard, and it should capture the prompt and response pair, the intermediate reasoning, the tool calls with their inputs and outputs, and any state changes. One pattern worth adopting: log the agent's intent before an action and the outcome after. That single habit makes it obvious whether the agent failed an attempt or deliberately chose not to act.

**Traces are the narrative thread.** If logs are individual clues, a trace is the string connecting them into a story. A trace follows one task from the user's query to the final answer, stitching together the individual operations (called spans) into an end-to-end view. Traces reveal the causal chain. Isolated logs might show "RAG search failed" and "response failed validation." A trace shows the actual story: user query, then RAG search returned nothing, then a tool was called with a null argument, then the model got confused by the bad tool output, then it produced a wrong answer. The root cause becomes obvious instead of a guessing game.

**Metrics are the scorecard.** Aggregated numbers derived from the logs and traces over time. Split them in two, because two different teams care about two different things:

- **System metrics** are the vital signs. P50 and P99 latency, error rate, tokens per task, API cost per run, task completion rate, tool usage frequency. These are for whoever keeps the service alive.
- **Quality metrics** are second-order. Correctness, trajectory adherence, helpfulness, hallucination rate. These need a judgment layer on top of the raw data (a golden set or an LLM judge, which is the next post). They tell you whether the agent is getting smarter or dumber, which a latency chart never will.

The trap is shipping only the first kind. Operational dashboards stay green while the quality dashboard, if you had one, would be flashing red.

## The AWS worked example: AgentCore Observability

The principles above are vendor-neutral. Here is how they land if you build on AWS.

Amazon Bedrock AgentCore Observability gives you a CloudWatch "GenAI Observability" dashboard with telemetry for session count, latency, duration, token usage, and error rates out of the box. If you host your agent on AgentCore Runtime, a set of session-level metrics is generated automatically with no code changes. AgentCore Runtime supports any framework, including Strands Agents, LangGraph, and CrewAI, so you are not locked into one agent library.

For the full picture (the spans and traces, not just the headline metrics), you instrument your code with the AWS Distro for OpenTelemetry (ADOT) SDK. OpenTelemetry is the open standard here, and AgentCore uses the generative AI semantic conventions that extend it with fields for prompts, completions, and tool calls. Two practical notes from the AWS docs: enable CloudWatch Transaction Search before you start, and if your agent runs outside AgentCore (on Lambda, EKS, or on-prem) you can still pipe its OpenTelemetry traces into the same CloudWatch dashboard for one unified view.

Building on OpenTelemetry rather than a proprietary format is the part that pays off later. It is the same trace data that evaluation tooling reads, so instrumenting once gives you both observability and the input to grading.

## Two tradeoffs you will hit

**Granularity versus cost.** Capturing detailed traces for every production request gets expensive and adds latency. The standard answer is dynamic sampling: high-detail DEBUG logging in development, then in production set a lower default level and sample. A common split is to trace 100% of errors but only 10% of successful requests. You keep full diagnostic detail on every failure without drowning your pipeline or your bill.

**Visibility versus privacy.** User inputs captured in logs and traces often contain personally identifiable information. PII scrubbing has to be part of the logging pipeline before data is stored, not an afterthought. For agents touching operational or customer data, treat this as a hard requirement and check your organization's data-handling rules for that data class before you turn on broad trace capture.

## Key takeaways

- Monitoring confirms the agent is running. Observability shows whether it is reasoning well. You need both, and most teams ship only the first.
- Instrument the three pillars: structured JSON logs (diary), end-to-end traces with spans (narrative), and metrics split into system vital signs and quality scores.
- Log intent before an action and outcome after. It is the cheapest way to tell a failed attempt apart from a deliberate decision.
- On AWS, AgentCore Observability gives you a CloudWatch dashboard for free on Runtime-hosted agents, and ADOT instrumentation gives you the full traces. Build on OpenTelemetry, because the same traces feed evaluation later.
- Sample aggressively (100% of errors, a fraction of successes) and scrub PII in the pipeline, not after.

## What's next

The next post is where the trace data starts earning its keep. I will cover building a golden set from real cases, designing graders that are not brittle, and wiring it all into a CI loop with Bedrock AgentCore Evaluations: its session, trace, and tool-level evaluators, LLM-as-a-judge with ground truth, and the online versus on-demand split that lets you gate deployments and monitor production with the same scoring logic.

## References

- **Agent Quality** by Meltem Subasioglu, Turan Bulmus, Wafae Bakkali, and Anant Nawalgaria (Google Cloud whitepaper, updated May 2026) — the three pillars of observability, the line-cook vs chef analogy, the System vs Quality metrics split, the intent-before / outcome-after logging pattern, and the dynamic sampling guidance.
- [Observe your agent applications on Amazon Bedrock AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html) — real-time CloudWatch dashboards and telemetry for session count, latency, duration, token usage, and error rates.
- [Getting started with AgentCore observability in CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AgentCore-GettingStarted.html) — built-in metrics, ADOT SDK instrumentation, Transaction Search, and observability for non-AgentCore hosted agents.
- [Build reliable AI agents with Amazon Bedrock AgentCore Evaluations](https://aws.amazon.com/blogs/machine-learning/build-reliable-ai-agents-with-amazon-bedrock-agentcore-evaluations/) by AWS, March 2026 — OpenTelemetry generative AI semantic conventions and the session / trace / span hierarchy that connects observability to evaluation.
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) by Anthropic Engineering, January 2026 — why reading transcripts and traces is essential, and how production monitoring complements automated evaluation.
