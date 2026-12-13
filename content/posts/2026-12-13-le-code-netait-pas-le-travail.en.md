+++
title = "The code was never the work."
description = "We automated a small company's prospecting with a system of agents. The code is what took the least time. The work happened alongside their team, before the code and above all after it: observing, alerting, taking back control, evaluating."
slug = "2026-12-13-the-code-was-never-the-work"
date = 2026-12-13T09:00:00+01:00
draft = false
author = "Meddy Menzikoff"
tags = ["AI", "Development"]
+++

Every morning, before the team arrives, a system drops three to five qualified sales opportunities into the working tool of a small digital services company. Seven steps run in sequence to get there: collect signals, discard what does not fit, analyse, find the right person to talk to, prepare an approach. Nothing is sent automatically. They decide what happens next.

We built this system for them, and with them.

The code for those seven steps was largely written by agents, and it is the part of the project that took the least time. You could conclude that automation has become simple. I understand why people draw that conclusion: what you see is code writing itself.

I draw the opposite one. Code has stopped being the bottleneck, and everything else has become visible.

**The work has not shrunk. It has moved to before the code, and above all to after it. And in both cases, it happened alongside the client.**

## What we automate is their knowledge

The first deliverable of the project did not contain a single line of code. It was a requirements document, and a decisions document that takes precedence over it, signed off by the managing director.

We did not make those decisions. We drew them out.

What size of company is worth approaching, and what to do when the headcount is unknown, which is common with startups. Which territories. Which signals really announce a need, and which ones waste a morning. What disqualifies a lead outright. None of these answers lives in a model. They live in the heads of the people who prospect, in the form of years of meetings that led nowhere and a few that changed everything.

It took several rounds to get them, because a good salesperson cannot always say why they rule out a company in ten seconds. They just know. Our job was to ask the question enough times, on enough real cases, for the rule to surface.

And the rule moves. On the question of whom to contact, the first answer was the head of the company. After seeing the first leads, the team corrected it: no, the person in charge of the subject, the one who will live with the problem. No specification could have predicted that; you had to see the result to know. I have already written that a need can only be gathered [through conversation](/en/posts/2026-09-06-the-tunnel-has-switched-sides/): this is what it looks like.

This is the point I want to hold all the way through this article. We did not replace this team's judgement. We put it to work in automated form.

I will not dwell on the rest of the upstream work, I have covered it before: access to internal tools, [which the demo never shows](/en/posts/2026-08-23-what-the-demo-cannot-show-you/), and the path [you design](/en/posts/2026-08-02-autonomous-agents-autonomy-is-not-a-feature/) instead of leaving it to the model. It is the other side I want to go to, the one that begins when the demo is over.

## An empty inbox tells you nothing

Every morning, the system fills an inbox. One morning, it will be empty.

Empty because no company deserved the team's attention that day, or empty because a step fell over at 5:04 a.m.? Seen from their desks, the two look exactly alike. And a team's trust in a tool does not survive that doubt for long.

People who run large systems have known this trap for a long time. The chapter Google devotes to monitoring, in its book on reliability, separates explicit errors from implicit ones: a response marked as successful, with the wrong content inside. An agent spends its life in that category. It does not crash. It returns something plausible.

Observing an agent therefore does not mean checking that it ran. It means being able to answer three questions the next day: what did it receive, what did it decide, what did it return. The tools exist, and OpenTelemetry is giving these traces a common shape: an agent run, beneath it each call to the model, beneath that each tool call.

But a tool only gives back what you thought to produce. Here, each step writes down what it kept and what it discarded, with the reason, in words the team understands: out of area, too large, subsidiary of a group. Not for decoration. So that the client can read why a company they know did not come up, and tell us whether the system was right.

## An alert that asks for nothing is not an alert

The same chapter contains a rule I find more useful than any dashboard: every alert must call for an action. If nobody has anything to do on receiving it, it does not warn, it makes noise.

We took three things from it.

First, you alert on the symptom. It hardly matters that a supplier answered slowly if the leads are there when the office opens. What you need to know is that they are not.

Second, silence has to speak. The solution we are going with is an eighth step, which runs whatever happened to the other seven and writes one summary line. One line a day: that is what separates "nothing to report" from "nothing ran".

Third, some limits do not warn, they cut. Each step has a time budget and stops before the platform's limit, writing down what it has already done. Datadog, in its report on AI systems in production, recommends exactly that: budgets that force a loop to terminate. The same report notes that 5% of model calls failed in February, 60% of them for exceeding rate limits. That figure comes from their own customers, but it is a reminder of something simple: the most common failure of an agent has nothing intelligent about it.

And then there is the dullest alert of all: money. The spending cap with one of the data suppliers was 19 dollars a month. The system uses between 25 and 40. Without that calculation, done before going live, it would have stopped around the fifteenth of the month, silently. For a small company that is not a detail: it is the difference between a tool and a surprise on the invoice.

## Taking back control

An alert assumes someone can act. Rerun what failed. Switch off the schedule while you work out what happened. Find what the faulty step received that morning.

This is where an execution platform earns its keep. This system runs on [HollowHost](/en/projects/hollowhost/), which I built partly for that. Every run leaves a record there, with its status, duration, cost and logs. A failure triggers an email. A step never runs twice in parallel, and none lasts more than fifteen minutes. These are guardrails we did not have to write, and that a small company does not have to maintain.

But I would rather be precise about what it does not do. It says that a step failed. It will never say that this morning's five leads were mediocre. Only the team can say that.

## Evaluating without end, with them

This is the part almost everyone skips.

LangChain surveyed 1,340 professionals in late 2025. 89% report some form of observability on their agents. 52% evaluate their results outside production, 37% in production. The vendor sells an observability tool and its sample chose itself, but the gap speaks for itself: **we watch far more than we measure.**

Anthropic, in an article on evaluating agents, gives a calculation that puts things in perspective. An agent that succeeds three times out of four has a 42% chance of succeeding three times in a row. And a piece of advice with no technology in it at all: read the transcripts. Nothing replaces someone from the trade reading what the agent actually produced.

Someone from the trade. Not us.

In this system, evaluation is therefore the team's daily work, without them having to think about it. Each lead is approved or rejected, with a reason. We analyse that feedback with the client: why this lead was a bad one, what should have been spotted, whether it is a one-off or a missing rule. That analysis, and nothing else, is what moves the product forward.

The system plays its part, but a bounded one. When several rejections point the same way, it proposes a rule. It only proposes: the rule takes effect only if the client activates it, its weight is capped, and the rules set at the start cannot be modified by this loop.

A system that learns from the team's feedback, yes. A system that rewrites a company's prospecting criteria on its own while the company sleeps, no.

There is one more reason, and it depends on nobody here. [The model can change without warning](/en/posts/2026-12-06-there-is-no-way-to-know/). What passed in November may no longer pass in January, without a single line of code having moved. Only a team that reads its leads every morning will see it.

## What remains when code is cheap

I do not miss the days when writing those seven steps would have kept a team busy for months. Cheaper code is excellent news, first of all for small companies, which could never have afforded a system like this.

But what made this one valuable was never in the code. It was deciding whom to contact, what an empty inbox should mean, when to alert someone, and what the system is allowed to learn on its own. None of those decisions was ours. They belonged to people who know their market, and our job was to get them to put those decisions into words, then to check with them, week after week, that the machine applies them the way they would have.

On the day it went into production, the list of what was left to decide did not contain a single line of code.

## Sources

- [Google, *Site Reliability Engineering*, chapter 6: "Monitoring Distributed Systems"](https://sre.google/sre-book/monitoring-distributed-systems/) — the four golden signals, the implicit error, and the rule that every alert must call for an action.
- [Anthropic, "Demystifying evals for AI agents"](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — January 2026: the place of production monitoring, the consecutive-trials calculation, and the advice to read the transcripts.
- [OpenTelemetry, "Inside the LLM Call: GenAI Observability with OpenTelemetry"](https://opentelemetry.io/blog/2026/genai-observability/) — the shape of an agent trace. The conventions are still under development.
- [LangChain, "State of Agent Engineering"](https://www.langchain.com/2026-state-of-agent-engineering) — 1,340 responses, survey from late 2025. Vendor source, self-selected sample.
- [Datadog, "State of AI Engineering"](https://www.datadoghq.com/state-of-ai-engineering/) — 2026: error rate of model calls and the recommendation on budgets. Data from the vendor's own customers.
- [HollowHost case study](/en/projects/hollowhost/) — the platform this system runs on.
