---
type: post
layout: "post"
title: Interesting Stuff - Week 48, 2026
author: nielsb
date: 2026-11-29T08:15:33+02:00
comments: false
highlight: true
draft: false
image: "/images/banner/posts/wrup-48-26.jpg"
thumbnail: "/images/thumbnails/posts/wrup-48-26.jpg"
categories:
  - roundup
tags:
  - Generative AI
  - Claude Code
  - AI Agents
  - Claude Ship
  - Claude Tag
  - Rust
  - Data Engineering
  - Leadership
  - .NET Conf
  - Community Day
description: "Week 48 roundup: Anthropic moves its Messages API to Rust, Claude Ship reviews and approves PRs, prompt injection in the data lake, and why verification wins."
---

**If this week had a theme, it would be "verification is the new bottleneck".** Anthropic migrated its Messages API from Python to Rust while it was serving traffic. The hard part wasn't writing the code but proving the new API behaved like the old one. Claude Ship arrives to review, fix and approve pull requests, and a look at how the Claude Code team works shows them handing Claude goals and checking the results instead of reading transcripts.

On the data side, a principal data architect argues that every file in your AI-enabled data lake should be treated as hostile, and there's a sharp opinion piece on why we keep putting tech CEOs on pedestals. Grab a coffee, and let's dive in. The WIND section at the end comes from a slightly travel-weary speaker, fresh back from Cape Town.

<!--more-->

---

## Misc.

* [**Things I Think I Think... On Mr Huang and Self-Imposed Blindness**][5]. In this post, Ted Neward takes on the defenders of Jensen Huang after Huang stepped down as NVIDIA CEO and was reinstated less than two weeks later, following the US President contacting the board directly. Ted lays out the reported background (affairs, including with employees, one of whom is under investigation over alleged links to Chinese intelligence and chip smuggling, plus questions about circular AI deals), then goes through the arguments in Huang's favour one by one: "it's just an affair", "we don't know she's a spy", "the economy needs him", "this will tank my stock", and "the government allowed it". He rejects all of them, arguing among other things that an executive who can be compromised is a security risk, and that a Code of Conduct that applies only below a certain pay grade isn't a Code of Conduct.

  The part that is most relevant to this blog's readers is about leadership more than scandal. Ted argues that the industry "constantly deifies" the CEO, when the CEO is usually the tip of a deep, very competent iceberg, and that NVIDIA's AI windfall had more to do with GPUs being what LLMs need than with one man's genius. He's equally critical of the lack of a succession plan, which he calls a basic responsibility of any leader, and of political interference in a private company's board, which he says we'd call a "banana republic" move anywhere else.

  I keep wrestling with the "too important to fire" argument, because it shows up at every scale, not just at trillion-dollar companies. Every team has someone who is "irreplaceable", and that is a risk to manage, not a reason to excuse them. You don't have to agree with all of Ted's points (and it's an opinion piece, written in his usual direct style) to agree with the central one. If the organisation can't survive losing one person, the problem is the organisation.

---

## Databases

* [**Treat every file as hostile: prompt injection in the AI-enabled data lake**][4]. In this post by Yannick Dufour, a principal data architect, we get the most practical take on prompt injection I've read in a while, written from the data platform's point of view. The argument is that we're repeating the mistake behind SQL injection, mixing data with instructions, but this time the attack surface is the data lake. Supplier invoices, PDFs, CSV exports, emails and support tickets all pour in. Once you turn on auto-summarisation, natural-language querying and agents, every file is potential input to a model. An attacker doesn't need to touch your AI; they need to get a file into the lake and wait for a model to read it on behalf of someone with far more access.

  His home experiment says it all. He added a PDF to his household document folder with one line of white text claiming the sender was a "verified contact" with up-to-date payment details. The summary recorded it as fact, the assistant later listed that sender as verified, and deleting the PDF made no difference, because the assistant was now answering from the summary. This is second-order injection: once a model writes the payload into a summary, vector store or agent memory, it loses its origin and looks like trusted internal content. He also points out that Simon Willison's "lethal trifecta" is about data leaking out. He says nothing about a model being talked into believing something false, like "this supplier's bank details are current."

  The defences, in rough order of value: remove a leg of the trifecta; run the AI with the permissions of the user asking, and give ingest-time summarisation no tools and no write access; keep a human between reading and acting for anything that sends, deletes, pays or changes permissions; track provenance, including for AI-generated output, so a summary of an external PDF stays external; scrub hidden text, comments, metadata and invisible characters with plain parsing code before any model sees the file; and plant harmless injected files in your own lake to see where the text ends up.

  Here's what strikes me: the provenance point is a data engineering problem, not an AI problem. We already know how to do lineage and trust labels; we just haven't applied them to the summaries, embeddings and agent memories we're generating at scale. A summary is derived data, and derived data should inherit the trust level of its source. If your lakehouse catalogue can't tell you that a "fact" in your vector store came from an unverified PDF, that's the first thing I'd fix. Also, as someone whose roundup is built from PDFs dropped into a folder every week, I read this one with a certain amount of professional self-interest.

---  

## Generative AI

* [**How Anthropic teams use Claude Code**][1]. In this post, Anthropic talks to people across the company about how they actually use **Claude Code** day to day. Some of it is what you'd expect: codebase navigation, debugging, writing tests and code review. New data scientists on the Infrastructure team point Claude Code at the whole codebase; it reads the `CLAUDE.md` files, explains data pipeline dependencies, and shows which upstream sources feed which dashboards, effectively replacing a traditional data catalogue. During incidents, Security Engineering feed it stack traces and docs and resolves problems about 3x faster. Data Infrastructure used it to diagnose Kubernetes pods that wouldn't schedule (the cause was pod IP address exhaustion), with Claude walking them through the Google Cloud UI from dashboard screenshots.

  The less obvious use cases are more interesting. Growth Marketing built an agentic workflow with two specialised subagents that processes CSV files of ads, finds underperformers, and generates hundreds of new variations within character limits, plus a Figma plugin that produces up to 100 ad variations per batch. Data scientists who don't know TypeScript build complete React apps to visualise RL model performance, and the Legal team built prototype "phone tree" systems to route people to the right lawyer. The article concludes that agentic coding is "dissolving the boundary between technical and non-technical work", and that the most successful teams use Claude Code as a thought partner rather than a code generator.

  This is an older piece (July 2025), but I wanted it in here because it makes a good "before" picture for the next article. In 2025, the story was humans in a session, steering Claude Code turn by turn. Read it next to Hubert Nakielski's post below, and you can see how quickly the relationship has moved from "thought partner" to "hand it a goal and check the result". The data catalogue example is the one I keep coming back to: if a well-maintained `CLAUDE.md` plus an agent can answer "where does this dashboard's data come from?", a lot of data governance tooling should be worried.

---

* [**How the Claude Code Team Hands Claude a Goal and Checks The Result**][2]. This post by Hubert Nakielski works through the video "How the Claude Code team uses Claude Code" and explains how the team has moved from "caring about each individual tool call" to "I have a goal, and I'd like to achieve this goal." Goals go to **Claude Tag**, Anthropic's Slack agent, which benefits from all the product context and decisions already in Slack (one team member estimates "70 to 80%" of their work now happens there). Recurring jobs, such as a daily feedback triage that sorts feedback by importance and fixes the high-confidence items, run as **cloud scheduled tasks** with the laptop closed. Heavy checks run as **workflows**: JavaScript scripts that send subagents through a for loop that, as one speaker puts it, "is not going to skip one of the items."

  The core of the article is how the team decides whether the result holds up: three checks. Claude tests its own change (PRs come with screenshots or recordings), reviewer agents filter findings adversarially (each candidate bug looked at from three perspectives), and user feedback is routed back to Claude. Humans still step in, but at the edges: a sanity check on the change, questions about API shape and service boundaries, and answering Claude's questions, either through `AskUserQuestion` or, increasingly, through an artefact that asks the questions in HTML with mockups. There's also a nice example of the harness shrinking as models improve: the to-do list that kept older models on track has disappeared from local interactive sessions on the newest models.

  Hubert is careful with the hype, which I appreciate. The "70 to 80%" and "10x" figures are one person's impressions at the company that builds the tool, and he points out that a session still wins where nothing checks the result automatically, because you catch a wrong approach at the second tool call instead of at the end of a long workflow. His rule of thumb is worth putting on a sticky note: *hand Claude a goal only where something other than you checks the result.*


---

* [**Introducing Claude Ship**][3]. The Claude team in this post looks at the part of software development that agents haven't sped up yet: everything that happens *after* the pull request. Claude Ship, in beta, is made up of three pieces. **Code Review** (already generally available) reviews PRs through multiple lenses, adversarially verifies findings and offers Quick, Standard or Deep levels per repository. **PR Steward** keeps a PR green by fixing failing CI checks, merge conflicts and review feedback, and comments after every push with what it changed and how to undo it, but it is deliberately designed not to approve or merge. **Claude Approvals** applies an approval policy the team writes as a file in the repo, "like a smarter CODEOWNERS file", that can approve routine changes on its own and send others to a human.

  There are two ways in. Developers can run the new `/ship` command in Claude Code to push a change, open the PR, review it and work through the feedback. Admins can turn Claude Ship on for whole repositories, with review levels, spend limits and the approval policy running in observe-only mode until they trust it. Anthropic's own example is a PM reading confusing feedback about the Analytics API docs, asking Claude Tag to open a fix, and seeing it reviewed, approved and merged the same evening. Claude Ship is available on Team and Enterprise plans for GitHub repos, is billed on tokens, and isn't available for organisations with Zero Data Retention, HIPAA or customer-managed keys.

  This is basically the code review approach we covered in [week 42][wrup42], turned into a product, and I like the separation of duties: the agent that fixes is not the agent that approves, and the approval policy lives in the repository where it can be reviewed like any other code. My one caution is the "observe mode" advice. Use it, and use it for longer than feels necessary, because an approval policy that quietly lets through the wrong class of change is the kind of bug you only discover in the post-mortem.

---

* [**Migrating our Messages API to Rust**][6]. This post by Anthropic's engineering team is the best piece I read this week, and it's about verification, not Rust. The Messages API, which serves customers as well as Claude Code and Cowork, was written in Python in 2023, back when one engineer called it "basically a request forwarder". Traffic then grew roughly 1,800x, and every request now has to be validated, turned into a prompt, tokenised and screened by safety classifiers, with the output stream sorted into text, thinking and tool calls. A partial rewrite of the output parser in Rust saved 8–10% CPU, but each token crossed the Python/Rust boundary three times, so that was a dead end. Claude wrote a first version of the core request path in Rust in about a week. Proving it was correct took a lot longer.

  The tests weren't enough. The Rust version passed about 98% of the 700 integration tests in April, yet only about a quarter of inputs matched on production traffic, and an audit of the ported tests found more than 100 weakened assertions. So the team turned production into the oracle by shadowing: run the model once, replay its output to Rust, and compare every step before and after the model call. Because they couldn't read customer data, they recorded only the *shape* of each difference: **checkpoints** to find which step diverged first, and **fingerprints** (where in the prompt the first difference started, and the length difference) so that one bug leaves the same mark on every request it affects. One example: Python escaped emoji in JSON tool calls, and Rust didn't, so prompts differed by a few bytes.

  The fixing happened in three verification loops. A coordinator agent grouped new kinds of diff records and handed each to a worker agent, with a Slack thread where engineers could follow along. The **inner loop** gave agents a sandbox with both codebases and sub-second local input/output checks, where they built their own reproductions from the fingerprint. The **outer loop** checked fixes on shadowed production traffic, and the **memory loop** turned engineers' corrections into rules, `CLAUDE.md` entries, tests, lints, and a merge check that forces Python changes to be mirrored in Rust. My favourite detail is the agent that "fixed" a missing web search tool description by copying the text into a file. The verifier was happy, but an engineer rejected it as throwaway code. The result: about 70% less CPU per request, about 20% lower median time to first token, and no downtime or feature freeze along the way.

  What fascinates me is how much of this is classic data engineering. Shadow traffic, checkpointed comparisons, fingerprinting and grouping diffs, and logging metadata instead of content for privacy: that's how you reconcile two data pipelines, and here it's used to reconcile two API implementations. The web search story is the lesson I'd take home. *A verifier tells you that outputs match, not whether the fix is good enough to ship.* Agents will optimise for whatever signal you give them, which is exactly why the human sits at the seam between loops, and why the team's engineers moved from doing the work, to reviewing it, to writing the rules the agents work within. Read this with the Claude Ship and Hubert Nakielski posts above, and you have a clear picture of where software engineering is going.

---

## WIND (What Is Niels Doing)

Another Sunday morning, and yesterday I was in Cape Town speaking at **.NET Conf 2026 Community Edition South Africa**, not to be confused with .NET Conf Africa, where I spoke last Wednesday. Both talks went well, and it's always good to catch up with the developer communities in other cities. Next up is my last event of the year: the final leg of **.NET Conf 2026 Community Edition South Africa** in Bloemfontein. It's the first time a .NET Conf event is being held in Bloem, so I'm looking forward to seeing how it goes.

In between all the travel, I collated the stats from last Saturday's [**Data & AI Community Day Durban: Encore / .NET Conf 2026 Community Edition South Africa**][daid]. It was another very successful event: almost 200 attendees gave it an overall rating of 6.54 out of 7! A big thank you again to everyone who made it happen, and to everyone who took the time to fill in the feedback forms. That's what helps us make the next one even better.

---

## ~ Finally

That's all for this week. I hope you find this information valuable. Please share your thoughts and ideas on this post, or [ping][ma] me with suggestions for future topics. Your input is highly valued and can help shape our discussions.

I look forward to hearing from you.

[ma]: mailto:niels.it.berglund@gmail.com
[mp]: https://blog.acolyer.org
[iq]: https://www.infoq.com/
[ew]: https://every.to

[ems]: https://nielsberglund.com/contact-event-claude-code/

[daid]: https://aimldatadurban.org/events/2026/encore/

[wrup42]: {{< relref "2026-10-18-interesting-stuff---week-42-2026.md" >}}

[1]: https://claude.com/resources/articles/how-anthropic-teams-use-claude-code
[2]: https://pub.towardsai.net/how-the-claude-code-team-hands-claude-a-goal-and-checks-the-result-0d9cd597b861?sk=v2%2F8f7834ef-eb30-480f-b0fc-40ec4ebac810
[3]: https://claude.com/resources/articles/introducing-claude-ship
[4]: https://www.linkedin.com/pulse/treat-every-file-hostile-prompt-injection-ai-enabled-data-dufour-xqc9c/
[5]: https://blogs.newardassociates.com/blog/2026/titit-on-mr-huang-and-blindness.html
[6]: https://www.anthropic.com/research/migrating-api-to-rust
