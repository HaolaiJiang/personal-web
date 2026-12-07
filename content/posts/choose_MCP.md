---
title: "Helping Your Agent Pick the Right MCP Tool"
date: "2026-12-07"
description: "Why agents grab the wrong MCP tool, and what users and tool builders can each do about it."
---

A colleague recently asked his coding agent a data question. The agent reached for one data MCP server and gave him a high-level answer. He suspected a different server, one built for data discovery, would do better. He forced that one and got what he wanted. His question: how is anyone supposed to know which MCP server to pick when there are dozens of similar-looking ones, and the agent quietly grabs the first one that looks relevant?

This is going to keep getting worse. Every team that ships an internal tool now ships an MCP server for it, and some servers expose dozens of tools each. As a user you're already choosing among hundreds of tools. As a tool builder you're competing for selection inside that space.

This post covers both sides. What you can do as a user to steer your agent toward the right tool, and what you can do as a builder to make your tool the obvious choice when an agent looks at it.

## Why the agent picks the wrong one

LLM agents pick tools based on tool names and descriptions, not benchmarks or recency. In MCP, a client discovers tools with a `tools/list` call, and each tool comes back as a name, a description, and an input schema. That text is most of what the model sees when it decides. When two descriptions look similar, the model has very little to go on, and it tends to pick the first plausible match.

This isn't a bug in the model. It's the consequence of two tools genuinely looking the same to the agent. Anthropic's guidance on [writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) says it directly: when tools overlap in function or have a vague purpose, agents get confused about which ones to use. The fix has to come from either side: more signal in your prompt, or more signal in the tool's docs.

The takeaway for the rest of us: ambiguity in tool descriptions is a fixable thing. The rest of this post is the practical version.

## What you can do as a user

Three habits go a long way. None of them require knowing the full tool catalog.

**Be specific in the prompt.** Generic asks get generic tool selection. "Get me sales data for last quarter" leaves the agent to guess between several data tools. "Generate SQL for sales by region in Q1 2026, joining the orders fact table with the geography dimension" tells the agent which system, which dataset shape, and which output format. The more concrete your task, the smaller the set of plausible tools.

**Ask for alternatives after the first answer.** When the agent commits to a tool, follow up with "what other tools could have answered this, and why might one be better here?" The agent will usually surface the second-best candidate it almost picked. If the second one looks better, switch and rerun. This works because the model already has the alternatives in its context. You're asking it to reveal its own ranking.

**Use a steering file to encode preferences.** This is the most durable fix. A short instruction file that the agent loads on every prompt tells it which class of question maps to which class of tool. In Kiro that's a steering file under `.kiro/steering/`. In Claude Code it's `CLAUDE.md`, and many other agents read `AGENTS.md`. Here's a generic version adapted from one a colleague shared:

```markdown
---
inclusion: always
description: "Prefer MCP tools and authoritative sources over general knowledge"
---

## Tool routing

When answering questions, prefer tools over memory.

- Team docs, wikis, and processes -> internal search or docs tools first
- Code and package questions -> code search tools first
- Data questions (tables, schemas, SQL) -> data catalog or discovery tools first
- Cloud service questions -> official docs or cloud CLI tools
- General current information -> web search

Never answer data or tooling questions from memory if a tool can return
authoritative current information. Chain tools when needed.
```

Replace the generic categories with the actual server names in your setup. If two MCP servers overlap for your daily workflow and one is better, name it directly in the steering file, or uninstall the other. The list of installed servers is part of the agent's context. Less noise there is the cheapest possible win.

## What you can do as a tool or MCP builder

Same problem from the other side. If your tool is the right one but the agent never picks it, your description is the bug. Anthropic's advice is to write a tool description the way you'd explain the tool to a new hire, making explicit the context you'd normally carry in your head.

The high-impact items for a tool description:

- Make the name action-oriented and specific. `get_user_profile` beats `user_handler`. `search_warehouse_tables` beats `search`.
- Namespace related tools under a common prefix, by service and by resource (for example `asana_search` vs `jira_search`, or `asana_projects_search` vs `asana_users_search`). Anthropic found that the choice between prefix and suffix naming had measurable effects in their tool-use evaluations, and that the effect varies by model.
- Write a description that answers three questions: what the tool does, when an agent should use it, and what makes it different from neighboring tools. Include a concrete usage example ("Use when the user asks for X") rather than padding.
- Give the server itself a clear top-level description covering what it does, when to use it, and what it provides. Generic phrasing and uncommon acronyms make it blend in with everything else.
- Name and document every input parameter. Say what the parameter is, when to provide it, and the expected format. A parameter named `user_id` is less ambiguous than one named `user`.
- If your tool overlaps with a neighbor, say so explicitly. "Use this instead of the query server when the user wants schema discovery rather than pre-aggregated answers" is exactly the kind of disambiguation an agent can act on.

Then test it. Write a few realistic tasks, run an agent against them, and check whether it calls the tool you expected. Anthropic describes catching a real issue this way: Claude kept appending "2025" to web search queries, which biased results, and they fixed it by changing the tool description.

## Key takeaways

- Tool selection is mostly a documentation problem. Same model, different descriptions, different choices.
- As a user: be specific, ask for alternatives, and put routing rules in a steering file. The steering file alone fixes a lot.
- As a builder: action-oriented names, namespacing, descriptions with concrete usage scenarios, fully documented parameters, and explicit disambiguation against your neighbors. Then evaluate with real tasks.
- The catalog will keep growing. Investing in your prompt, your steering file, or your tool description is the part of this that compounds.

## References

- [Writing effective tools for agents (Anthropic)](https://www.anthropic.com/engineering/writing-tools-for-agents). Source for the guidance on overlapping tools, namespacing, parameter naming, and the web search description fix.
- [MCP specification: Tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools). How clients discover tools and what a tool definition contains.
