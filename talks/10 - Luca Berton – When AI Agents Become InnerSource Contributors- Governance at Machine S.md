# 10 · Luca Berton – When AI Agents Become InnerSource Contributors: Governance at Machine Speed

**全片位置**：03:45:32–04:10:39（全片时间轴）　|　**本段时长**：00:25:07　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Luca Berton | 348 | 18.9 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:05] Luca Berton**：So thank you and good morning, everyone. Let's start with a question. And please answer in the chat. Did your busiest InnerSource repo get more pull requests this year?

**[00:00:19] Luca Berton**：I hope so. And if your GitHub looked like mine, we had a lot of fun this year, especially with a coding agent and new upcoming things. And did you get more Trusted Committers?

**[00:00:38] Luca Berton**：So that gap is what this talk is about. I'm going to tell you about one quarter when the gap won.

**[00:00:49] Luca Berton**：And this talk is organized as a post-mortem. One repo, one quarter, and three acts.

**[00:00:58] Luca Berton**：Act one, the floor.

**[00:01:01] Luca Berton**：Act two, the incident. And act three, the five controller, me and my team, we build afterward to control what happened.

**[00:01:14] Luca Berton**：So it's a composite of lesson learned and several reports I've worked with. So the company and the people are just fictional, but get the gist and the experience behind it. So I'm really excited to be with you today.

**[00:01:33] Luca Berton**：The tools and the flag and the error messages, I promise, are all real. So everything that I'm gonna tell you, I tested on myself. I was sweating and I was like late and up on night. So,

**[00:01:51] Luca Berton**：You have probably leave the story already. Some of you are leaving it right now. So let's get started.

**[00:02:02] Luca Berton**：It's Monday, just sipping your cup of coffee. I don't know what is your favorite aroma? What is your favorite barista? And we are in week zero on the platform module. This is a typical infrastructure as a code with Terraform module, network, database, Kubernetes cluster and as well also EAM for role management.

**[00:02:33] Luca Berton**：We have a free Trusted Committers on our team. As you can see here, there are some examples on the screen, but don't get too much confused.

**[00:02:45] Luca Berton**：And we have 41 guest teams that use this module.

**[00:02:51] Luca Berton**：And this is a typical infrastructure team that provides information for the other. Renovate automatically merges every patch release into all 41 repos. This classic rule on contributing.md, never changes security default without ADR, and reply within two business days, some familiar, all of it returning pros for people to read. textbook builder for human who open a issue first. Okay, that was week zero when we established the ground rule. Now let's go on week one.

**[00:03:36] Luca Berton**：We have some coding agent, you name it, what is your favorite? It could be. Tropic, Cloud, it could be OpenAI, it could be on your local AI. I'm personally experimenting a lot with Quen on my local hardware, but there are so many wonderful open-weight models available at the moment. And we roll out this coding agent to all the teams. And as you can see, these are like a progression of PR open per week. The weak one started slow, and then it really picked up.

**[00:04:15] Luca Berton**：24 pull requests a week, become 100, and 41 in six weeks. I don't know if you have the same appetite every time I start a new thing. I got super excited, and then everything got...

**[00:04:32] Luca Berton**：take... keep going like that. Both half of them start as an agent's draft. Time to first review goes from 4 hours to 17.7. The two-day promise breaks in week five. So this was clear for my team. Each Trusted Committer now has 47 open review requests. But they are the same three people. And it isn't just us. GitHub's Octoverse report out two weeks ago by September,

**[00:05:16] Luca Berton**：more than 40% of pull requests. on GitHub started with an agent-first draft. So the agents are here to stay,

**[00:05:29] Luca Berton**：and is more than ever. So contribution scaled, but the committers didn't.

**[00:05:41] Luca Berton**：Now, let's start with my pull request. Thursday. 4.47 in the afternoon. Sound familiar? You just want to go home and close the week. Pull request 22.91.

**[00:06:00] Luca Berton**：Fix, make flaky teardown test pass. Okay, sound innocent. Freeline added, one removed. 14 checks all green, look good to me.

**[00:06:17] Luca Berton**：452, Marta Trusted Committer approves. Looks good to me, thanks for killing the flake.

**[00:06:29] Luca Berton**：Five minutes, it was a 47th open review and Friday was coming.

**[00:06:40] Luca Berton**：Jonas didn't wrote it, his coding agent did with his token while he was in a meeting.

**[00:06:51] Luca Berton**：And nothing on the PR say. So everything was automated, but the code are hitting the next stage as we got the approval.

**[00:07:06] Luca Berton**：It's this Thursday, 5.03, so after 5 p.m. and then release PR Merge and release please tags version 4.11.3. Okay, a patch release because the comment message started with fix

**[00:07:29] Luca Berton**：and something happening.

**[00:07:33] Luca Berton**：Friday, two in the morning, Renovate Open 41 pull request. By Saturday morning. 38 have merged themselves.

**[00:07:47] Luca Berton**：Fast forward to Tuesday, 10-14, a payment cleanup job set up with a wrong workspace around Terraform destroy against production.

**[00:08:01] Luca Berton**：So everything, now you got all the flow. We started from the PR, it got merged on Thursday, and on Tuesday morning, something happened. Terraform destroyed. That is, I mean, if you are familiar with that, I keep deleting any stancing production. Well, it actually did exactly what was designed for. So the week before, what happened? The same mistakes hit an arrow. Cannot delete protected DB instance. Please disable deletion protection.

**[00:08:43] Luca Berton**：So you see, something that we put a guardrail, and now it seems better. We deleted this guardrail. But this time, the destruction complete. The payments were down, and the impact on the customer was three hours and 41 minutes. You can imagine the chaos that was on my team, because everybody was running in circles, and we were trying to do the root cause analysis. Every step was automated, approved, and green. So, on paper, the governance was compliant.

**[00:09:27] Luca Berton**：Let's go a little bit deeper, because right now we escalate the situation. We are in SRE, a war room was called. where the CEO is asking us for answers and we ask for remediation as fast as possible.

**[00:09:49] Luca Berton**：It's Tuesday, 11.20. We open the comment, one default flipped. Can you spot it on the screen? The default moved from true to false, the delete protection. And this was the root cause of everything.

**[00:10:09] Luca Berton**：And this was, that was the guardrail, delete protection from true to false. The test failed for a real reason, teardown couldn't delete a protected database. So the agent made it pass exactly what he was asked to do. We found five gaps, the context, the rule lived on a prose.

**[00:10:39] Luca Berton**：So we need ownership. A typo and a guardrail went through the same queue.

**[00:10:47] Luca Berton**：So the request of a human and the guardrail was kind of conflicting. And the agent didn't know which one was more important. The identity. The agent was Jonas with a token on 212 repositories.

**[00:11:08] Luca Berton**：So pretty wide scope. And the provenance. Find out who wrote it. It took two days. because of this multitude, like finding a needle in a haystack.

**[00:11:24] Luca Berton**：Let's get back to guardrail. The commit prefix shows the blast radius. Fix means a patch, and a patch means auto-merge 41 times, actually. Organizations that go fast most likely have this type of policy as well, because these are just a small fix.

**[00:11:53] Luca Berton**：This was a very intense week, as you could imagine. Now it's Wednesday, 9 in the morning, and the fixer no more agent pull request on platform modules. Have you heard before? You got burned by the fire and then you backtrack. Reinforce it with a checkbox in the PR template.

**[00:12:16] Luca Berton**：And problem solved? Save the incident review.

**[00:12:22] Luca Berton**：If only it was as easy like that. Week seven to nine. Pull request upstream, drop it from 100. and 41 a week to 11 a week. The agents didn't stop. 23 of the 41 teams copied the module into their own repos and let the agent lose on the copy.

**[00:12:48] Luca Berton**：Week nine, we shipped an IAM fix. It reached 18 teams out of 41. The ban didn't stop the agents, it stopped only my team.

**[00:13:04] Luca Berton**：So, a root cause in a sentence. We govern it at human speed, what we ship at machine speed.

**[00:13:14] Luca Berton**：And this was everything, this was the central point of everything. Let me repeat again. We govern it at the human speed, what was shipped, and machine speed. Every control we had... was a person reading prose, contributing the ADR rule and the approval. Three people can properly review about 30 pull requests a week. We were sending them 141. So let me put, as you can see on the right side of the graphics, this highlight. what their amount, so it's a capacity problem.

**[00:13:58] Luca Berton**：Agents multiply the contribution, but nothing multiplies their readers. This is a classic like producer and consumer program for one of you that have a computer science background.

**[00:14:12] Luca Berton**：Contributions. Cassidy, the classic InnerSource problem, turned into review depth. A rule, only a human check, is a rule with a queue. So, not really effective. So, what did we change? File control, one for each gap. Control one, context the machine can read. We added agents.md. next to contributing.md. So it lists the guarded defaults by name. And this is a machine readable for now. And it says, a failing test is a finding, not an obstacle.

**[00:14:54] Luca Berton**：So open an issue and stop.

**[00:15:00] Luca Berton**：Then the same rule as a hook. inside the agent's loop. It denies the edit and gives it a reason. The agent reads the reason and changes course. So in this way, when you hit a guardrail, it's not going against the guardrail if you try to find a different route.

**[00:15:23] Luca Berton**：And agents.md is used by over... 60,000 open source projects, so he's super tested. And InnerSource Commons has a draft pattern for it. You're not inventing anything, you just follow the best practice. The cheapest review is the one the agents never need.

**[00:15:46] Luca Berton**：So control 2, ownership and review boundaries. We split the review into three lanes, sized by blast radius. Green is just for documentation, test, and linking. Easy. No code owner, so it merges on the required checks in about 15 minutes.

**[00:16:10] Luca Berton**：And that amount to our 61% of our PRs.

**[00:16:17] Luca Berton**：Then we have Ember for model code. One code owner, a Trusted Committer, and we can merge in one day. This is 32% of our code base.

**[00:16:31] Luca Berton**：And the red one, Guarded Defaults, IAM Network, a Trusted Committer. The security team, and an... ADR. That's about seven percent, anything we can own in three days. Code owners by path instead of one line per everything. An agent can open a red PR, but only a code owner's review counts, and code owners are people.

**[00:17:06] Luca Berton**：Committer time is the scarce resource, so I rather prefer to spend it on RAD.

**[00:17:15] Luca Berton**：And control free, identity and list privilege.

**[00:17:21] Luca Berton**：Before the agent was Jonas, a classic personal token and... 212 repos, but never expires. It could push anywhere Jonas could. Edit CI and approve as Jonas.

**[00:17:44] Luca Berton**：After we build a GitHub Hub with its own name. Its token lives one hour. on one repo.

**[00:17:56] Luca Berton**：The outcome, no workflow permission, no admin, so is on a no pass list, so it can't push domain. And its approval doesn't count, only code owners can approve. Treat it as a contributor, not as privilege automation. Give the agent a name, a short leash, and one report.

**[00:18:27] Luca Berton**：Control 4, provenance and evidence.

**[00:18:34] Luca Berton**：The commit autor is now the bot, not the user. So we can distinguish among who created exactly the PR. The trailers say on was behalf. and for which task.

**[00:18:54] Luca Berton**：Every commit is signed with a Git sign, and we have no long-lived keys to manage. And the signatures go into a record, a public log.

**[00:19:09] Luca Berton**：The pull request carries its evidence, the task, the test it ran, and everything it touches outside the task. Required check blocks the merge without it. So on that Thursday, finding out who wrote the change took us exactly two days, because first we start with Jonas, and then we go back to the approval chain and understand exactly what it was. Two days to answer becomes one Git command now. We just need to type the same command that you saw on the screen, and we understand exactly what happened.

**[00:19:52] Luca Berton**：We can understand that it was an agent on behalf of our user, and we can go and deep dive on that path.

**[00:20:03] Luca Berton**：And ultimately... Ctrl-5, platform guardrail that keeps the maintainer in the loop.

**[00:20:11] Luca Berton**：About 10 lines in a Rigo. So, if you are familiar with this language, but you can understand the gist. Coff test compares the guarded defaults between the main branch and the pull request. Change one of them, and the check fails. Red lane and a major version, for example.

**[00:20:39] Luca Berton**：Downstream, Renovate waits three days before it merges anything. It never automerges or major. And three canary teams go first. This is our deployment strategy. The check doesn't decide, it routes the change to the people who should decide. The maintainer keeps the decision, the platform keeps the rules.

**[00:21:10] Luca Berton**：So let me put side by side how this story looks like. Just to recap, everything will... We'll talk today.

**[00:21:23] Luca Berton**：You see, this is six weeks later, Thursday, 447 again. This is how it looks like.

**[00:21:33] Luca Berton**：The agent tries on the same edit, a hook denied, guarded the fault, and it goes on the red lane.

**[00:21:47] Luca Berton**：4.48, it opens an issue as ACME agent bot on behalf of Jonas.

**[00:21:57] Luca Berton**：4.45, a pull request that only touches the text fixture. That is a green lane merged at a five or nine on checks.

**[00:22:09] Luca Berton**：So. Friday morning, Marta reads one red issue. She declines it and links the ADR.

**[00:22:19] Luca Berton**：163 PRs that weeks. 99 merged on checks. Humans read 64, every red one included. And we never had any one of this type of problem anymore. So we just divided, categorized the type of pull requests from the one that has more impact on the system to the one that are more sensitive. And we put a lot of effort on the red one that have a very impactful. an effect on our system. And now you can see side by side,

**[00:23:06] Luca Berton**：before we had like, we treated all of them equally, and we had this type of problem in production. Now we have a system to lower the risk and put an effort exactly on things that matter. So, just to summarize, if you need to have take-aways from this presentation, put an effort on this. On the left, we have five controls, context, ownership, identity, provenance, and guardrail. One line each. On the right, we have four numbers. that matter for my team and I.

**[00:23:51] Luca Berton**：They tell you whatever AI is helping flow or just making more work for the viewers and for everyone in the team.

**[00:24:01] Luca Berton**：Time to first review, Balain. Open reviews per committer. Our went from 47 to nine, only the one that matters. and 30 days re-vote rate, the warranty measure, and upstream versus vendor from 18 to 37 teams out of 41. Don't count only PRs, count what a human had to read and what came back.

**[00:24:40] Luca Berton**：The final takeaway is that don't slow the agents down.

**[00:24:47] Luca Berton**：Speed the roofs up.
