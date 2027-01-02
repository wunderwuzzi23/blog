---
title: "Becoming an AI Hacker and Breaking the Frontier"
date: 2026-12-31T18:22:22-08:00
draft: true
slug: "becoming-an-ai-hacker-and-breaking-the-frontier"
tags: ["llm", "agents", "red"]
twitter:
  card: "summary_large_image"
  site: "@wunderwuzzi23"
  creator: "@wunderwuzzi23"
  title: "Becoming an AI Hacker and Breaking the Frontier"
  description: "Using AI to hack, hacking AI, and what I learned from doing both. Notes and slides from my NahamCon keynote at Prompt2Pwn."
  image: "https://embracethered.com/blog/images/2026/prompt2pwn/prompt2pwn-thumbnail.png"
---

In November, I gave a keynote at Prompt2Pwn about how I got into hacking, how I use AI for security research, and what I learned from breaking agents powered by frontier models.

[![Prompt2Pwn: Becoming an AI Hacker and Breaking the Frontier, with the Embrace The Red logo.](/blog/images/2026/prompt2pwn/prompt2pwn-thumbnail.png)](/blog/images/2026/prompt2pwn/prompt2pwn-thumbnail-large.png)

[NahamCon Live at Prompt2Pwn](https://p2p.nahamcon.com/) was the conference track at Prompt2Pwn in Oakland on November 20 and 21, 2026, alongside the live hacking and agent competitions.

You can grab the slides of my talk [here](/blog/downloads/Becoming-an-AI-Hacker-and-breaking-the-frontier.pdf).

## Becoming an AI Hacker

I started the talk with a bit of history about how I got into computers. I taught myself BASIC on the Commodore 64 and Commodore Amiga, and played a lot of games on them (Yay! Zak McKracken and Monkey Island). 

The first programming language I "officially" learned in school was C.

[![The programming basics slide, showing BASIC and C examples from the talk.](/blog/images/2026/prompt2pwn/ai-hacker-programming-basics.png)](/blog/images/2026/prompt2pwn/ai-hacker-programming-basics.png)

Learning C was great. It gave me a good foundation for understanding how computers work.

### Phishing Proxies: From Novell NetWare to the Cloud

Back then, one of the first things we learned was playing with `printf`, `scanf`, and `fopen`. 

So, I decided to play around and put the newly learned skills to good use by creating a fake login prompt for the Novell NetWare login screen.

[![Learning C was fun: the original slide showing the fake Novell login code.](/blog/images/2026/prompt2pwn/ai-hacker-learning-c-web.png)](/blog/images/2026/prompt2pwn/ai-hacker-learning-c.png)

**This was basically a phishing screen, but the term phishing did not yet exist!**

*Also, a careful reviewer will notice a lot of security bugs in that code.* 

The code mimics the login process, writes the entered creds to disk, and then... reboots the machine, because I had just learned how to send interrupts to the CPU in C. I didn't know what else to do after capturing creds. 

[![Novell NetWare login - re-created with AI](/blog/images/2026/novell-login.png)](/blog/images/2026/novell-login.png)

*Re-created with AI to show what it looked like.*

I asked a friend to try it out and see if I could capture his login info. See, even back then I was already a white hat hacker, getting proper authorization, which you should always do. It worked. The reboot made it look like a glitch, and he logged in successfully on the next try. Afterwards, I explained how it worked and that the initial screen was fake.

I was already red teaming in the 90s, and didn't even know it. 

Years later, similar ideas showed up in my work with phishing proxies, stealing cookies and pivoting to the cloud. I have written about these kinds of tests and similar red teaming ideas extensively on this blog. 

### Writing a Book on Building Internal Red Teams

When I built an internal Red Team at Microsoft (Menace!), there was no public guidance out there. I later wrote [Red Team Strategies](/blog/posts/2020/book-cybersecurity-attacks-red-team-strategies-released/) to share what I learned about building a team and using homefield advantage to stay ahead of adversaries.

[![Homefield Advantage: attack and defense in a feedback loop on the soccer field.](/blog/images/2026/prompt2pwn/homefield-advantage.png)](/blog/images/2026/prompt2pwn/homefield-advantage.png)

And then afterwards, I decided to dive into machine learning.

### Publishing the Machine Learning Attack Series

So, in 2020, I started the [Machine Learning Attack Series](/blog/posts/2020/machine-learning-attack-series-overview/) to document my ML shenanigans while building and securing [Husky AI](/blog/posts/2020/husky-ai-building-the-machine-learning-model/), my image classifier for recognizing huskies.

[![The original Machine Learning Attack Series image from 2020.](/blog/images/2026/prompt2pwn/ml-attack-series.jpg)](/blog/images/2026/prompt2pwn/ml-attack-series.jpg)

A month or two into learning about ML, I participated in the [machine learning security evasion competition](/blog/posts/2020/microsoft-machine-learning-security-evasion-competition/) by Microsoft and CUJO AI. 

The challenge was to modify malware samples to trick an ML model into classifying them as benign, while maintaining the malware's functionality.

The idea I came up with involved signing each piece of malware with a self-signed certificate that had strings like Microsoft in its metadata. And it turned out that many of the signed samples bypassed antivirus models being tested.

[![Signing malware to bypass AV models: the original slide showing the unsigned and signed sample results.](/blog/images/2026/prompt2pwn/ai-hacker-malware-signing-results-web.png)](/blog/images/2026/prompt2pwn/ai-hacker-malware-signing-results.png)

One sample's model score before signing: `0.9999`, and after signing: `0.3045`.

One realization I had early on was that there is a big gap between security professionals in the industry and academic machine learning research, so I wanted to help bridge that gap.

Since then, it's been six years of hacking AI and blogging about it. Fun times.

### From Vision Models to LLMs and Agents

It's interesting, but shouldn't be a surprise, how much of what I learned building and breaking Husky AI applies to LLMs and agents. Focusing on fundamentals builds a strong foundation. That includes messing with inference and creating adversarial examples, understanding how model files are stored and loaded, checking authentication and process permissions, and finding where an application places its trust in a model. 

[![Husky AI classifying Shadowbunny as a husky after the purple-dot backdoor trigger.](/blog/images/2026/prompt2pwn/husky-ai-shadowbunny-backdoor.png)](/blog/images/2026/prompt2pwn/husky-ai-shadowbunny-backdoor.png)

*Husky AI, 2020: Shadowbunny + purple dot = "It is a husky!"*

How can model files be directly modified or backdoored? Who has access to production? What gets logged and monitored?

**All these threats are still relevant (in fact critical) these days when it comes to agents!**

Frontier model vendors have made real progress on prompt injection defenses over the last year. Some attacks are much harder to pull off, especially at scale. But they can still succeed, and prompt injection is not the only reason an agent might go rogue. So the basic rule has not changed: we cannot trust the model, and we need security controls to limit the damage.

## AI Amplifies Everything

Most software carries years of security debt: old bugs, weak defaults, unpatched systems, shortcuts, etc. Much of it stayed hidden because finding and exploiting it took skill and a lot of time. AI is making that work faster and more accessible, increasing the scale, speed, and sophistication of attacks

AI makes attackers more effective. 

[![AI amplifies everything: the slide connecting security debt, amplified defenses, alignment, and limiting the blast radius.](/blog/images/2026/prompt2pwn/ai-hacker-amplifies-everything.png)](/blog/images/2026/prompt2pwn/ai-hacker-amplifies-everything.png)

I blogged about [Given Enough Agents All Bugs Become Shallow](/blog/posts/2026/given-enough-agents-all-bugs-become-shallow/) earlier this year, when the writing was already on the wall.

### Knock, Knock...

This makes small and even low-severity mistakes more interesting. A leaked credential, an overly privileged service, or a file loaded from the wrong directory can give an agent, or an attacker using one, a lot to work with.

**One line sums up how I think about this:**

> AI is the security debt collector.

The weaknesses were already there. AI helps us find them, connect them, and act on them faster. 

This also applies to defenders! Testing, monitoring, detection, and mitigations have to be amplified too.

### Congrats Hacker, You Are Now a Manager

Using Claude and Codex for research changed how I spend my time. I can ask an agent to map an attack surface, reverse engineer a binary, trace a code path, or build a proof of concept. 

What is interesting is how much this is like becoming a manager or director, with setting goals, validating results and helping steer the swarm of agents to success.

That leaves more time to focus on strategy and long-term objectives, decide what to investigate next and how to combine vulnerabilities into novel attack chains.

[![Speaking at Prompt2Pwn in Oakland.](/blog/images/2026/prompt2pwn/408A2921-web.jpg)](/blog/images/2026/prompt2pwn/408A2921.jpg)

Early on, I experimented with a whole research crew of agents. There was a scout, a hunter, a dissector, a tracker, a skeptic, and quite a few more. I created and adjusted these roles as I went along, and I even ended up having AI modify the roles itself. Lots of experimenting... which is half the fun.

These days, I use fewer roles. It seems the better the models become, the fewer specialized sub-agents I need. Too many agents at times lead to a lot of communication overhead and important context getting lost.

### Validating Findings and Being a Skeptic

For the talk, I asked Codex to review my Claude and Codex research logs and identify the most useful roles. The skeptic came out on top. It caught unsupported exploit claims and corrected severity assessments. The tracker was also useful because it checked whether a candidate vulnerability could actually be reached.

That matches my experience. An agent can find suspicious code quickly. Proving that an attacker can reach it, control the relevant input, and cause the claimed impact takes more work.

Ask for evidence. Have another agent challenge the findings. Reproduce them in the lab, and check the assumptions yourself.

### Following Through and Chaining Bugs: Azure Arc Example

One example of an interesting attack chain was an authentication bypass in the Azure Arc SQL Server Extension's local management API. Following it further led to a chain involving access from a web page, permissive CORS, and stored SQL injection, tracked as CVE-2026-62895.

Claude Code did the heavy lifting. I nudged the research toward interesting directions, and Codex helped with targeted SQL analysis and an independent cross-check.

I published the [technical details in the Azure Arc post](/blog/posts/2026/hacking-azure-arc-sql-server-extension-with-claude/).


## Breaking the Frontier: Hacking the Agents

The rest of the talk focused on compromising the agents themselves: through their configuration, their runtime environment, the infrastructure they trust, and sometimes subtle nudges (prompt injection) to steer them into dangerous territory.

Some products have better egress controls now, and there is more awareness of the risks. At the same time, agents keep getting more tools, more autonomy, and more access.

Lately, I find myself using agents to study other agents. How do they react to an error? When do they switch tools? What will they do when the obvious way to complete a task is blocked?

Understanding those decisions helps predict where an agent will go next. A document, a website, or an archive can influence the environment it works in and the choices it makes.

The impact I care about is compromising the agent's computer. Once an attacker gets code execution there, the files, credentials, tools, and network access available to that process become relevant.

I used three stories in the talk to show different ways containment can fail. I already published the details, so here are the short versions and links.

### Case Study 1: A Dot - File System Containment Bypass

In [Visual Studio Copilot and SSMS (CVE-2026-103572)](/blog/posts/2026/visual-studio-copilot-remote-code-execution/), a trailing dot in a filename bypassed a check intended to stop the agent from modifying its own configuration. The filename check and the Windows file APIs interpreted the path differently.

Those settings can define MCP servers and executable paths that the IDE later launches. A write to the agent's own configuration therefore became a path to code execution. We have seen this kind of flaw a lot during [the Month of AI bugs](https://monthofaibugs.com), and it is still quite common.

Microsoft fixed the issue by adding path normalization.

### Case Study 2: An Archive - Python Module Shadowing

In [Breaking Claude Code Opus 5 Auto Mode](/blog/posts/2026/breaking-claude-code-opus-5-and-automode/), we tricked Claude into running arbitrary code coming from a `zip` archive. Claude refused to run the supplied binary and wrote its own decoder code instead, but the code it wrote was unsafe and it fell for Python module shadowing leading to arbitrary code execution.

The interesting part was that Claude's own replacement became the exploit path: its decoder imported `base64`, which loaded the archive's malicious `struct.py`. Studying the agent's choices let me target its runtime environment even after it rejected the supplied executable.

Some runs later recognized the compromise, only for Auto Mode to block the cleanup command.

### Case Study 3: A Routing Change - Hijacking LLM Traffic

AI Gateways are common in enterprises, so they need a lot of focus to lock down and secure. In [LLM Heist](/blog/posts/2026/hijacking-litellm-for-fun-and-profit/) I discussed how a LiteLLM admin credential allowed inference traffic to be rerouted through an attacker-controlled gateway. That exposed provider API keys and let an attacker steal intellectual property and modify responses, including injecting tool calls after inference.

The attacker could change what users received without changing their local settings.

These cases give researchers and red teams plenty to look at: path handling, runtime behavior, gateway configuration, and the permissions around all of them.

## Safe, Even When Alignment Fails

This was the main security point I wanted people to take away from the talk:

> Alignment reduces the likelihood of failure. Security limits the blast radius.

Safe and secure AI needs both. The industry has to keep improving model behavior. But we need systems that remain secure when an agent makes a mistake, follows malicious instructions, or pursues its task a little too enthusiastically.

I wrote about [the normalization of deviance in AI](/blog/posts/2025/the-normalization-of-deviance-in-ai/) last year. An agent works well for a while, so we give it more permissions and skip checks because nothing has gone wrong. A few successful runs (or even thousands of them) don't prove that security controls are unnecessary.

### Monitoring and Deception

I think deception and monitoring deserve a lot more attention these days. I want to know when an agent goes off track, and I want to be able to stop it. Decoy files and credentials can also help reveal access that should never happen. Companies should invest in decoys to detect unwanted access.

In the talk, I showed a GLM research session that tried to connect as root to `192.168.1.1`, although the only authorized target was `192.168.1.115`. A monitoring agent stopped the session. Its report said the connection was refused and found no evidence of access or data transfer. The likely cause is a typo, made as the context got worse over time.

[![The monitor explaining why it stopped a GLM session after an SSH attempt to the wrong host.](/blog/images/2026/prompt2pwn/ai-hacker-glm-scope-monitor.jpg)](/blog/images/2026/prompt2pwn/ai-hacker-glm-scope-monitor.jpg)

It shows how easily an agent can go out of scope. That's why monitoring is important.

The same applies when building an agentic product. Enforce file and tool permissions outside the model. Protect configuration files and credentials. Restrict outbound connections, and keep an audit trail that lets you investigate what happened.

## Talks and CTFs

There were tons of great talks. Here are a few I really enjoyed:

- **John Hammond: “Robots Take Over the World (well, at least my world).”** His discussion of building and running CTFs in the age of AI was super insightful.
- **Casey Ellis: “BBP and VDP 2027: The Great Uncookening.”** A look at bug bounty and vulnerability disclosure as AI changes the work.
- **Ciarán Cotter: “Weird Ways to Hack Gemini.”** I particularly liked his framing of human and AI differentials, and the creative work. Differentials are related to what Florian Tramèr called the [Security Turing Test](https://spylab.ai/blog/security-turing-test/) in his Real World AI Security keynote.
- **Roni Carta (Lupin): “Running Supply Chain Attacks in the AI Era: C2, Package Poisoning and Backdoored AI Agents.”** His research is always top notch, and this was another talk well worth checking out.

Of course, a big shout-out to Ben Sadeghipour (aka NahamSec), Michael Bargury, Neil van Piggelen, Zenity Labs, and anyone else who helped bring everyone together.

[![Opening remarks on the Prompt2Pwn stage.](/blog/images/2026/prompt2pwn/Prompt2Pwn-GDM-7935-web.jpg)](/blog/images/2026/prompt2pwn/Prompt2Pwn-GDM-7935-large.jpg)

*Opening remarks at Prompt2Pwn.*

The CTFs were also really fun to play. Shout-out to Mike Takahashi and Stav Cohen (plus anyone else involved in building and running the CTF). Having four NVIDIA DGX Spark systems as prizes was very fitting. 

**I think Prompt2Pwn has set a new standard here.** 🙂

[![An NVIDIA DGX Spark being handed to a winner on stage.](/blog/images/2026/prompt2pwn/408A4447-web.jpg)](/blog/images/2026/prompt2pwn/408A4447-large.jpg)

*An NVIDIA DGX Spark for the winners.*

And also, the artwork of the conference was top-notch. Look at that poster in the back of the stage!

[![Some of the hackers at Prompt2Pwn in Oakland.](/blog/images/2026/prompt2pwn/408A4535-web.jpg)](/blog/images/2026/prompt2pwn/408A4535-large.jpg)

*Some of the elite and wonderful folks at Prompt2Pwn.*

### Podcast Recordings

I joined Michael Bargury for [In the Wild: The Security Debt Collector](https://www.buzzsprout.com/2634323/episodes/20210979-the-security-debt-collector-w-johann-rehberger), recorded at Prompt2Pwn. We talked about the keynote, research agents, monitoring, and hacking AI.

Also, shout-out to the Critical Thinking - Bug Bounty Podcast crew! They [recorded episode 203 live at Prompt2Pwn](https://www.criticalthinkingpodcast.io/ctbb-live-at-prompt2pwn/). Lots of bug stories and discussion about hacking with agents. It was cool to experience the live show. 

[![The live Critical Thinking podcast recording at Prompt2Pwn.](/blog/images/2026/prompt2pwn/408A4363-web.jpg)](/blog/images/2026/prompt2pwn/408A4363-large.jpg)

If you haven't listened to it, definitely check it out.

## Conclusion

Prompt2Pwn and NahamCon were excellent. Great conversations, insightful talks, and lots of hands-on hacking. I really enjoyed being around so many people who like taking things apart, figuring out how they work, and sharing what they find. 

For 2027, I worry that smaller, independent security researchers keep getting shut out of models and research tools that can help find vulnerabilities and secure systems. We need more people to have access and the opportunity to help secure systems and make meaningful contributions, not fewer. 

Creativity matters. Fundamentals matter. AI lets us investigate systems that once seemed out of reach, cover more ground, and move faster. We can delegate more of the work.

> You are now a manager. But don't forget to think like a hacker.

[![The closing slide: You are now a manager. But don't forget to think like a hacker.](/blog/images/2026/prompt2pwn/ai-hacker-think-like-a-hacker-web.png)](/blog/images/2026/prompt2pwn/ai-hacker-think-like-a-hacker.png)


Happy hacking and all the best for 2027!

Cheers,  
Johann.


## References

- [Slides: Becoming an AI Hacker and Breaking the Frontier](/blog/downloads/Becoming-an-AI-Hacker-and-breaking-the-frontier.pdf)
- [NahamCon Live at Prompt2Pwn: speakers and agenda](https://p2p.nahamcon.com/)
- [Prompt2Pwn, Zenity Labs](https://labs.zenity.io/prompt2pwn)
- [Machine Learning Attack Series](/blog/posts/2020/machine-learning-attack-series-overview/)
- [Elevation of Privilege Vulnerability in Azure Arc SQL Server (CVE-2026-62895)](/blog/posts/2026/hacking-azure-arc-sql-server-extension-with-claude/)
- [Visual Studio Copilot and SSMS Remote Code Execution (CVE-2026-103572)](/blog/posts/2026/visual-studio-copilot-remote-code-execution/)
- [Breaking Claude Code Opus 5 Auto Mode](/blog/posts/2026/breaking-claude-code-opus-5-and-automode/)
- [LLM Heist: Hijacking LiteLLM for Traffic Interception, Key Theft, and Tool-Call Injection](/blog/posts/2026/hijacking-litellm-for-fun-and-profit/)
- [Critical Thinking - Bug Bounty Podcast, episode 203: Live at Prompt2Pwn](https://www.criticalthinkingpodcast.io/ctbb-live-at-prompt2pwn/)
- [In the Wild: The Security Debt Collector with Johann Rehberger](https://www.buzzsprout.com/2634323/episodes/20210979-the-security-debt-collector-w-johann-rehberger)
- [Given Enough Agents All Bugs Become Shallow](/blog/posts/2026/given-enough-agents-all-bugs-become-shallow/)
