---
title: "Prompt Engineering, RAG, and Fine-Tuning: Which One, and When"
date: "2026-12-08"
description: "Three levers that change different things: when to reach for prompting, RAG, or fine-tuning, and in what order."
---

Teams building with large language models keep asking the same question: should we use prompt engineering, RAG, or fine-tuning? It is the wrong question. These are not three competing options where one wins. They are three levers that change different things, cost different amounts, and stack on top of each other. The useful question is which to reach for first, and when the cheaper one has run out.

This post walks through all three with one running example. It is a hypothetical scenario, made up to illustrate the techniques, not a description of a real system: triaging the free-text exception notes a delivery associate leaves when a large item delivery does not go to plan. Think of a stream of notes like "Couldn't get the sofa up the stairwell, too narrow" or "Treadmill box crushed on one side, customer declined." We want structured categories (access blocked, item damaged, customer unavailable) so ops can route them without a human reading each one. Easy to state, and a good lens for all three techniques, because each solves a different part of the problem.

## Prompt engineering: start here, always

Prompt engineering is shaping the instructions and examples you send the model. No training, no new infrastructure. You write text, test it, and iterate.

For the triage task, a first prompt looks like this:

```
Classify a delivery exception note into exactly one category:
ACCESS_BLOCKED, ITEM_DAMAGED, CUSTOMER_UNAVAILABLE, WRONG_ADDRESS, REFUSED.
Return only the category name.

Note: "Couldn't get the sofa up the stairwell, too narrow."
Category: ACCESS_BLOCKED

Note: "{new note here}"
Category:
```

Three moves cover most of the gains. Describe the task as if briefing a new hire on their first day. Show a few diverse examples, including the tricky ones (few-shot prompting). For harder reasoning, ask the model to think step by step before it answers. Anthropic reported helping a Fortune 500 company raise a customer chatbot's accuracy by 20% through prompt engineering alone, with no change to the underlying model ([Anthropic, Feb 2024](https://www.anthropic.com/news/prompt-engineering-for-business-performance)).

When is prompt engineering enough? More often than people expect. It is the fastest and cheapest lever, asks the least expertise, and current models follow clear instructions well. Exhaust it before reaching for anything heavier.

What it cannot do: teach the model facts it never saw, such as your internal return policy or this week's catalog. And at high volume, the examples you paste into every call add token cost and latency on every request.

## RAG: when the model needs knowledge it does not have

Retrieval-Augmented Generation (RAG) gives the model the right background knowledge at the moment it answers. You keep your documents in a searchable store, find the chunks relevant to the question, and paste them into the prompt before the model responds ([Anthropic, Sep 2024](https://www.anthropic.com/engineering/contextual-retrieval)).

In our example, suppose a support agent asks "What is the return process for a damaged XL appliance?" The model never read your company's standard operating procedures, so on its own it will guess. With RAG, you retrieve the relevant SOP passage and hand it to the model alongside the question. The answer is now grounded in your document, not the model's imagination.

A useful rule before building anything: if your whole knowledge base fits in roughly 200,000 tokens (about 500 pages), skip RAG and put it all in the prompt ([Anthropic, Sep 2024](https://www.anthropic.com/engineering/contextual-retrieval)). RAG earns its complexity only once the knowledge base is too big to fit.

The classic RAG failure is that a chunk loses its context when you slice the document. A passage reading "the company's revenue grew by 3% over the previous quarter" does not say which company or which quarter, so it is hard to retrieve correctly. Contextual Retrieval fixes this by prepending a short, model-generated description to each chunk before indexing. In Anthropic's tests, contextual embeddings cut the top-20 retrieval failure rate by 35% (from 5.7% to 3.7%), adding contextual BM25 took it to a 49% reduction (to 2.9%), and adding a reranking step reached a 67% reduction (to 1.9%) ([Anthropic, Sep 2024](https://www.anthropic.com/engineering/contextual-retrieval)). The one-time cost to contextualize chunks was about $1.02 per million document tokens with prompt caching. On AWS, [Amazon Bedrock Knowledge Bases](https://aws.amazon.com/blogs/machine-learning/contextual-retrieval-in-anthropic-using-amazon-bedrock-knowledge-bases/) supports this same pattern through custom chunking, so you do not build the pipeline from scratch.

RAG asks more than prompting: an embedding model, a vector store, a retrieval step, and evaluation to confirm you pull the right chunks. Medium effort, medium expertise. What it does not change is the model's behavior or format. The model still answers the way it always did, just with better facts in front of it.

## Fine-tuning: when you have data and need consistency at scale

Fine-tuning changes the model's weights so it learns your task from examples. Training all the weights of a large model is expensive and usually impractical, so the common approach is LoRA (Low-Rank Adaptation): freeze the base model and train a small adapter on top. The adapter file is often a few hundred megabytes, easy to version, share, and swap in and out ([Stanford RCpedia, Nov 2025](https://rcpedia.stanford.edu/blog/2025/11/07/fine-tuning-open-source-models/)).

You fine-tune by showing the model many input-output pairs. For a single-turn task like ours, the data is a JSONL file with one example per line:

```json
{"prompt": "Classify this note.\nNote: \"Couldn't get the sofa up the stairwell\"\nCategory:", "completion": " ACCESS_BLOCKED"}
```

For multi-turn or chat-style tasks, providers expect the ChatML format with system, user, and assistant roles ([Alibaba Cloud Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-generation-model-tuning)). Either way, the principle holds: your data must connect inputs clearly to the outputs you want.

A concrete result shows what fine-tuning buys you. A Stanford team fine-tuned Qwen3-8B with a LoRA adapter (rank 32) on a 10-class Reddit classification task using 98,000 training examples and 5,000 held-out test examples. The base model scored 0.41 accuracy. The fine-tuned adapter scored 0.78, nearly double, for under $5 in training cost ([Stanford RCpedia, Nov 2025](https://rcpedia.stanford.edu/blog/2025/11/07/fine-tuning-open-source-models/)). That is the case for fine-tuning a small open-source model: large accuracy gains, low cost, and an adapter you can host yourself.

Two cautions from the same experiment. First, a plain Random Forest on TF-IDF features hit 0.72 on the identical test set, trained in about three minutes for no GPU cost. Fine-tuned LLMs win when the task needs semantic understanding, not when simple word patterns already separate the classes. Always compare against a cheap baseline before spending on training. Second, fine-tuning needs data. Alibaba recommends at least 1,000 high-quality examples for supervised fine-tuning and advises trying RAG first, then fine-tuning once you have collected enough labeled data ([Alibaba Cloud Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-generation-model-tuning)).

On expertise: managed LoRA services (Alibaba Model Studio, Together AI, Amazon Bedrock) have lowered the bar. The hard part is no longer the training run, it is producing a clean, well-labeled dataset and understanding a few knobs like adapter rank, epochs, and learning rate. Call it medium-to-high effort, with the labeled data being the real work.

## The order that usually works

The three levers map to a simple progression. Start cheap, escalate only when the cheaper lever runs out.

| Lever | What it changes | Reach for it when | Effort and cost | Expertise |
|-------|-----------------|-------------------|-----------------|-----------|
| Prompt engineering | The instructions and examples you send | Always start here. Output is close but inconsistent | Minutes to hours, near $0 | Low |
| RAG | The knowledge the model sees at runtime | The model lacks facts it needs (policies, catalog, recent data) | Days. Embeddings, a vector store, retrieval | Medium |
| Fine-tuning | The model's weights, via a small adapter | You have labeled data and need consistent format, lower latency, or lower per-call cost at volume | Data labeling plus a training run. Roughly $5 to $100 compute in the examples above | Medium to high |

They also compose. A common production pattern is to fine-tune a model for tone, format, and consistency, then use RAG to inject the knowledge that changes day to day. Alibaba calls this out directly: fine-tune for how the model talks, retrieve for what it needs to know ([Alibaba Cloud Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-generation-model-tuning)). For our triage example that might mean a fine-tuned classifier for the categories, plus RAG over the SOP library for the follow-up question of what to do about each one.

## Nothing here guarantees behavior

It is worth saying plainly, because the temptation is to treat fine-tuning as a way to lock the model down. None of these three levers guarantees an LLM's output. Prompt engineering steers it, RAG grounds it, and fine-tuning specializes it, but each is a shift in probability, not a contract. The Stanford fine-tune still missed 22% of the time. Treating context as a finite resource, where you feed the model the smallest set of high-signal tokens for the job, is the underlying skill across all three ([Anthropic, Sep 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)).

What actually gives you confidence is a separate layer: an evaluation set of hand-labeled examples with expected outputs, run on every change, plus guardrails for the cases that matter (format checks, a human in the loop above a risk threshold). Build the eval set before you reach for any lever. It is the only way to know whether the lever you pulled helped.

## Key takeaways

- Prompt engineering, RAG, and fine-tuning are not alternatives. They change the instructions, the knowledge, and the weights respectively. Reach for them in that order and stop when the cheaper one is good enough.
- Prompt engineering is the first and cheapest lever and is enough more often than people assume. Anthropic moved a Fortune 500 chatbot's accuracy up 20% with prompting alone.
- Use RAG when the model lacks facts it needs. If your knowledge base fits in about 200,000 tokens, skip RAG and put it in the prompt. Contextual Retrieval cut retrieval failures by 49%, and 67% with reranking.
- Fine-tune when you have labeled data and need consistency, lower latency, or lower cost at volume. A Qwen3-8B LoRA fine-tune went from 0.41 to 0.78 accuracy for under $5, but a Random Forest baseline hit 0.72 for free. Check the cheap baseline first.
- None of these guarantees behavior. An evaluation set and guardrails are what give you confidence, not the lever itself.

## References

- [Prompt engineering for business performance](https://www.anthropic.com/news/prompt-engineering-for-business-performance) (Anthropic, Feb 2024) — step-by-step, few-shot, and prompt chaining techniques, plus the Fortune 500 chatbot case study and the 20% accuracy figure.
- [Anthropic's prompt engineering interactive tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) — hands-on course covering prompt structure, few-shot examples, and avoiding hallucinations.
- [Introducing Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) (Anthropic, Sep 2024) — RAG primer, the 200,000-token rule, and the 35% / 49% / 67% retrieval-failure reduction numbers.
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic, Sep 2025) — context as a finite resource and the "smallest set of high-signal tokens" framing.
- [Contextual retrieval in Anthropic using Amazon Bedrock Knowledge Bases](https://aws.amazon.com/blogs/machine-learning/contextual-retrieval-in-anthropic-using-amazon-bedrock-knowledge-bases/) (AWS, Jun 2025) — implementing contextual retrieval on Bedrock with custom chunking and RAGAS evaluation.
- [Fine-Tuning Open Source Models](https://rcpedia.stanford.edu/blog/2025/11/07/fine-tuning-open-source-models/) (Stanford RCpedia, Nov 2025) — LoRA explained, the Qwen3-8B 0.41 to 0.78 result for under $5, GPT-4.1 mini comparison, and the Random Forest baseline at 0.72.
- [Fine-tune Qwen in Alibaba Cloud Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-generation-model-tuning) — ChatML data format, the 1,000-example minimum, LoRA vs full-parameter training, and the "try RAG first, then fine-tune" guidance.
- [Effective context engineering for AI agents (contextual retrieval cookbook)](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide) — runnable contextual embeddings implementation referenced by the Anthropic posts.
