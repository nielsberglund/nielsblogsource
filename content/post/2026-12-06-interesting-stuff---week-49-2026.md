---
type: post
layout: "post"
title: Interesting Stuff - Week 49, 2026
author: nielsb
date: 2026-12-06T07:44:33+02:00
comments: true
highlight: true
draft: false
image: "/images/banner/posts/wrup-49-26.jpg"
thumbnail: "/images/thumbnails/posts/wrup-49-26.jpg"
categories:
  - roundup
tags:
  - Generative AI
  - AI Agents
  - Agent Harnesses
  - Claude Code
  - Anthropic
  - Claude Agent SDK
  - .NET Conf
  - Claude Certified Architect
description: "Week 49 roundup: the Bitter Lesson comes for agent harnesses, own the contract around OpenAI Decisions in .NET, and how to pick an AI agent framework in 2026."
---

**This week's theme is "who gets to decide?"** A new paper called Freehand argues that frontier models do better, cheaper and faster when the harness stops making decisions for them: one shell, a memory file, a cost meter, and that's it. It beats Claude Code, Codex and Gemini CLI on their own models, which is a sentence I didn't expect to write on a Sunday morning.

The same question shows up at a smaller scale in .NET, where Ali Süleyman Topuz wraps OpenAI's new Decisions API in an interface he owns, so the vendor never gets to decide his routing policy. And for anyone still choosing an agent framework, there's a practical guide to eight of them. Grab a coffee, and let's dive in. The WIND section is short and a little wistful this week.

<!--more-->

---

## Generative AI

* [**OpenAI Decisions in .NET, and the Local Fallback I Would Keep Anyway**][1]. Ali Süleyman Topuz looks at **OpenAI Decisions**, the new "decision model" endpoint that answers a narrow question with a probability instead of prose, and how a .NET developer should actually use it. His starting point is Mikhail Petrusheuski's sample, which uses the `OpenAI` 2.15.0 NuGet package (Decisions is still marked experimental behind `OPENAI001`) to route incidents: a probability of 0.85 or higher goes to urgent response, 0.35 to 0.85 goes to human review, and anything lower goes to the normal queue. A refusal or a failed call also goes to a human. Ali likes the shape, but argues that this is exactly why application code shouldn't depend on it directly. If your contract is an experimental type in one vendor's SDK, every call site breaks when it's renamed, and trying Jev, Parallel or a local model means editing call sites instead of swapping an implementation.

  So he owns the contract: an `IDecisionRouter` interface, a closed record hierarchy for the result (`Yes`, `No`, `Uncertain`, `Refused`, `Failed`), and a `DecisionBand` with two thresholds instead of a single cut-off, because near the line is exactly where a model's number is least trustworthy. The OpenAI implementation is quarantined in one file, and a local fallback built on **Microsoft.Extensions.AI**, `IChatClient` and **Ollama** with JSON-schema structured output sits behind it, with a deliberately wider band because a local model's "confidence" is self-reported rather than calibrated. The fallback only kicks in on `Failed`, never on `Refused` or `Uncertain`, because asking a second model until one agrees "is how you launder a 'no' into a 'yes'." He also wants one question answered before shipping: is the probability stable across repeated calls? If the same incident comes back as 0.83 and then 0.87, a threshold at 0.85 is "a random number generator with a nice name."

  Here's what strikes me: this is a good software architecture post that happens to be about AI. Ports and adapters, an explicit result type for failure, policy in configuration, and a human queue for the cases you can't decide automatically: that's all classic stuff, and it applies just as well to calling a decision model as to calling a payment gateway. I also appreciate the honesty: Ali says up front that he hasn't run the code against the live API and labels every number by whose it is. That's the standard I'd like to see in more AI writing.

---

* [**8 AI Agent Frameworks Every Developer Should Explore in 2026**][2]. In this post, AI & Beyond starts with a confession many of us will recognise: a whole weekend spent choosing an agent framework, twelve browser tabs, a spreadsheet, and zero working code. The useful idea is that frameworks differ mainly in *what drives execution*: **LangGraph** runs a graph you define (nodes, edges, shared state, checkpointing and human-in-the-loop), **CrewAI** runs a task list assigned to roles, and AutoGen-style frameworks run a conversation between agents. That one design choice shapes how you debug, add approvals and scale to production.

  From there, the post covers eight options, each with an honest downside. **Microsoft Agent Framework** is the successor to AutoGen and Semantic Kernel, with graph workflows, MCP support and OpenTelemetry, and is at 1.0 for Python and .NET. The **OpenAI Agents SDK** offers minimal abstraction and clean handoffs. The **Claude Agent SDK** brings the capabilities behind Claude Code (file tools, command execution, subagents, MCP and fine-grained permissions) to agents that "read, write, and run things like a developer would". **Google ADK** is code-first and multi-language, **Pydantic AI** is about validated, typed outputs, and **Mastra** is the TypeScript-native choice. The decision comes down to three questions: what's your language and cloud, how much control do you need, and what does your agent actually do?

  The best advice is at the end: build the same small agent with two frameworks, compare them, and remember you may not need a framework at all. I'd underline that last point, especially after reading the Freehand paper below. If a frontier model does better with just a shell than with twenty tools, the case for a heavy orchestration framework on a simple task gets weaker every quarter. For .NET shops, Microsoft Agent Framework is the obvious starting point, but the Claude Agent SDK is the one I'd try for anything that touches files and repos.

---

* [**Freehand: The Bitter Lesson Comes to Agent Harnesses**][3]. This post by Zezi Zeng, Yuke Zhao, Yifan Yang and colleagues (with the code published under Microsoft's GitHub, from a team that includes Microsoft Research Asia) is the paper I'll be thinking about over the holidays. Rich Sutton's **Bitter Lesson** says that knowledge we build into AI systems helps at first and is then outgrown by general methods, and the authors argue it has now come for **agent harnesses**. Mainstream harnesses make three kinds of decisions before the model has seen the task: *strategy* (prompts that prescribe workflows, plus runtime reminders), *execution* (fixed tool suites and command timeouts) and *memory* (compaction triggered at a fixed context threshold). They audited eight harnesses; Codex carries a ~15.1K-token static prefix and 23 tools, **Claude Code** ~8.5K tokens and 22 tools, and Gemini CLI mandates a research, strategy, execution lifecycle. For weaker models, these presets are a crutch. For frontier models, they become a cage.

  **Freehand** is built on one rule: "give the model a shell, its own memory, and a meter, and let it decide everything else." That means a ~200-word prompt that describes the runtime but prescribes no workflow, a single `bash(command, timeout_s?)` tool where the model sets its own timeouts, the conversation history exposed as an editable `transcript.json` the model can prune, condense or even insert screenshots into, and a one-line status footer after every turn with context size, tokens, cost and elapsed time. Permissions, sandboxing and total budgets stay with the host. Across five benchmarks and three frontier model families (11 settings), Freehand beat each model's first-party harness every time, averaging 5.1 points, at 49% lower cost per task, and ran fastest on average. On Terminal-Bench 4 with Claude Opus 5.5 it scored 61.9% against Claude Code's 54.9%.

  The ablations are what make the paper convincing. Putting Codex's prompt and tools back into the Freehand loop lowered accuracy and raised cost by 53–68%, so the prescriptive prompt and specialised tools are the main culprits, while self-managed memory mostly saves money on long tasks. A fixed 30-second timeout forced mini-swe-agent into 334 polling calls on one task ($70.77, against $2.28 for Freehand waiting up to 24 minutes in a single call), and Claude Code injected 38–199 runtime reminders per task. The crucial result is the reversal: on lower-tier models (GPT-6 Sol, Claude Sonnet 5.5, DeepSeek V4.1 Flash), the first-party harnesses win by 5–7 points. My favourite detail: on a 10-K parsing task, a dedicated read tool loaded a 78-page filing into context and paid for it on every subsequent call, while Freehand just ran `pdftotext` and `grep`. That's the most "experienced engineer" behaviour I've seen from an agent.

  What fascinates me is how neatly this connects to last week's [roundup][wrup48], where the Claude Code team mentioned that the to-do list that kept older models on track has disappeared on the newest ones. The harness is shrinking from the inside, and this paper says to go further. A couple of caveats, though. These are benchmark results from the team that built the harness, and much of what we put around agents in production isn't scaffolding for capability; it's governance: approval steps, audit trails, and least-privilege access. Freehand keeps those at the boundary, which I think is the right split. *Tell the model what it may do, not how to do it.* (And yes, the irony isn't lost on me that this roundup was drafted by a harness full of system reminders.)

---

## WIND (What Is Niels Doing)

This weekend I should have been in Bloemfontein for the final leg of .NET Conf 2026 Community Edition South Africa, but life had other plans, and I had to withdraw. I'm quite disappointed, as I really wanted to be part of the very first .NET Conf event in Bloem. But it is what it is, and hopefully there will be other opportunities to get there.

With that, my 2026 conference "season" is over, and it's time to start thinking about 2027 and what I want to present. I have three weeks of leave over the holiday period, so in addition to looking at what to present in 2027, I plan to use some of it to study for the **Claude Certified Architect – Foundations** certification. If you've done it, or are thinking about it, I'd love to hear how you approached it.

---

## ~ Finally

That's all for this week. I hope you find this information valuable. Please share your thoughts and ideas on this post, or [ping][ma] me with suggestions for future topics. Your input is highly valued and can help shape our discussions.

I look forward to hearing from you.

[ma]: mailto:niels.it.berglund@gmail.com
[mp]: https://blog.acolyer.org
[iq]: https://www.infoq.com/
[ew]: https://every.to

[ems]: https://nielsberglund.com/contact-event-claude-code/

[wrup48]: {{< relref "2026-11-29-interesting-stuff---week-48-2026.md" >}}

[1]: https://pub.towardsai.net/openai-decisions-in-net-and-the-local-fallback-i-would-keep-anyway-da5b15ca41c9
[2]: https://pub.towardsai.net/8-ai-agent-frameworks-every-developer-should-explore-in-2026-ab6eba9439a1?sk=v2%2F1fc8829b-0cee-4463-a694-53dc34a6511a
[3]: https://arxiv.org/html/2612.02442v1
