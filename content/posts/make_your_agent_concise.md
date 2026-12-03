---
title: "Make Your Agent Concise: A Paste-In Rule That Cuts Filler Tokens"
date: "2026-12-03"
description: "A paste-in system prompt rule that cuts filler from coding agent replies without making them terse."
---

Ask a coding agent a simple question and you often get this back:

> Sure! I'd be happy to help you with that. The issue you're experiencing is most likely caused by your authentication middleware not properly validating the token expiry. Let me take a look and suggest a fix.

That's 69 tokens. The same answer, trimmed, is 19:

> Bug in auth middleware. Token expiry check uses `<` not `<=`. Fix:

Both examples come from the [caveman](https://github.com/juliusbrussee/caveman) project, and they make the point cleanly. The filler adds nothing. It costs output tokens, fills the context window faster, and makes you read past three sentences of throat-clearing to reach the one that matters. This post covers why that happens, what actually fixes it, and ends with a block you can paste into your agent today.

## Where the filler comes from, and where it doesn't

Verbosity is not a knowledge problem. The model knows the answer. It pads the delivery. Caveman frames this well: the goal is to shrink the mouth, not the brain. Its README reports about 65% fewer output tokens on prose replies and 8.5% on full agentic coding runs, with technical content kept byte-for-byte. Those are the project's self-reported benchmarks, not independently measured, so treat the exact figures as directional. The split is the useful part: prose compresses a lot, but a real coding session is mostly code and tool calls, which are already dense and can't be squeezed. So the savings land on the chatter around the work, which is exactly the part you want gone.

The lever is the system prompt, not the request. [Claude Code output styles](https://code.claude.com/docs/en/output-styles) work by editing the system prompt to change tone and format for every turn, so you set concision once instead of re-typing "be brief" on each prompt. OpenAI's [Codex prompt](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/gpt_5_codex_prompt.md) bakes the same instinct into its defaults: "be very concise," skip heavy formatting for simple confirmations, don't dump files you just wrote, reference paths instead. When the shipped agents already lean this way, adding a short standing instruction pushes yours the rest of the way.

A good concision rule keeps the coding instructions and adds a few more: spend most of the response on the answer, keep caveats short, one sentence before the first tool call, updates only when something changes, and lead the final message with the outcome. That last rule is the one I'd keep above all others. Answer "what happened" first, put supporting detail after, and let the reader stop early.

## The catch: terse prose invites the AI tells

There's a tension in pushing too far. Push an agent to be maximally terse and it drifts toward clipped fragments and the "it's not X, it's Y" reframe, which are the patterns [tropes.fyi](https://tropes.fyi) catalogs as the most recognizable AI writing tells. "New ref each render. Wrap in useMemo." reads fine once. Ten of them in a row reads like a caricature. So concision is not the same as good writing. The aim is to cut filler, not to talk like a telegram. When you write the instruction, tell the agent to drop the padding while keeping normal sentences, and to avoid the negation-and-reveal cadence.

## Interactive vs background: concision is channel-dependent

The rules above miss one case: background and multi-step runs. "One sentence before a tool call" is right when a human is watching a coding session live, where that sentence is a useful progress signal. In a scheduled job or a batch apply, no one is watching, and one sentence per tool call compounds into a stream of "Now I'll... / Checking... / Confirmed..." that bloats the output. Worse, that narration can leak into the delivered result. Text that lands in the artifact, a chat message, or a log line something downstream parses is a correctness problem, not just a verbosity one.

So concision is not one global dial. It depends on the channel. Interactive: a human is present, so a light progress signal earns its place. Background: no human is present, so the run should emit no mid-run narration in its output and return only the result.

One refinement. "Silent" should mean silent in the user-facing output, not a run that leaves no trace at all. A background agent that fails and said nothing is painful to triage, and agents need to stay observable to be evaluated and debugged. Keep the play-by-play, but send it to structured logs or telemetry, not the response. That keeps the deliverable clean and preserves the trace you need to debug a 3 a.m. job.

A technical note worth underlining: suppressing reasoning or thinking tokens does not remove this narration. Reasoning traces and the assistant's visible output are separate channels. You can hide the reasoning and still get "Now I'll check the config" in the response, because that text is normal output, not reasoning. If you want it gone, ban the narration text explicitly.

## The paste-in block

Drop this into your agent's standing context. In Kiro that's a steering file under `.kiro/steering/`. In Claude Code it's `CLAUDE.md` or a custom output style. In Codex or others it's `AGENTS.md`. It works anywhere the agent reads instructions on every turn.

```markdown
## Response style: concise by default

Lead with the answer. Your first sentence says what happened or what
you found. Put supporting detail after it so the reader can stop early.

- Cut filler. No "Sure!", "I'd be happy to help", "Great question".
- Keep caveats and disclaimers to one line. Spend the response on the answer.
- One sentence before a tool call about what you're doing. Updates only
  when you find something important or change direction.
- Don't paste back files you just wrote or full command output. Reference
  paths and summarize the key lines.
- Match length to the task. A yes/no question gets a sentence, not a section.
- In background or multi-step runs, emit no mid-run narration in the output.
  Do the work and return only the result. Send progress to logs, not the response.

Concise means less padding, not fewer words at any cost. Write normal
sentences. Do not talk in clipped fragments. Avoid the "it's not X, it's Y"
reframe and other stock AI phrasings. Never compress code, commands, error
messages, or exact identifiers. Those stay byte-for-byte accurate.
```

The last two lines are the guardrails. They stop the agent from trading clarity for brevity, and they protect the content that has to stay exact.

## Key takeaways

- Verbosity is a delivery problem, not a knowledge one. Fix it in the system prompt, not by nagging per request.
- The savings come from prose, not code. Caveman's own numbers show roughly 65% on prose versus 8.5% on full coding runs, so set expectations on where the win lands.
- "Lead with the outcome" is the single highest-value rule. It lets the reader stop reading as soon as they have what they need.
- Terse is not automatically better. Guard against the clipped, "not X but Y" cadence that reads as an AI tell, and never compress code or identifiers.
- Concision is channel-dependent. Interactive runs can carry a light progress signal. Background runs should emit no narration in the output and route the trace to logs.

## What I'd watch next

Concision rules are cheap to add and easy to over-tune. If your agent starts dropping reasoning you actually wanted, or answering complex design questions in one line, loosen the instruction for that class of task rather than removing it. The goal is fewer wasted tokens, not a quieter agent that leaves out the part you needed.

## References

- [caveman](https://github.com/juliusbrussee/caveman) — Claude Code skill for terse agent replies. Source of the before/after example and the 65% / 8.5% token figures (self-reported).
- [Output styles (Claude Code docs)](https://code.claude.com/docs/en/output-styles) — how a system-prompt edit changes tone and format for every turn.
- [GPT-5 Codex prompt](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/gpt_5_codex_prompt.md) — OpenAI's shipped concision defaults for a coding agent.
- [tropes.fyi](https://tropes.fyi) — catalog of common AI writing tells, including negative parallelism and clipped-fragment patterns.
