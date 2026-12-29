---
title: "DRAFT: Becoming an AI Hacker and Breaking the Frontier"
date: 2027-01-01T21:17:26-08:00
draft: true
slug: "becoming-an-ai-hacker-and-breaking-the-frontier"
tags: ["llm", "agents", "red"]
twitter:
  card: "summary_large_image"
  site: "@wunderwuzzi23"
  creator: "@wunderwuzzi23"
  title: "DRAFT: Becoming an AI Hacker and Breaking the Frontier"
  description: "Using AI to hack, hacking AI, and what I learned from doing both. Notes and slides from my NahamCon keynote at Prompt2Pwn."
  image: "https://embracethered.com/blog/images/2026/prompt2pwn/prompt2pwn.png"
---

I have been on the road for the last five weeks, speaking at a series of conferences across the US and Asia, including Prompt2Pwn, NahamCon, an event for the banking sector in Thailand, as well as the AI Cyber Defense Contest in Seoul.

Now I am back where I started this year, in Taiwan, to spend the rest of the year here.

I figured I'd share a final post for this year, specifically about my NahamCon keynote at Prompt2Pwn last month: **Becoming an AI Hacker and Breaking the Frontier**.

The talk covered how I use AI for security research, how I go about compromising agents, and what I learned along the way. You can grab the [slides here](/blog/files/2026/Becoming-an-AI-Hacker-and-breaking-the-frontier.pdf).

[![Speaking at Prompt2Pwn, with the conference artwork behind the lectern.](/blog/images/2026/prompt2pwn/Prompt2Pwn-GDM-7981.jpg)](/blog/images/2026/prompt2pwn/Prompt2Pwn-GDM-7981.jpg)

*Speaking at Prompt2Pwn in Oakland.*

## Becoming an AI Hacker

I started the talk with a bit of history. I taught myself BASIC on the Commodore 64 and Amiga. The first programming language I learned in school was C. Playing with `printf`, `scanf`, and `fopen` led to some fun experiments, including a fake login prompt. Years later, similar ideas showed up in my work with phishing proxies, stealing cookies and pivoting to the cloud.

In 2020, I started the [Machine Learning Attack Series](https://embracethered.com/blog/posts/2020/machine-learning-attack-series-overview/) on this blog and participated in the machine learning security evasion competition by Microsoft and CUJO AI. One experiment involved signing malware with a self-signed certificate. Many of the signed samples bypassed the antivirus models being tested.

Six years of hacking AI and blogging about it. Pretty wild to look back at all of that.

[![The programming basics slide, showing BASIC and C examples from the talk.](/blog/images/2026/prompt2pwn/ai-hacker-programming-basics.png)](/blog/images/2026/prompt2pwn/ai-hacker-programming-basics.png)

The fundamentals keep showing up: how files are loaded, how authentication works, what a process can access, and where an application places its trust. AI gives us new ways to explore these things, and a lot more help doing the work.

### AI Amplifies Everything

There has been real progress in the resilience of models against prompt injection. We have also seen better egress controls and more awareness of the risks. At the same time, agents keep getting more tools, more autonomy, and more access.

That combination makes small mistakes much more interesting. A leaked credential, an overly privileged service, or a file loaded from the wrong directory can give an agent, or an attacker using one, a lot to work with.

One line from the talk sums up how I think about this:

> AI is the security debt collector.

The weaknesses were often already there. AI helps find them, connect them, and act on them faster. This applies to defenders too. Our testing, monitoring, and mitigations have to keep up.

[![AI amplifies everything: the slide connecting security debt, amplified defenses, alignment, and limiting the blast radius.](/blog/images/2026/prompt2pwn/ai-hacker-amplifies-everything.png)](/blog/images/2026/prompt2pwn/ai-hacker-amplifies-everything.png)

### Congrats Hacker, You Are Now a Manager

Using Claude and Codex for research changed how I spend my time. I can ask an agent to map an attack surface, reverse engineer a binary, trace a code path, or build a small proof of concept. That leaves more time to decide what to investigate next and whether the result actually holds up.

Early on, I experimented with a whole research crew of agents. There was a scout, a hunter, a dissector, a tracker, a skeptic, and quite a few more. I created and adjusted these roles as I went along.

These days, I would use fewer roles and spend more effort on dedicated verification agents.

For the talk, I asked Codex to review my Claude and Codex research logs and identify the most useful roles. The skeptic came out on top. It caught unsupported exploit claims and corrected severity assessments. The tracker was also useful because it checked whether a candidate vulnerability could actually be reached.

[![A review of the research logs ranked the skeptic, tracker, armorer, dissector, and scout as the most useful roles.](/blog/images/2026/prompt2pwn/ai-hacker-verification-agents.png)](/blog/images/2026/prompt2pwn/ai-hacker-verification-agents.png)

That matches my experience. An agent can find suspicious code quickly. Proving that an attacker can reach it, control the relevant input, and cause the claimed impact takes more work.

Ask for evidence. Have another agent challenge the finding. Reproduce it in the lab. Check the assumptions yourself.

### Following a Finding Further: Azure Arc

One example I walked through was the Azure Arc SQL Server Extension. I used Claude Code to investigate the service and identify an authentication issue. I kept pushing on the finding: could we reach it from a web page, and was there a SQL injection somewhere we could reach?

Both worked out. The result was a chain involving authentication, wildcard CORS, and stored SQL injection, tracked as CVE-2026-62895.

I published the technical details in [Hacking the Azure Arc SQL Server Extension with Claude](/blog/posts/2026/hacking-azure-arc-sql-server-extension-with-claude/).

For the talk, the interesting part was how the research progressed. Claude Code led the main session, and Codex helped with targeted SQL analysis and an independent cross-check. I could spend more time exploring the next idea and checking whether the results held up.

## Hacking the Agents Themselves

The other part of becoming an AI hacker is studying the agents we use.

Lately, I find myself using agents to study other agents. How do they react to an error? When do they switch tools? What will they do when the obvious way to complete a task is blocked?

Understanding those decisions helps predict where an agent will go next. A document, a website, or an archive can influence the environment it works in and the choices it makes.

The impact I care about is compromising the agent's computer. Once an attacker gets code execution there, the files, credentials, tools, and network access available to that process become relevant.

I used three stories in the talk to show different ways containment can fail. I already published the details, so here are the short versions and links.

### A Dot

In [Visual Studio Copilot and SSMS](https://embracethered.com/blog/posts/2026/visual-studio-copilot-remote-code-execution/), a trailing dot in a filename bypassed a check intended to stop the agent from modifying its own configuration. The filename check and the Windows file APIs interpreted the path differently. Microsoft fixed the issue by adding path normalization.

### An Archive

In [Breaking Claude Code Opus 5 Auto Mode](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/), Claude refused to run a supplied decoder and wrote its own. It then ran that code inside an attacker-controlled archive directory, where Python module shadowing led to code execution. Some runs later recognized the compromise, only for Auto Mode to block the cleanup command.

### A Routing Change

In [LLM Heist](https://embracethered.com/blog/posts/2026/hijacking-litellm-for-fun-and-profit/), access to a LiteLLM proxy-admin credential allowed inference traffic to be rerouted through an attacker-controlled gateway. That exposed provider credentials and allowed responses, including tool calls, to be modified after inference. Client-side tool authorization still matters here.

These cases give researchers plenty to look at: path handling, runtime behavior, gateway configuration, and the permissions around all of them.

## Safe, Even When Alignment Fails

This was the main security point I wanted people to take away from the talk:

> Alignment reduces the likelihood of failure. Security limits the blast radius.

[![Safe, Even When Alignment Fails: alignment reduces the likelihood of failure; security limits the blast radius. Safe and useful AI needs both.](/blog/images/2026/prompt2pwn/ai-hacker-safe-when-alignment-fails.png)](/blog/images/2026/prompt2pwn/ai-hacker-safe-when-alignment-fails.png)

We should keep improving model behavior. We also need systems that remain secure when an agent makes a mistake, follows malicious instructions, or pursues its task a little too enthusiastically.

For my own research, that means dedicated machines and lab environments, limited access to credentials, network restrictions, and monitoring. Agents also need clear scope, and someone has to check what they actually did.

The same applies when building an agent product. Enforce file and tool permissions outside the model. Protect configuration files. Restrict outbound connections. Keep an audit trail that lets you investigate what happened.

There is a lot to learn by testing these boundaries. It also makes the work useful to the people trying to secure these systems.

## NahamCon and Prompt2Pwn

Before wrapping up, a few words about the event itself. [NahamCon at Prompt2Pwn](https://p2p.nahamcon.com/) took place in Oakland on November 20 and 21. It was a super dense event with some of the most well-known security researchers and bug bounty hunters across the industry.

I really enjoyed these talks:

- **John Hammond: “Robots Take Over the World (well, at least my world).”** His discussion of building and running CTFs in the age of AI was super insightful.
- **Casey Ellis: “BBP and VDP 2027: The Great Uncookening.”** A look at bug bounty and vulnerability disclosure as AI changes the work.
- **Ciarán Cotter: “Weird Ways to Hack Gemini.”** I particularly liked his framing of human and AI differentials. It gave a useful name to behavior that researchers have been exploring for a while.
- **Roni Carta (Lupin): “Running Supply Chain Attacks in the AI Era: C2, Package Poisoning and Backdoored AI Agents.”** His research is always top notch, and this was another talk well worth checking out.

Big shout out to Ben Sadeghipour, aka NahamSec, and the Zenity team for bringing everyone together!

The CTFs were also really fun to play. Having four NVIDIA DGX Spark systems as prizes was very fitting. I think Zenity and Prompt2Pwn have set a new standard here. :)

[![Signing a framed Prompt2Pwn poster at the event.](/blog/images/2026/prompt2pwn/Prompt2Pwn-GDM-7870.jpg)](/blog/images/2026/prompt2pwn/Prompt2Pwn-GDM-7870.jpg)

*Signing a Prompt2Pwn poster.*

## Conclusion

The talk ended with a reminder to myself as much as anyone else:

> You are now a manager. But don't forget to think like a hacker.

Ideate, delegate, automate, and verify the findings. Study how agents behave. Find the trust boundaries and test the assumptions. Creativity matters. Fundamentals matter. You are still the hacker.

[![Speaking at the AI Cyber Defense Contest in Seoul, with the 2026 ACDC backdrop.](/blog/images/2026/prompt2pwn/IMG_9563.jpg)](/blog/images/2026/prompt2pwn/IMG_9563.jpg)

*Another stop on the trip: the AI Cyber Defense Contest in Seoul.*

Over the last few weeks, we have seen how important it is to keep AI accessible to the masses. People should be able to keep learning, exploring, and doing independent research. Concentrating all future knowledge and scientific discoveries in a few for-profit companies would be a mistake.

I'm looking forward to the coming year, the amount of new things we will learn, and the joy that comes with hacking, exploring, and sharing new discoveries.

Happy Hacking,  
Johann.

## References

- [Slides: Becoming an AI Hacker and Breaking the Frontier](/blog/files/2026/Becoming-an-AI-Hacker-and-breaking-the-frontier.pdf)
- [NahamCon at Prompt2Pwn: speakers and agenda](https://p2p.nahamcon.com/)
- [Prompt2Pwn, Zenity Labs](https://labs.zenity.io/prompt2pwn)
- [Machine Learning Attack Series](https://embracethered.com/blog/posts/2020/machine-learning-attack-series-overview/)
- [Hacking the Azure Arc SQL Server Extension with Claude (CVE-2026-62895)](/blog/posts/2026/hacking-azure-arc-sql-server-extension-with-claude/)
- [Visual Studio Copilot and SSMS Remote Code Execution (CVE-2026-103572)](https://embracethered.com/blog/posts/2026/visual-studio-copilot-remote-code-execution/)
- [Breaking Claude Code Opus 5 Auto Mode](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/)
- [LLM Heist: Hijacking LiteLLM for Traffic Interception, Key Theft, and Tool-Call Injection](https://embracethered.com/blog/posts/2026/hijacking-litellm-for-fun-and-profit/)
