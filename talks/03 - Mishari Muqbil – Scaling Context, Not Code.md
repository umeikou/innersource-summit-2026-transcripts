# 03 · Mishari Muqbil – Scaling Context, Not Code

**全片位置**：00:48:37–01:09:20（全片时间轴）　|　**本段时长**：00:20:43　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Mishari Muqbil | 263 | 17.6 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:05] Mishari Muqbil**：My name is Mishari Muqbil. I am a fractional CTO based in Bangkok, Thailand, and I have been, I get called in for interesting projects where organizations have, let's say, sometimes unique challenges that they can't resolve in house. or they need an extra CTO level support for projects, I get called in. So what has happened is that I got called in recently into an interesting project.

**[00:00:48] Mishari Muqbil**：So some of you may find this name to be familiar, Brent. Brent is one of the characters from the book, The Phoenix Project, which is a book by Gene Kim about DevOps, it's a novel. And Brent is a bit of a bottleneck. He knows everything about every part of the system and everyone comes to him for help. And at some point it is realized that he is both an asset as well as a liability

**[00:01:27] Mishari Muqbil**：because of it. And so much of the book revolves around how they deal with a situation like this. So here we had a similar situation. In this case, Brent is an absolute genius. There's no other way to put it. He started up this product, and he started the code base. And he is very, very knowledgeable. about his product, all the way from the low level,

**[00:02:11] Mishari Muqbil**：let's say close to the hardware, up to the user facing side, right? And this product has been developed over almost 20 years. So Brent has been with this product. basically for forever. There is no one else on earth who knows as much about it as Brent does. And over 20 years, as you can imagine, the technology has evolved, right? The tooling has evolved. So Brent had evolved with the tooling and the tooling has evolved with Brent. The two are practically... at this stage, inseparable.

**[00:02:56] Mishari Muqbil**：But then, sadly, what has happened is that due to personal reasons, Brent here had to retire. So after spending, let's say, almost 20 years, right, on this product, it has come to a stage where Brent... has to leave the company. And he has four short months in order to do it. And of course the organization is a bit nervous, right, because Brent has always known everything. He's been the go-to guy. He's been very reliable. And the question is, what do we do?

**[00:03:39] Mishari Muqbil**：We have almost 20 years of know-how encompassed in Brent. And we have basically four short months in order for Brent to hand over everything that he knows into other team members. And this is where I got called in in order to help. Now this was approximately at the beginning of the year

**[00:04:15] Mishari Muqbil**：and in debugging the situation, this is basically what I found, right? That all roads lead to Brent.

**[00:04:28] Mishari Muqbil**：I tried to see about the other team members and how they were handling the situation, but it seems that ultimately, whether you have the code, the bug reports, documentation inquiries almost everything ultimately depended on Brent because he was very, very good at his job and it was the easy thing for the team members to do.

**[00:05:03] Mishari Muqbil**：So, upon seeing this, I made some recommendations and we set up some systems.

**[00:05:14] Mishari Muqbil**：So we formalized the support around Brent. We put together the tier two support, who are the people who were working most closely with Brent at the time. And then we put another layer of support, which is the tier one support. And for those who are not aware, the reason for this is basically so that we can have a prioritization of tasks and we can de-risk. So tier one starts supporting all the easy issues, right?

**[00:05:57] Mishari Muqbil**：what is remaining from that that Tier 1 cannot support. It goes to Tier 2, and Tier 2 will start handling what Tier 1 cannot support, and over and above that, the questions will continue to go to Brent.

**[00:06:16] Mishari Muqbil**：And this seems to work, right, because in doing so,

**[00:06:25] Mishari Muqbil**：the expertise of the team gets built. And the idea is that slowly, slowly, much of the knowledge from Brent will be distributed through tier two and then ultimately to tier one. But here is the other thing that happened where we were really lucky in this case is that I got pulled into the project around the beginning of the year. And that is where AI was becoming

**[00:07:04] Mishari Muqbil**：are really very good. So on top of the tier one and tier two, we also added AI into the mix.

**[00:07:17] Mishari Muqbil**：And AI will start consolidating all the information that it could get its hands on everything that we had for the last 20 years, right? We had issues, we had chats, we had answers, right? We had pairing insights, we had code, yeah? And of course, when the team works, and this is normal with many closed-knit teams that have... small, close-knit teams that have been operating by themselves independently for a long period of time. They develop jargon, they develop shorthands in how they work.

**[00:08:02] Mishari Muqbil**：So a lot of this was elaborated to the AI and we provided in, well, Brent provided information to the AI about, you know, what these short hands mean, so that it can create some context that could then be documentation that can feed into the people, but also further into AI.

**[00:08:38] Mishari Muqbil**：And so we had these examples, right, where we have questions. Like for example, a piece of code might say, initialize flux capacitors equals true, right? And if you are an outsider and you're new to the team and you're reading this, you would be quite confused about what... what it means. And then Brent would reply something like, okay, these switches enabled old customer hot fixes, right? And then the code is broken up into the default case, which is the default code.

**[00:09:20] Mishari Muqbil**：And then if it's true, then it will enable edge case code. for specific customers. And there are a whole, there are a lot of different combinations of this type of flags, again, that has built up, been built up over 20 years, right? Some are still Orphaned, right?

**[00:09:48] Mishari Muqbil**：And so. What has happened is that as Brent starts explaining this code and we build that knowledge, then the understanding in the team

**[00:10:03] Mishari Muqbil**：increases making it easier for them to work on the code.

**[00:10:09] Mishari Muqbil**：The other thing that, so as a follow up from that,

**[00:10:14] Mishari Muqbil**：when we have this legacy code with a lot of technical debt, right?

**[00:10:23] Mishari Muqbil**：As we build up and information about all these legacy code paths, we also realize that a lot of it can be refactored. Some of the orphan flags, some of the orphan code can be eliminated from the system, while others. a refactor. And after we have developed a context about how the code works, then we can start planning ahead to see what can be done in order to clean up the code base some more so that it can be easier. to understand and work with. And of course, this has been very, very helpful

**[00:11:09] Mishari Muqbil**：with the help of AI. And once it has been cleaned up and well-partitioned, well-modularized, then there is the opportunities for resharing some of the code throughout the organization as well. Well, the idea is to slowly build up the confidence in the team.

**[00:11:34] Mishari Muqbil**：So then after a while, this is what it looks like, right? Brent shares the information into the shared knowledge base, right?

**[00:11:45] Mishari Muqbil**：Brent teaches tier two. on knowledge of Tier 2. Tier 2 also works with AI, right? And the questions and answers between Tier 2 and Brent also adds to the shared knowledge base. Tier 1 never actually talks to Brent directly, that's all done with Tier 2, but Tier 1 also through their work, contribute indirectly to the shared knowledge base. And ultimately, after just a few short months, what happens is that the amount of confidence increases.

**[00:12:30] Mishari Muqbil**：And as you are probably aware, when people are more confident about editing their code, they then become more productive. And also it is an indicator that their risk has gone down. And if the risk has gone down, that indirectly means that the quality of the code has become better, the understanding has become better.

**[00:12:58] Mishari Muqbil**：And basically, the situation surrounding the editing of the code has improved significantly. So, what has happened then is that Brent needed to go on a personal break during this period of time, right? And this is the ultimate test. Do any of the support issues need to be escalated all the way up to Brent, right? Or did the system that we set up is sufficient enough? for tier two and tier one.

**[00:13:44] Mishari Muqbil**：And I am happy to say that the team did very, very well.

**[00:13:52] Mishari Muqbil**：They resolved practically... all of the issues. They struggled a little bit, but that was further information that we captured about where the gaps were in this entire system. But the remarkable thing here is that AI had really, really accelerated this process. And so On top of that, after about four months, the team became really confident, right?

**[00:14:32] Mishari Muqbil**：And then they felt that they could edit the code base with relative ease. there was enough shared context for the team to understand as well as the AI to understand. And AI was reading the shared context and explaining parts of the code to the team. So between the code base becoming cleaner, among all the shared context that had been built up over the last few months, as well as a better understanding in the team.

**[00:15:09] Mishari Muqbil**：Brent's knowledge, whereas Brent was previously, was the personification of this code base and this project, slowly Brent's personality, his knowledge, his know-how, his experience over the last 20 years was diffused, was distributed. throughout the AI and shared context and the team.

**[00:15:37] Mishari Muqbil**：And so it was a very, very interesting and humbling to see this, where we started with someone who was irreplaceable, who seemed to very much irreplaceable. And now,

**[00:15:57] Mishari Muqbil**：all their information, all their know-how has gotten into, gone into the team. So whereas Brent is still perhaps very important in taking the product forward, but in the very least we have established a strong foundation and baseline now for the team to build upon. And so going forward, it will be a matter of training of the team, putting in more know-how, getting perhaps a product manager on board, and trying to figure out, okay, how do we take the product forward after this?

**[00:16:42] Mishari Muqbil**：The next thing is that, well, the good news here is that actually it seemed that Brent did not need to retire after all.

**[00:16:56] Mishari Muqbil**：So because of the reduced workload, right, many of the personal issues that he faced got cleared up. So he was very happy to stay on with the organization and continue to share his knowledge and continue to build up the product. So that's one amazingly good news that came out of all this. The other good news that came out of this is that Brent, confided to me that actually now he uses AI pretty often as well because some of the code he wrote almost 20 years ago, he can't remember what he did, right? But he uses AI for analyzing all the...

**[00:17:38] Mishari Muqbil**：the old code, and he maps what he learns against AI's answers, right? And if the AI is wrong, again, we're back into the loop where the context is improved, but where AI is correct, he takes the answer and he moves forward with this.

**[00:17:58] Mishari Muqbil**：So I think that for me, the lesson here, and I think that we have seen this in many projects, especially when you're starting off in the InnerSource journey, where if a team has been working in a silo, right, they don't really... They're not that concerned about communicating with the outside world. They have developed shorthands to optimize their work to make it fast. But it does take away from the understanding of the codebase. So I think that what we are finding here is a very, very interesting pattern

**[00:18:37] Mishari Muqbil**：where the maintainers of an existing code gate can build up a history and reasoning and put that into the shared context. In our case... we were using markdown files, right? And then after that, the context is also enhanced by new contributors, their questions, their understanding, or their gaps in understanding, which also leads to the shared context. And then after that, we have a layer of AI, which helps scans through the information and synthesizes all this.

**[00:19:20] Mishari Muqbil**：Now, I am very much impressed by what AI has been able to do so far. Frankly, it... I am in awe, but also very much afraid because I also at the same time have seen some,

**[00:19:44] Mishari Muqbil**：for lack of a better expression, pretty bad quality code that has been submitted by the tier one folks. But I think that that is another talk and that will. require further work down the road as we try to deal with, we learn from, and develop all this technology. So with that, thank you very much. You're welcome. You can add me on LinkedIn and Otherwise, michari.net slash contact contains other contact details. I'm looking forward to staying in touch with all of you. Thank you so much.
