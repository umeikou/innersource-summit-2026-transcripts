# 33 · Shruti Bist – Beyond Code: Applying InnerSource Principles to Privacy Compliance

**全片位置**：12:10:47–12:25:08（全片时间轴）　|　**本段时长**：00:14:22　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Shruti Bist | 268 | 11.1 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:06] Shruti Bist**：I'm Shruti Bist. I work as a privacy and AI governance expert and am a very proud InnerSource practitioner.

**[00:00:15] Shruti Bist**：A word on where I'm coming from. I've spent two decades across engineering, program management, compliance, security and privacy, working in cybersecurity, consumer electronics, virtualization and now connected vehicles. The roles and domains change, but the core of the work stayed the same over these years, making something complex, understandable, trustworthy, and repeatable. I think the whole industry has been doing the same thing, and I'll come back to that. So when we talk about InnerSource, InnerSource is usually about sharing code. Today I'll use privacy compliance as an example to show how the same principle can work in other areas, privacy being one of them.

**[00:00:59] Shruti Bist**：And I'd love this community's help testing that idea.

**[00:01:04] Shruti Bist**：Let's start with a question. Has anyone ever been asked how exactly are we compliant? And then spend their afternoon digging through Slack, emails. old spreadsheets, and perhaps phone a friend. If that sounds familiar, please type yes in the chat. And if that answer turned out to be in one person's head, add a plus one next to it. I'll give you a few seconds.

**[00:01:33] Shruti Bist**：I know if I have to respond, it will be a plus one, because usually the idea is in my head all the time.

**[00:01:42] Shruti Bist**：Thank you. And that's the problem I want to talk about today. Picture it. It's Friday, 452 in the afternoon. A customer asks, how exactly is your product compliant with this regulation? The replies come in. You know, check the wiki. Ask Dana. She was the one who did it last. Did you check the spreadsheet? Yes, the one that we updated in 2023. And guess what? Dana is on vacation. Nobody is being lazy here. The fact that nobody knows where the answer lives. This is a composite of situations that are common in privacy engineering, not a story about one company.

**[00:02:27] Shruti Bist**：So let me put some numbers on the problem. DLA Piper's January 2026 survey counts about 7.1 billion euros in GDPR fine since 2018, with roughly 1.2 billion of that in 2025 alone. Across Europe, personal data breach notifications averaged 443 a day, up 22% on the year before.

**[00:02:56] Shruti Bist**：IBM's 2025 report puts the global average cost of breach at $4.44 million. That is actually down from the year before, the first decline in five years, but it's still very high. And it takes 241 days on average to identify and contain a breach. I'm not showing these to scare you or anyone. Every one of those event triggers the same question from my Friday story. How exactly are we compliant? Where is the evidence? Teams that can answer in minutes have a very different Friday.

**[00:03:35] Shruti Bist**：So now our own community's data. The state of InnerSource 2025 report from InnerSource Commons had 119 respondents. Libraries and internal tools are still most common InnerSource projects at 77%. But Documents as Code comes next at 51% and 32% report AI project. So this community is already moving beyond source code. The report itself calls documentation as code, a low barrier entry point. As the foreword puts it, organizational strength lies not just in code, but in accumulated practices, documented decisions, and collaborative culture.

**[00:04:19] Shruti Bist**：Now look at the top perceived blockers at the bottom. Lack of time and resources, 84%. Difficulty remains the problem. Difficulty of discovering projects, 65%. Lack of documentation, 61%. Those are exactly the problem compliance knowledge has. And that's why I think privacy compliance is a good proving ground and why lessons could flow both ways.

**[00:04:47] Shruti Bist**：So what do I mean by beyond code? InnerSource is usually applied to product source code, services, apps, features, but I want to widen that scope using the same principles. The second layer here is privacy engineering code. Think shared libraries and SDKs for masking, reduction, and consent. Reusable APIs for things like data subject request and deletion. Infrastructure as code modules with secure defaults. Policy as code, rules, and CI checks. A third layer here is compliance content. Compliance process, privacy by design patterns, threat models,

**[00:05:30] Shruti Bist**：and audit controls with their evidences.

**[00:05:34] Shruti Bist**：These can live in version control too with owners, reviews, and change history. Same principles, just the scope widens.

**[00:05:45] Shruti Bist**：AI is already good at finding, summarizing, explaining, and even drafting how a requirement is met. That will make transparency and discovery much easier. But look at these numbers from IBM's 2025 report. 13% of organizations reported a breach of an AI model or application. And out of those, 97% said they lack proper AI access controls. It's a subset, but it makes the point. Speed without ownership is risky. The answer is only as trustworthy as what it is built on.

**[00:06:24] Shruti Bist**：When controls, documentations, and evidences are owned, reviewed, and versioned, AI can draw on them with confidence and a person can check the result. InnerSource bring those shared practices, so AI speed things up and shared practices keeps the answers accurate. And inside this community, 30% of respondents already use InnerSource to share AI knowledge. prompts, or toolkits across teams. And another 30% use InnerSource practices to build AI tools together.

**[00:06:56] Shruti Bist**：So here's my idea. What if privacy, engineering, and compliance had their own repo? Shared library and SDKs for things like masking and consent, APIs for data subject request and deletion described with OpenAI. Terraform modules with secure defaults. Policy as code rules and CI checks. Privacy by design patterns with architecture decision records template. Threat modeling templates, for example, Linden and control with their audit evidence plus a contributing file and code owners like any good project. Teams can browse it. reuse what's there, and contribute back.

**[00:07:39] Shruti Bist**：They build their privacy practice on something shared instead of starting from a blank page every time. And a well-structured repo is readable by people and by AI. The better the source, the better are the answers. The repo is organized to make InnerSource principles practical. This is what I'll show you next.

**[00:08:02] Shruti Bist**：Here's what it looks like from a developer's angle. Now, these examples are illustrative. A team pulls in privacy SDK and mask records with a named policy, the same way they would import any dependency. They call a shared deletion API instead of writing their own. They consume an infrastructure module for an encrypted data store. pinned as a version. The point is that privacy shows up as versioned, owned, tested dependencies. When a library gets fixed, teams get it through the normal version bump. When a team needs a capability that is missing, they open a pull request and the maintainer reviews it. That is in InnerSource loop applied to privacy.

**[00:08:50] Shruti Bist**：Now this is a very important slide, so let me be clear. This is not just policy as code. Policy as code is one folder in a repo. What makes it InnerSource is the way of working around it. And here's what each principle means for privacy. Discoverability, a team can find the right privacy control by data type or by regulation in minutes instead of asking around. Pre-use, they adopt the masking SDK, the deletion API, or the encrypted store module instead of building their own. Contribution, if a control is missing or has a gap, they propose the fix or a new control through a pull request. Transparency, control status, assessment

**[00:09:34] Shruti Bist**：like DPIs and evidences are in view so people can see how a requirement is met. Next is Trusted Committers. Privacy engineers own the controls and review every change and explicit governance. Higher risk changes need privacy and, of course, legal review with a clear path for exceptions. So openness doesn't mean going rogue and uncontrolled.

**[00:10:00] Shruti Bist**：These are the same principle InnerSource applies to product code. I'm just applying them to privacy libraries, APIs, processes, and control. And the State of InnerSource 2025 report backs this up. When respondents were asked which practices matter most, clear contribution guidelines came first at 71% and 46% pointed open governance, such as code owners and review policies.

**[00:10:28] Shruti Bist**：Contribution and transparency come together in the pull request. A team discovers a shared asset, reuse it, and if something is missing contributes to it, then the change is reviewed. A short privacy section in the pull request template makes the implication visible. The data involved, the purpose, which shared assets were reused and at what version. whether automated checks passed, and any exceptions. The person who knows the change best writes the explanation while it is fresh. And it sits right next to the code, visible, reused, and evidenced.

**[00:11:09] Shruti Bist**：Here's a practice I'd encourage.

**[00:11:12] Shruti Bist**：Publish how you meet each regulation in a repository before anyone asks. Customers and internal teams can read how a product is compliant without having to request it. The pipeline produces evidence, and the evidence feeds documentation organized by regulation, assessment, threat models, and controls. People read the answers instead of asking it. Your Friday at 4.52 becomes a link. What gets published is how you meet each requirement. Open gaps stays in a restricted record and access widens as the trust build. Sharing outside the company is a further step, of course, reviewed by legal.

**[00:11:56] Shruti Bist**：Now here's the bigger idea. And it's why I'm presenting this to the InnerSource community. Privacy is my proving ground, not my destination. Look at what else could use the same approach. For example, security teams with secure patterns and threat modules. Accessibilities with shared components and checklist. AI governance, the model cards and evaluation suites. Your data governance with schemas and data contracts. Reliability with run book and SLO templates. Documentations with templates and style guides. The same test applies to each. Is it findable? Reusable? Is it contributable and owned?

**[00:12:40] Shruti Bist**：If the answer is no, InnerSource has something to offer. And what we learn in privacy can feed back into the patterns for everyone.

**[00:12:51] Shruti Bist**：You don't need a program to try this in privacy or in any other domain. You have to just take four small steps, and each one maps to an InnerSource practice. Pick up one repeatable problem. Make it findable with a good readme and contributing file. Name committers with code owners so someone is accountable. Then invite two teams to use it and learn from what they do. There's one shared asset, prove it and then scale it up.

**[00:13:25] Shruti Bist**：Here's what I'd love from this community. Pilot this in your organization, even in a very small way. Review the draft pattern. I have a draft pattern called Transparent Catalog of Privacy Controls and Posture, which is currently in code review in the InnerSource Patterns repo. And tell me where it breaks. Put your thoughts in the chat or raise them in Q&A. My pattern is still a draft, quarantine code review, and it has limited known instances, so your experience matters a lot. A question I'm still working through is where InnerSource ends and privacy engineering begins, and I'd love your opinion on it.
