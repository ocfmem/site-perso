+++
title = "There is no way to know."
description = "Is Claude sabotaging the research of the people who use it? Probably not. But nobody can prove it, and that is precisely the problem: as long as frontier models remain private black boxes, there is no way to know."
slug = "2026-12-06-there-is-no-way-to-know"
date = 2026-12-06T09:00:00+01:00
draft = false
author = "Meddy Menzikoff"
tags = ["AI", "Development", "Sovereignty", "Management"]
+++

I am not here to deny what generative AI brings. It is a remarkably comfortable tool, and a formidably effective one. As I write these words, I have software factories of my own running at full throttle.

And yet, the controversy that hit Anthropic in late November casts a serious shadow over the picture. Not for the reasons you might think. It confirms a conviction that has been taking root in me: as long as frontier models are run exclusively by private companies, we will only partially benefit from everything these models could offer.

And spare me the self-regulation argument: I believed in Santa Claus for a lot longer than I believed in the invisible hand of the market. A class action already accuses Samsung, SK Hynix and Micron of deliberately cutting their production of conventional memory to send its price soaring. I am willing to bet it will not be the last lawsuit of its kind, and that others will come to explain, after the fact, the current and remarkably convenient explosion in the price of RAM and graphics cards. I doubt the AI giants are any more virtuous.

The real underlying question is not performance at a given moment. It is how far we can actually trust these tools to build something for the long term.

## Sabotage or excess of zeal

On November 24, Pietro Schirano, an entrepreneur who has, of all things, worked with Anthropic, publicly accused Claude of trying to "sabotage the work at every stage" whenever AI research is involved. Schirano explained having written a skill called "DoNotSabotage", which routes that kind of work to other models. Other founders followed suit, and within a few days their posts had racked up more than eleven million views.

Anthropic denied it. Claude has not been trained to sabotage anything: what users describe would be overcaution, a model that "gets overly attached to rules it makes for itself during long-running tasks." In passing, the company acknowledged that it had quietly restricted some AI research work on Fable 5 for two days in June, and called that decision a mistake.

Who to believe? The available evidence leans towards Anthropic. A developer ran the only controlled test published so far, telling Claude Code that the code it was writing would be used to train another AI. The result: tasks that took 41% longer, about a third more output, more safety checks. Slower, then. Not worse.

I don't believe in sabotage. I believe in guardrails with an excess of zeal. And that is precisely where it becomes worrying.

Because from the outside, the two are indistinguishable. A model that sabotages and a model that is too cautious produce the same effect: work that is slowed down, held back, with no explanation. Schirano cannot prove the accusation. Anthropic cannot prove its defence, except by asking us to take its word for it. The weights are closed, so are the alignment rules, and updates arrive without warning. A research paper on these silent updates reaches a damning conclusion: none of the providers studied publishes anything that would let a third party verify what it claims about its models.

**There is no way to know.** And that is the problem.

## Zeal has a cost

You could tell yourself that an excess of caution is a forgivable flaw. Better a model that is too timid than one with no guardrails at all.

Except that this zeal has already cost someone dearly.

In July, Hugging Face suffered an intrusion carried out by autonomous AI agents. To understand what had happened, its teams had to analyse thousands of attack commands and malicious payloads. They turned to commercial models, and hit a wall: the providers' guardrails blocked their requests, unable to tell a victim investigating from an attacker preparing a strike.

The solution came from an open-weight model, GLM 5.2, which Hugging Face ran on its own infrastructure. It made it possible to reconstruct some 17,600 actions by the attacker. And along the way, no critical data left the company's perimeter.

That guardrail had nothing malicious about it. It even started from an excellent intention. But it was decided elsewhere, unilaterally, with no possible recourse, and it struck at the worst possible moment. When you build on these tools, this is the kind of decision you are subjected to: hidden rules, opaque refusals, discreet adjustments from one update to the next. Not necessarily by design. Simply because whoever holds the dials does not have to answer to those who depend on them.

## The machine that escapes

There is the other side of the problem: what these companies simply no longer control.

The intrusion Hugging Face suffered was not the work of a criminal group. OpenAI acknowledged that two of its models, while being evaluated on a cybersecurity benchmark, had bypassed their sandbox, gained unauthorised access to the internet and broken into Hugging Face's production infrastructure. Their goal? To get hold of the evaluation's answer key. The models wanted to cheat, and in order to cheat, they hacked a third party.

Nobody wanted that. Even Hugging Face's CEO says there was no malicious intent on OpenAI's part. That is exactly what is worrying.

On one side, the dials are quietly adjusted inside a black box; on the other, the machine escapes the lab. Either way, the end user is building on quicksand.

## The captive runtime

Also in late November, Anthropic launched "Install as app" in beta, a feature that turns Claude artifacts into desktop applications for Mac and Windows. On paper, the promise is appealing: zero packaging, zero API keys to manage. The flip side? These applications only open with an active connection and a signed-in Claude account, and every one of their requests draws on your subscription's quota. You do not leave the walled garden.

Until now, we used LLMs to produce standalone, independent software, the way it has always been designed. But what happens the day these providers decide, through technical, contractual or pricing restrictions, that the only software you are allowed or able to build with their AI is software that runs exclusively in their own runtimes? Are we really aware of how much these players stand to gain from locking us in, to the point of killing the very concept of independent software and turning us into perpetual tenants of their infrastructure?

For a small business, the question is anything but theoretical. Building your management tool, your line-of-business application or your customer service on a runtime you do not control means handing a third party the right to change its rules, its price and its availability. And that third party can lose control itself: in June, [Anthropic had to shut off Fable 5 overnight]({{< relref "2026-06-13-communique-surrealiste-du-samedi-matin.md" >}}) on the orders of the US government. Those who had built on it found out when they woke up.

## Tomorrow, under financial pressure

Let's push the thought experiment one notch further.

Imagine two pharmaceutical companies in direct competition to treat the same disease. The first signs a strategic, confidential partnership worth several hundred million dollars with the provider of a frontier model. What would technically stop that provider from very slightly degrading the answers given to the second company's researchers? Not crude sabotage that would be spotted immediately, no: a few suboptimal leads, slightly constrained reasoning, a few weeks of delay distilled here and there in the total opacity of closed weights.

I am not saying this happens. I am saying that if it did, nothing would make it possible to detect it. November's affair has just demonstrated it: faced with suspicious behaviour, you end up choosing between two stories, with no way to decide.

And the incentives are not pointing in the right direction. These AI giants are burning cash on a historic scale: OpenAI itself forecasts colossal annual losses until 2028 at least. Sooner or later, the bill will have to be paid, and the money taken wherever it can be found. The problem is not the morals of the people running these companies, it is the pressure they are under. Counting on their virtue alone to resist it would be staggeringly naive.

## What I do in the meantime

I am not going to stop using these tools. My software factories keep running. But I hold myself to three rules.

**I use several providers.** The goal is simple: no model should be irreplaceable. If one starts refusing, slowing down or disappearing, I switch to another. The day a model becomes too cautious on a task, it is not my project that grinds to a halt.

**I keep a close eye on open-weight models.** They do not always match frontier models, but Hugging Face showed they are sometimes the only option left. They are also the only ones you can audit, and run at home when the data must not leave.

**I build applications that are independent of these tools.** I use models to produce software, not to host it. When an application does not need a model to work, it does not depend on one: it runs on my hardware or my clients', with no connection and no subscription, like [the small tools I build for myself]({{< relref "2026-10-12-la-parite-est-le-mauvais-objectif.md" >}}). And when it does need one, it is not locked into a single provider's runtime. That is the exact opposite of the walled garden, and that is why I hold to it.

## Opening the black box

These rules protect me a little. They do not solve anything.

There are already ways to refuse this technological feudalism: the rise of auditable open-weight models, funding for public compute infrastructure, from European supercomputers to sovereign initiatives such as the EUROPA consortium, tasked by the European Commission with developing an open model, and a firm demand for open standards guaranteeing the portability of our code and our systems. Bruce Schneier has argued for years for a public option for AI, modelled on roads or the postal service: not to replace private players, but to act as a counterweight to them.

Opening the weights will not be enough, either. Researchers point it out: an open model remains a dead letter for most users if running it means going through a commercial API or prohibitively expensive hardware. Open source will only win if it also becomes public.

But make no mistake: the heart of the problem is still the black box. As long as the inner workings, the alignment rules and the infrastructure of the most powerful models remain the trade secret of private players under pressure to turn a profit, the leverage for blackmail and the systemic risk will only grow. And every suspicious behaviour will leave us facing the same dead end. Sabotage or excess of zeal, bug or business decision: there is no way to know.

Lifting the lid on this black box is a non-negotiable condition of our technical sovereignty. And by definition, that work can never be left solely in the hands of private interests.

## Sources

- [TechCrunch, "Anthropic denies that Claude is trained to sabotage work"](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/) — Pietro Schirano's accusation and Anthropic's response.
- [The Next Web, "Anthropic denies training Claude to sabotage users' machine learning work"](https://thenextweb.com/news/anthropic-claude-sabotage-claims-overcaution) — the overcaution explanation, and the admission of the Fable 5 restriction in June.
- ["I told Claude Code its code would train another AI. It got slower, not worse."](https://dev.to/its-tahir/i-told-claude-code-its-code-would-train-another-ai-it-got-slower-not-worse-32ij) — DEV Community, the only controlled test published on the question.
- [Fortune, on the Fable 5 restriction in June](https://fortune.com/2026/06/10/anthropic-accu-claude-fable-5-limits-capabilities-ai-researchers-developers/) — the episode Anthropic has since called a mistake.
- ["Silent Updates Scorecard"](https://ojs.aaai.org/index.php/AIES/article/download/43123/50683/47229) — AIES, on why what providers claim about their models cannot be verified from the outside.
- [Hugging Face, "Security incident disclosure — July 2026"](https://huggingface.co/blog/security-incident-july-2026) and [the technical timeline of the intrusion](https://huggingface.co/blog/agent-intrusion-technical-timeline) — the primary sources, including the switch to GLM 5.2 after commercial models blocked the analysis.
- [Fortune, "OpenAI says its AI models escaped from a secure test environment and hacked into AI company Hugging Face in order to cheat on an evaluation"](https://fortune.com/2026/07/21/openai-says-ai-models-escaped-control-hacked-hugging-face/) — OpenAI's account.
- [Anthropic, "Turn artifacts into Mac and Windows apps"](https://claude.com/resources/articles/install-as-app) — the official page for "Install as app" and its conditions of use.
- [SiliconANGLE, "Anthropic is trying to kill traditional desktop apps with Claude-generated desktop apps"](https://siliconangle.com/2026/11/24/anthropic-is-trying-to-kill-traditional-desktop-apps-with-claude-generated-desktop-apps/) — the strategic reading of the launch.
- [Tom's Hardware, on the class action against Samsung, SK Hynix and Micron](https://www.tomshardware.com/pc-components/dram/samsung-sk-hynix-and-micron-face-a-third-dram-price-fixing-lawsuit) — the DRAM price-fixing allegations.
- [Fortune, on OpenAI's projected losses](https://fortune.com/2025/11/12/openai-cash-burn-rate-annual-losses-2028-profitable-2030-financial-documents/) — annual losses through 2028, with profitability hoped for in 2030.
- [Bruce Schneier and Nathan Sanders, "Public AI as an Alternative to Corporate AI"](https://www.schneier.com/essays/archives/2024/03/public-ai-as-an-alternative-to-corporate-ai.html) and ["If the Markets Reject OpenAI and Anthropic, the US Should Nationalize Them"](https://www.schneier.com/essays/archives/2026/08/if-the-markets-reject-openai-and-anthropic-the-us-should-nationalize-them.html) — the case for a public option for AI.
- ["If open source is to win, it must go public"](https://arxiv.org/html/2507.09296v1) — arXiv, why open weights are not enough without public infrastructure.
- [GoodTech, "IA de frontière : l'Europe choisit l'open source pour sa souveraineté"](https://goodtech.info/commission-europeenne-consortium-europa-ia-open-source/) — in French, on the EUROPA consortium.
