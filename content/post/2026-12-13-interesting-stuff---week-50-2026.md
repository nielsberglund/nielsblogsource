---
type: post
layout: "post"
title: Interesting Stuff - Week 50, 2026
author: nielsb
date: 2026-12-13T07:40:33+02:00
comments: true
highlight: true
draft: false
image: "/images/banner/posts/wrup-50-26.jpg"
thumbnail: "/images/thumbnails/posts/wrup-50-26.jpg"
categories:
  - roundup
tags:
  - Generative AI
  - AI Agents
  - Anthropic
  - Claude Code
  - Decision Models
  - OpenAI Decisions
  - MCP
  - Model Context Protocol
  - Claude Duet
  - Distributed Systems
description: "Week 50 roundup: Anthropic's playbooks for taking agents to production, how Claude Code's PR review kept up with 2x growth every 45 days, MCP 2.0, and WinFS revived."
---

**This week's theme is "knowing when to slow down and call a human."** Anthropic published two playbooks, one on taking an agent from idea to production and one on rebuilding the whole software development lifecycle around agents, and both say the same thing: writing the code is no longer the slow part. The Claude Code team then shows what that means in practice, with PRs doubling every 45 days and reverts *falling* by two thirds, because a system now decides which changes actually need a person.

The same idea turns up in a decision model that routes unsure picks to a human, in Canva's queue workers that slow themselves down when a dependency struggles, and in MCP 2.0 dropping sessions so it can scale. And for dessert, someone booted Windows Longhorn build 4051 in QEMU on a Mac to finally write a blog engine on WinFS, 23 years late. Grab a coffee, and let's dive in.

<!--more-->

---

## Misc.

* [**Where did WinFS go?**][8]. In this post by Jason Whittington, we get the best piece of software archaeology I've read in years. Jason found a note from summer 2003 describing "Longblog", a blog engine built on the features of the coming **Longhorn** platform, with **WinFS** as the storage engine. It was meant to become an MSDN Magazine article that never got written. So, with Claude as his co-pilot, he grabbed the PDC 2003 bits (build 4051) from Archive.org, booted them in QEMU on an Apple Silicon Mac Studio (after swapping the emulated video card for a Cirrus Logic GD5446, because 4051 had no driver for QEMU's default), and wrote the article as a "preprint" for his own *Strange Query Systems Journal*. Every reboot took up to nine minutes. Authentic.

  The journey is gloriously painful. The schema for three item types was 50 lines of undocumented, non-XSD XML, reverse engineered from Microsoft's own schemas in `system32\WinFS\schema`, checked with `WinFPM.exe` (whose options you could only discover from its usage text), and installed by dropping the file in a folder and restarting a service. Then came 106 more lines of **ObjectSpaces** mapping, hand-written C# classes inferred via `ildasm`, and a `NullReferenceException` that was only cured by copying `ic.UseRelationshipDataModel = true;` from the SDK's Hello World sample. Bumping a schema version from 1.0 to 1.1 caused WinFPM to delete and reinstall *every* schema, and the item count dropped from 1,521 to 323: every blog, entry and comment gone, with no warning. Promotion of a photo worked, but only on a store without the schema change Longblog needed. Jason's verdict: WinFS is worse than both team dasBlog (XML files) and team .Text (SQL Server).

  What I love about this post is that it reminds us how close we came to a world where the file system *was* a relational database, and why that didn't happen. As a SQL Server person, I remember WinFS being pitched as SQL Server under the hood of your file system, and reading about schema upgrades silently wiping the store makes it clear why it never shipped. It's also a lovely example of using an AI coding assistant for something completely impractical and joyful. Jason hints at a sequel covering the August 2005 WinFS beta, and I'll be first in line to read it.

---

## Distributed Computing

* [**Worker Backpressure (Part 1)**][9]. This post by Mikalai Barysau from Canva Engineering looks at a classic distributed systems problem: **greedy queue workers**. Workers grab messages as fast as they can, which is exactly what you want when everything downstream is healthy. But when a dependency, say a database under a background migration, starts failing, the greedy worker keeps pulling and calling, pouring fuel on the fire, wasting resources on doomed messages, filling the Dead Letter Queue (DLQ) and paging on-call engineers. Canva runs thousands of queues, and the usual fixes all fall short: manual scaling is a guess, fixed rate limits are stale, circuit breakers go from full speed to full stop (and the resumed flood can knock the dependency over again), and exponential backoff works per message rather than regulating the overall load.

  Canva's answer is **Worker Backpressure**, a feedback loop built into their shared queue library. Each processed message records success or failure; a pluggable controller maintains a single **backoff factor** between 0.0 (full speed) and 1.0 (fully backed off) against a configured set point (5% failures in their examples). Before each poll the worker scales the number of messages it may process concurrently by that factor. It all happens locally, with no coordinator and no extra network calls: two arithmetic operations per cycle. The results from two real incidents are impressive. During a four-hour cloud-provider outage, the DLQ grew by just one message. During 32.5 hours of sustained overload against a quota-limited queue, only 22 messages hit the DLQ out of 1.8 million failed attempts, compared to an estimated 16,000 or more without backpressure, while throughput stayed above baseline.

  The honesty about trade-offs is refreshing: backpressure costs throughput, and a single success/failure signal won't suit every workload, which is why the controller is designed to be extended with signals such as latency. Part 2 promises the controller's internals and how to tune its two knobs, and I'm looking forward to it. If you run any queue-based system, this is worth your ten minutes.

---

## Generative AI

* [**How Anthropic's engineers turn ideas into AI agents**][1]. In this post, Abby Sticha from Anthropic's forward-deployed engineering (FDE) team shares the process they use with enterprise customers to take a single agent from idea to production. The core observation: a prototype takes days, but getting it into production takes much longer, especially in regulated industries, and most of that time goes to the work *around* the agent: system access, subject matter expert (SME) time, and sign-off from risk and compliance. The playbook has five phases and 13 steps. **Prioritise** puts each use case through two checkpoints: is it agent-shaped (orchestration, judgment, steerability, verifiable output, plus business value, volume, error tolerance and durability), and is it ready to build? The post explicitly says to rule out other solutions first, because "a common failure is building an agent for work that turns out to be fully deterministic once someone writes the rules down."

  **Discover and design** produces an Agent Requirement Document (ARD), started on day one. Hence, its gaps set the agenda for each SME session, plus the agent architecture, the agent platform (MCP servers, runtime and supporting infrastructure, ideally one shared platform per business unit), and written acceptance criteria agreed with the approvers *before* the build starts. **Build, evaluate and prove it in production** covers the prototype, a golden eval dataset built from snapshots of production systems served through mock MCP servers, **hillclimbing** (run the full set, read the traces, cluster the failures, patch the primitives), and then running the agent in production shadow mode next to the current process. **Go live** should be "close to mechanical" by then, and **Sustain** covers phased rollout, reducing human review as the agent earns trust, and naming an owner who keeps the evals, prompts and SOP in step.

  The pro tips are the gold here. Don't use synthetic data beyond first prototypes. Keep the rationale, not just the label. Weight graders by what an error costs, because in regulated work a missed error matters far more than a false alarm. Lock the acceptance bar before production testing, because a moving bar is one of the most common reasons a go-live slips. And start access requests and security reviews on day one, since they often take longer than the build itself.

  What I find most telling is the closing line: "the build itself is rarely the long pole." We've spent two years obsessing over models and harnesses, and the people who actually ship agents into banks and insurers are telling us the hard part is organisational: data access, SME time, a single decision owner. That matches my experience building the Event Management System with Claude Code; the code arrives quickly, but deciding what "done" and "correct" mean takes time. If you only read one post this week on agents in the enterprise, make it this one.

---

* [**The AI-native SDLC playbook**][2]. Louis Claxton in this post looks at the bigger picture: if Claude Code makes building fast, the rest of the **software development lifecycle (SDLC)**, which was designed for a world where writing code was the slowest and most expensive step, becomes the bottleneck. Plan, review, test, and deploy still run at human speed; controls designed for human-written code no longer match reality, and governance exceptions still wait for weekly committees. The playbook from Anthropic's Applied AI team walks through six stages (Plan, Design, Build, Test, Deploy, and Maintain), with "plays" for each, including what changes, how to get started, governance considerations, and leading and lagging indicators to measure whether it worked.

  The thread running through it is the **committed artefact**. Plan ends with an `intent.md` written by the person with the idea, brainstormed with Claude (non-engineers commit via a GitHub connector from claude.ai or Cowork). Design turns an accepted intent into a `spec.md` constrained by the organisation's brand, security, compliance and UX policies encoded as skills. Build starts in plan mode, with institutional knowledge in `CLAUDE.md` and skills, and **hooks** as deterministic guardrails: "a skill is an advisory control while a hook is the deterministic layer." Test brings continuous evals into CI, with every production incident becoming a permanent eval. Deploy has Claude both giving and receiving PR reviews, with hooks that can *ask* used as human approval gates. And Maintain closes the loop: a control-band breach, a ticket or a Claude Tag message invokes Claude headlessly, and whatever it finds becomes a new `intent.md`.

  I like that the chain of commits doubles as the audit trail, recording who asked for what, what the agent produced and who approved it. For regulated organisations, that's the answer to "how do we govern this?", and it's far better than a spreadsheet of sign-offs. The playbook also has a companion, the enterprise guide to securing coding agents, which covers what agents are *allowed* to do once they get there.

  Here's what strikes me, though: the playbook is from August, and it reads like the theory behind the practice described in the Claude Code team's PR post further down. One thing I keep wrestling with is the Plan stage. Turning everyone in the organisation into someone who can commit an `intent.md` sounds empowering. Still, product owners will drown unless intent triage gets the same treatment as PR triage. I suspect that's the next playbook.

---

* [**A Decision Model Picks the Agent and Says How Sure It Is**][3]. In this post by Satsawat Natakarnkitkul, we get a follow-up to last week's [roundup][wrup49], where I covered OpenAI Decisions in .NET. Satsawat built a bank customer service system with eight agents and a triage agent in front, running on GPT-6 Luna with low reasoning effort. Then he sent it: "Somebody has stolen my card. I need help, please." No agent covers that, so it should go to a human, but the triage agent sent it to the card setup agent, twice. Across 91 urgent requests that fit no agent (lost cards, cards kept by ATMs, blocked PINs), the triage agent sent *zero* to a person. The problem is structural: in the OpenAI Agents SDK, handing off means calling a tool; there's no tool for a person, and the tool call comes with no confidence measure.

  A **decision model** fixes both problems. It writes no prose; it picks one option from a list you provide, including `none`, and returns a probability for every option. Satsawat used OpenAI's Decisions API (one call, one question, nine choices with short descriptions) and a few lines of Python that send any pick below a cut-off of 0.93 to a person. That cut-off was set on 408 held-out labelled requests. The results: the decision model alone sent 52% of urgent requests to a person, but with the cut-off, 95% reached someone who could help, and only 0.4% of the in-scope requests went to the wrong agent. The cost is that 38% of requests an agent could have handled also went to a human. An embedding lookup did about as well, but needed 500 labelled examples instead of one sentence per agent.

  What I appreciate is the honesty about limits: short English requests from two public datasets, only OpenAI's model tested, a 95% that could really be anywhere from 89% to 99%, and a November paper that found the *opposite* result on synthetic contact-centre data. Combined with Ali's post last week, the pattern is becoming clear: let the model give you a number, but keep the policy (the cut-off, the human queue) in your own code, and calibrate it on your own data.

---

* [**Reading Anthropic's Agent Playbook With a Notebook Open**][4]. This post by Matheus Palhares is a phase-by-phase reaction to the FDE playbook above, and it works nicely as a companion piece. Matheus read it slowly, stopping after each phase to take notes. Three times he wrote "this was already true before agents": acceptance criteria from Agile refinement sessions, the shared platform argument (true for data platforms, true again for ML platforms, now true for agents), and explaining to people *why* they should use what you deliver.

  The most practical part is how he runs discovery. His team books a meeting, records it, and does the task end to end. His example is checking that Debezium connectors are healthy in a Kafka Connect cluster on Kubernetes: getting the kubeconfig and VPN, listing pods, checking topics in Kafka, looking at Prometheus metrics in Grafana, and verifying what landed in the data lake. That recording becomes the "golden path" they later use to generate the skill or agent. As a data engineering person, I'm stealing this. He also points out that the two things companies skip most are evals and shadow mode, and that operations being "not ready" at go-live usually means the project was never truly prioritised in the first place.

  His closing line sums up both posts: "an agent is never built once." Processes change, decisions change, and an agent that isn't kept in sync with its SOP becomes legacy just as fast as human-written code, or faster.

---

* [**MCP 2.0: A New Architecture for the Model Context Protocol**][5]. In this post, Dr. Leon Eversberg walks through the **2026-07-28 Model Context Protocol specification**, the biggest architectural change since MCP launched. The headline is that MCP is going **stateless**: the protocol-level session is gone, and every request carries its protocol version and client capabilities, with a discovery mechanism for what a server supports. That means easier horizontal scaling, no session storage, and MCP servers that fit naturally on serverless platforms like Cloudflare Workers or AWS Lambda. Application state (a shopping cart, a multi-step workflow) still exists, but it's now your responsibility rather than something the connection imposes.

  Server-initiated requests are replaced by **Multi Round-Trip Requests (MRTR)**: the server responds with what it's missing (for example, approval of a hotel price), the client gathers it from the user, possibly through form or URL elicitation, and resends the original request. There are new `Mcp-Method` and `Mcp-Name` HTTP headers so API gateways and firewalls can route and trace without parsing JSON bodies, standardised caching for tool metadata, Tasks moving from the core protocol into an official extension, and stronger authorisation with tokens bound to their intended server. On the code side, the Python SDK v2 (`pip install "mcp>=2.0,<3"`) renames `FastMCP` to `MCPServer`, and a tool is still just a decorated, type-hinted function. One warning worth noting: Anthropic's MCP Builder skill has been updated for TypeScript SDK v2, but its Python guide still uses the older FastMCP patterns.

  Here's what fascinates me: MCP is going through exactly the same evolution the web did, from stateful connections to stateless request/response with headers that infrastructure can read. It's the protocol growing up from "a neat way to connect Claude Desktop to my local files" to something an enterprise platform team can put behind a gateway, which is exactly the "MCP gateway" the FDE playbook above recommends. If you have MCP servers in production, read the migration guide before upgrading.

---

* [**Our PRs doubled every 45 days. Here's how code review kept up.**][6]. Mohamed Hegazy looks at a problem the Claude Code and Claude apps teams hit earlier this year: merged changes per week grew more than 12x in 23 weeks, and review couldn't keep up. Some teams started rubber-stamping each other's PRs in Slack "stamp channels", while others held the line and built up weeks of backlog. A Harvard study of 655 firms found the same pattern: coding agents increased PRs while time to approval went up, even though 79% of those firms already used AI code review. As Mohamed puts it, "if a person still has to approve every change, people are still the limit."

  The answer became **Claude Approvals**, a deterministic policy system that runs checks on every change and decides who has to approve it, fine-grained enough to say what *kind* of change is allowed to a file, and smart enough to only ask for re-approval when the intent or shape of a PR has changed. To decide what's safe, they ignored subjective review comments and built an eval from 12 months of *outcomes*: incidents, public issues, reverts, fix-forwards and blocked canary releases. **Code Review** was tuned against that set until it caught close to 80% of real incidents. Their first risk classifier, a multi-vector decision tree, had fine recall but terrible precision; what worked was describing the system and its risky areas to the model and letting a classifier ask whether a change needs a human. By early November, 96% of changes landed with one human or fewer, and about a third with no human review at all where policy allows. Billing, user data, security, auth and compliance paths still need people.

  The results are what make this post: from June to October, merged changes went up more than 7x while reverts per 1,000 changes fell from 4.9 to 1.6, and API availability improved at the same time. An **outer loop** checks outcomes daily and updates the classifiers, teams can write their own nested policy files, and **PR Steward** handles merge conflicts and failing tests without ever approving or merging itself. For claude.ai on the web, median time from first push to production went from 21 hours to 8.

  What I find most interesting is the CLI startup example. Some code wasn't risky by nature; it was risky because of the design: almost everything loaded on the startup path, so any exception could crash the CLI before auto-update kicked in. The fix wasn't more review; it was a better design that isolated the risk. That's the lesson I'll take away: when your approval policy says a change needs two humans, it may be telling you about your architecture. This is the practical follow-up to the Claude Ship launch from the week 48 [roundup][wrup48], and with the AI-native SDLC playbook above, it's the theory and the practice side by side.

---

* [**Claude Duet vs Claude Code: Duet is Now Available For Everyone**][7]. In this post by Joe Njenga, we get a quick look at **Claude Duet** leaving research preview, a couple of months after it was announced (I covered the launch in the week 43 [roundup][wrup43]). Duet is Anthropic's proactive work agent: it watches your connected email, calendar and chat, starts work on its own, sends you a morning brief, and runs on its own cloud computer so it keeps going when your laptop is closed. It's now available in more than 150 countries on iOS, Android, Mac, and the web for Pro, Max, Ultra, and Team subscribers (the EEA, UK, and Switzerland are still in progress). Anthropic says it now asks for approval about a third less often on email, calendar and document work, with a recommendation attached when it does ask. Standing rules let it act without asking, while payments and deletions always need your approval.

  Joe's comparison is simple: you start Claude Code; Duet starts itself; Claude Code works on code, files and commands; Duet on email, calendars, documents and browsers. The interesting bit for developers is that Duet can start Claude Code sessions and message them without a permission prompt per action, so Duet becomes the manager and Claude Code the engineer. Joe suggests a `TASK.md` handoff brief (goal, repo, "done when", "do not") plus handoff rules in `CLAUDE.md`, and testing the brief yourself with `claude -p` before letting an agent run it.

  I'd underline his security note. Duet reads email, chats and web pages, and any of those can carry a prompt injection, so be careful with standing rules and start with low-risk actions. Having an agent that reads your inbox and can start coding sessions without per-action prompts is powerful, and it's exactly the kind of chain where I'd want an approval gate. As several posts this week argue, this is a policy decision you should write down, not leave to the agent.

---

## ~ Finally

That's all for this week. I hope you find this information valuable. Please share your thoughts and ideas on this post, or [ping][ma] me with suggestions for future topics. Your input is highly valued and can help shape our discussions.

I look forward to hearing from you.

[ma]: mailto:niels.it.berglund@gmail.com
[mp]: https://blog.acolyer.org
[iq]: https://www.infoq.com/
[ew]: https://every.to

[ems]: https://nielsberglund.com/contact-event-claude-code/

[wrup43]: {{< relref "2026-10-25-interesting-stuff---week-43-2026.md" >}}
[wrup48]: {{< relref "2026-11-29-interesting-stuff---week-48-2026.md" >}}
[wrup49]: {{< relref "2026-12-06-interesting-stuff---week-49-2026.md" >}}

[1]: https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents
[2]: https://claude.com/resources/articles/the-ai-native-sdlc-playbook
[3]: https://pub.towardsai.net/a-decision-model-picks-the-agent-and-says-how-sure-it-is-ebeba1ecdddb?sk=v2%2F571d636c-e354-4226-8e4b-b584d81908f9
[4]: https://pub.towardsai.net/reading-anthropics-agent-playbook-with-a-notebook-open-87909f1a4eb2
[5]: https://pub.towardsai.net/mcp-2-0-stateless-architecture-python-cb647811370d?sk=v2%2F784ac0b1-6237-49b2-95c1-9dfad992d7e4
[6]: https://claude.dev/blog/our-prs-doubled-every-45-days/
[7]: https://medium.com/@joe.njenga/claude-duet-vs-claude-code-duet-is-now-available-for-everyone-b78b0baa29d8?sk=v2%2F58632b03-bd4d-420b-aa9c-169086d40892
[8]: https://strangequery.com/jasonw/winfs2003/
[9]: https://www.canva.dev/blog/engineering/worker-backpressure-part-1-how-we-taught-our-queue-workers-to-slow-down/
