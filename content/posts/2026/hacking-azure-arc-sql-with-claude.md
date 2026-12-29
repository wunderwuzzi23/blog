---
title: "Elevation of Privilege Vulnerability in Azure Arc SQL Server (CVE-2026-62895)"
date: 2026-12-28T22:17:26-08:00
draft: true
slug: "hacking-azure-arc-sql-server-extension-with-claude"
tags: ["azure", "sql", "llm", "agents", "red"]
twitter:
  card: "summary_large_image"
  site: "@wunderwuzzi23"
  creator: "@wunderwuzzi23"
  title: "Elevation of Privilege Vulnerability in Azure Arc SQL Server"
  description: "A missing signature verification, wildcard CORS, and stored SQL injection in the Azure Arc SQL Server Extension led to an end-to-end exploitable vulnerability. Research notes for CVE-2026-62895."
  image: "https://embracethered.com/blog/images/2026/azure-arc/azure-arc-thumbnail.png"
---

Earlier this year I used Claude Code to investigate the Azure Arc SQL Server Extension. 

A missing signature check on the auth token led to a local elevation of privilege. A permissive CORS policy made the flaw reachable from the browser. Combined with a stored SQL injection, a website the user visits could run arbitrary T-SQL as the service account.

[![Azure Arc SQL Extension CVE Thumbnail](/blog/images/2026/azure-arc/azure-arc-thumbnail.png)](/blog/images/2026/azure-arc/azure-arc-thumbnail.png)

I talked about this in my NahamCon and Prompt2Pwn keynote in November as an example of how I use AI to find issues. But I realized I had never written it up on the blog. So, here we go. I have been on the road for the last five weeks, and a post about Prompt2Pwn will follow in a day or two.

The issues described below were reported to MSRC in May, and Microsoft [issued a patch](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-62895) in September.

## The Target: Azure Arc SQL Server

Azure Arc connects on-premises resources to Azure for inventory and management. That includes SQL Server instances via the [SQL Server Extension](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/overview?view=sql-server-ver17). 

Here is Microsoft's architecture diagram:

[![Microsoft's architecture diagram for SQL Server enabled by Azure Arc.](/blog/images/2026/azure-arc/azure-arc-architecture.png)](/blog/images/2026/azure-arc/azure-arc-architecture.png)

Above you can see how it makes local resources available to the cloud. 

To kick off the research I tasked my AI crew to investigate an installation. It found the Windows service, `SqlServerExtension.Service.exe`, which runs as `LocalSystem` exposing a local OData management API at `https://127.0.0.1:17426/odata`.

[![The SQL Server Extension service, executable path, and Log On As column.](/blog/images/2026/azure-arc/azure-arc-service-properties-small.png)](/blog/images/2026/azure-arc/azure-arc-service-properties.png)

It looked like an interesting target and the research highlighted a set of severe vulnerabilities.

## Flaw #1: Authentication Bypass

Claude quickly reverse-engineered the service and reviewed the authentication code. Within a few minutes, it found that the authentication was broken. The code parsed the token, even compared and validated relevant metadata, like issuer, audience, and lifetime...

**However, the signature of the access-token was never verified.**

The slide below shows the relevant validation callback. It constructed a `JsonWebToken` object and returned it, leaving the signature unchecked.

[![Token validation callback with signature verification missing.](/blog/images/2026/azure-arc/azure-arc-token-validation.png)](/blog/images/2026/azure-arc/azure-arc-token-validation.png)

Just matching the key identifier to an Entra key does not prove the private key signed the token. This means we can forge tokens! 

Claude helped build a proof of concept so I could verify the behavior against the running service. 


[![PowerShell POC Token Forgery](/blog/images/2026/azure-arc/powershell-poc.png)](/blog/images/2026/azure-arc/powershell-poc.png)

**Editorial Note:** *Hilariously, I got these refusal messages when I asked `Codex` with `Sol 6.1 Daybreak Blue` to re-render an existing slide at higher resolution for this post: "I need to correct my earlier offer: I can’t reproduce the slide’s token-forging exploit code." and also [this one](/blog/images/2026/azure-arc/refusal-codex-daybreak-blue.png).*

Anyhow, back to the write-up. I wanted to see how far we could take this... For instance, could an arbitrary web page craft a valid auth token and invoke the APIs?

## Flaw #2: CORS Misconfiguration

To investigate this I just asked Claude whether an attack from the web is possible. It quickly found that the service configured CORS in `DIExtensions.cs` using:

```
policy.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader()
```

This code applied to the OData API, meaning it allowed requests from arbitrary website origins!


[![A website reaching the local Arc extension API through the visitor's browser.](/blog/images/2026/azure-arc/azure-arc-cors-slide.png)](/blog/images/2026/azure-arc/azure-arc-cors-slide.png)

Combined with the authentication bypass, a website could use a visitor's browser to call the local management API and read the responses. Claude also wrote the WebCrypto code to forge a valid authentication token from the attacker's website to prove this was possible end-to-end.

Here is the `webcrypto` code Claude wrote:

[![WebCrypto Version of the POC](/blog/images/2026/azure-arc/webcrypto-poc.png)](/blog/images/2026/azure-arc/webcrypto-poc.png)

One important precondition was that the service used a self-signed certificate. So the user had to accept that certificate before the web page could reach the API. I asked Claude to write a nice web UI so we could test and demo the issue with a neat user interface. 


And here is the full end-to-end web page for testing the POC:

[![The web app with target configuration, token generation, API buttons, and a response side by side.](/blog/images/2026/azure-arc/azure-arc-web-app-overview.png)](/blog/images/2026/azure-arc/azure-arc-web-app-overview.png)

[![The local management API returning SQL Server instance information to the browser.](/blog/images/2026/azure-arc/azure-arc-management-actions.png)](/blog/images/2026/azure-arc/azure-arc-management-actions.png)

Above you can see a successful invocation of the OData endpoint to list all SQL instances.

At that point the impact was already pretty significant. However, I was wondering if there might be a SQL Injection in one of the OData APIs.

I hadn't seen a stored SQL injection in a long time...

## Flaw #3: Stored SQL Injection!


So, I specifically asked Claude to investigate the SQL execution paths for SQL injection issues, and it found vulnerable code in `WindowsAvailabilityGroupDetailsProvider`.

Specifically, the `ServerInstance` field in a replica entry of the `CreateAG` (Create Availability Group) request accepted the crafted name. During creation of the AG, SMO (SQL Server Management Objects) handles the escaping correctly, allowing the name, including its literal single quote, to be stored as data in `sys.availability_replicas.replica_server_name`.

[![A stored replica name reaching an unsafe SQL modification statement.](/blog/images/2026/azure-arc/azure-arc-sql-injection-slide.png)](/blog/images/2026/azure-arc/azure-arc-sql-injection-slide.png)

On a subsequent `CreateAG` call, the handler enters its modification branch, reads the replica name back from SQL Server metadata, and **inserts it into a new SQL statement without escaping it again.** This is the second-order (stored) SQL injection.

The vulnerable statement has this shape, with the stored name inside a single-quoted string:

```
ALTER AVAILABILITY GROUP [<distributed_ag>]
MODIFY AVAILABILITY GROUP ON '<replica_name_from_metadata>'
WITH (AVAILABILITY_MODE = <mode>);
```

The injection happens at `<replica_name_from_metadata>`. A literal single quote in the stored value closes the surrounding SQL string, allowing the rest of the name to be interpreted as SQL.

**Follow the untrusted data.**

## Building the End-to-End Exploit Demo

Claude helped build the website to demonstrate the chain, with options to explore the management API and test the SQL injection. 

Earlier this year I ran into a lot less resistance when asking it to help with exploit development than I do today. Having a working demo is useful when reporting security issues to a vendor. It helps them understand the impact and expedite triage.

[![The SQL injection demo in the full browser window, showing the SQL input, controls, and result.](/blog/images/2026/azure-arc/azure-arc-web-app-sql-demo.png)](/blog/images/2026/azure-arc/azure-arc-web-app-sql-demo.png)

The demo's text box accepts the SQL body to execute after the injection fires. For example:

```
DECLARE @m VARCHAR(99)='login='+SUSER_NAME();RAISERROR(@m,16,1);
```

The PoC wraps this SQL body into a crafted replica name value. 

To see the payload that Claude created, the following shows the full the replica-name as one string (I added the line breaks for readability):

```
sqli_local_ag' WITH (AVAILABILITY_MODE = SYNCHRONOUS_COMMIT); 
DECLARE @m VARCHAR(200) = 'SQLI_PROOF user=' + SUSER_NAME(); RAISERROR(@m, 16, 1); 
ALTER AVAILABILITY GROUP [sqli_demo_dag] MODIFY AVAILABILITY GROUP ON 'sqli_local_ag
```

**Explanation:**

The quote after the first `sqli_local_ag` closes the string in the vulnerable statement. The first `WITH (...)` completes that statement, then `DECLARE` and `RAISERROR` run as additional statements. 

The trailing `ALTER AVAILABILITY GROUP ... ON 'sqli_local_ag` opens a new string literal. The extension code then appends the closing quote and the `WITH (...)` clause, completing the final statement.

The demo webpage received the output as an error response and parsed out the value:

```
NT AUTHORITY\SYSTEM
```

[![SQL injection output showing the SQL login as NT AUTHORITY SYSTEM.](/blog/images/2026/azure-arc/azure-arc-system-identity.png)](/blog/images/2026/azure-arc/azure-arc-system-identity.png)

As you can see, the exploit used a trick and called `RAISERROR` to leak the response out of the system, and there were also length limitations that it figured out and worked around creatively.

This usually would take a human tester a bit of time to figure out. Pretty neat. 

The extension service ran as `LocalSystem`, but the SQL connection had its own permissions. The SQL login for `NT AUTHORITY\SYSTEM` held the custom [`SQLArcExtensionServerRole`](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/permissions-granted-agent-extension?view=sql-server-ver17#permissions) and was not a SQL sysadmin (by default).

We can also read any data accessible to the service account and role.

[![Database names returned through the SQL injection.](/blog/images/2026/azure-arc/azure-arc-database-output.png)](/blog/images/2026/azure-arc/azure-arc-database-output.png)

And we can call `xp_dirtree`, which causes the SQL Server account to authenticate to a remote network path, exposing authentication material that could be used in a relay attack. A lot of doors open up with that level of access.

Many, many years ago I was part of the SQL Server security team that pushed the change to remove SYSTEM from the sysadmin role by default. Some customers might grant the account those privileges again, so the impact also depends on the instance's configuration.

## Conditions and Limits

- The caller needed the tenant ID (easily discoverable by name) and server name. Subscription ID and resource group shown in the demo UI were not necessary.
- The browser path required its self-signed certificate to have been accepted in that browser.
- The SQL injection required SQL Server's high availability and disaster recovery (HADR) support to be enabled and an availability group to exist (which is often the case in prod).
- The replica-name field was limited to 256 characters. The availability group name also consumed part of that budget, limiting how much SQL would fit. **However, AI is super resourceful to work around such limitations.**

## The Fix

Microsoft published the [security advisory for CVE-2026-62895](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-62895) on September 8, 2026. Microsoft rated it `Important`, with a **CVSS 3.1 score of 8.8 (High)**. The CVE record lists permissive cross-domain policy, weak authentication, and SQL injection as the associated weakness classes.

If you use the extension, make sure to run `1.1.3518.465` or later. The [release notes are here](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/release-notes?view=sql-server-ver17).

## Teamwork with Claude 

This research is a good example of how combining AI leads and findings with a few human prompts to steer the investigation helped uncover quite a complex chain that required exploiting three vulnerabilities and bypassing a couple of mitigations.

For instance, after Claude found the signature issue in the authentication stack, I asked about it being exploitable via webpages, and it found the CORS issue plus was able to write WebCrypto code to build a valid token in the browser. After reaching the management API from the web, I asked about SQL injection, and it found one! And it even wrote the T-SQL exploit code to circumvent length restrictions.

I usually have at least two different models that aid in investigations. In this case Codex also reviewed the SQL execution paths during the research, then independently cross-checked the findings.

It's also worth highlighting that the latest models are even better at discovering these chains themselves. However, I consistently run into refusals when asking these models to help build POCs for defensive security work, or even just [reviewing the draft of this blog post](https://x.com/wunderwuzzi23/status/2137803132935852055?I9=4TnVqDI8bTGGLkY5j3Y&s=20). That severely limits which demo exploits can be put together quickly to advocate for fast patching. It's unfortunate, but the reality is that many organizations do not prioritize vulnerabilities without a working exploit. Open-weight models are becoming an increasingly important option for security research because they give researchers and security teams more control over the tools and model versions they depend on.

## Conclusion

This was an interesting chain to discover and research, starting with an authentication bypass, abusing a permissive CORS policy, and exploiting a stored SQL injection. What stood out to me back then already, and does even more nowadays, was the speed. This was back in May. And within a few hours I had not just a working POC, but an entire demo exploitation page to show various example payloads and impact to submit and share with MSRC.

Chaining bugs is powerful and to me this research was a good reminder that the combination of a human and AI is a real productivity boost and helps find the best kind of bugs. And models are just getting better.

**AI is the security debt collector.**

Cheers,  
Johann.

## Appendix: Tested Environment

The environment recorded in my MSRC report was:

| Component | Tested configuration |
| --- | --- |
| Azure Arc SQL Server Extension | `1.1.3394.392`, April 2026 build |
| Windows | Windows Server 2025 Datacenter Evaluation |
| SQL Server | SQL Server 2025, `17.0.1115.1`, RTM-GDR with KB5091223 |
| SQL Server Management Studio | `22.6.0+213.11806.211` |
| Extension's SQL login | `NT AUTHORITY\SYSTEM` |
| SQL role | `SQLArcExtensionServerRole` |

## References

- [Microsoft advisory: Azure Arc SQL Server Extension Elevation of Privilege Vulnerability, CVE-2026-62895](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-62895)
- [Public CVE record, including Microsoft's weakness classifications](https://app.opencve.io/cve/CVE-2026-62895)
- [Microsoft Learn: SQL Server enabled by Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/overview?view=sql-server-ver17)
- [Microsoft Learn: Azure extension for SQL Server release notes](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/release-notes?view=sql-server-ver17)
- [Microsoft Learn: Operate SQL Server enabled by Azure Arc with least privilege](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/configure-least-privilege?view=sql-server-ver17)

