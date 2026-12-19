# 20 · Isabel Drost-Fromm – Maximize the Number of PRs — or How to Fail Your InnerSource Initiative

**全片位置**：07:23:08–07:36:31（全片时间轴）　|　**本段时长**：00:13:23　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Isabel Drost-Fromm | 158 | 9.3 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:05] Isabel Drost-Fromm**：I'm going to talk about metrics, because I'm coming from a big data analytics background, but also going beyond metrics. So to start, I'm one of the co-founding board members of InnerSource Commons, but also a member of the Apache Software Foundation.

**[00:00:23] Isabel Drost-Fromm**：I'm a member of the EU Open Source Academy and also open source strategist at Orgelpeace. So some of the metrics my colleagues had to suffer from, or hopefully benefit from, so we will go through some of these experiences.

**[00:00:40] Isabel Drost-Fromm**：This talk will be a little bit more interactive so I would like to ask you to scan the code over there. or to go to menti.com if you're using your laptop to follow the conference and enter the code below and then we can go through that together.

**[00:01:01] Isabel Drost-Fromm**：Now, please tell me, what is your opinion? Do you agree or strongly disagree whether an innocence initiative must be metrics driven in order to be successful?

**[00:01:15] Isabel Drost-Fromm**：Whether that is only true when you go beyond a certain size?

**[00:01:24] Isabel Drost-Fromm**：or whether the conversation with colleagues is invaluable to uncover issues.

**[00:01:30] Isabel Drost-Fromm**：Now, I wonder, I don't want to hide responses. I want to see them.

**[00:01:48] Isabel Drost-Fromm**：And so more coming.

**[00:02:10] Isabel Drost-Fromm**：good to see people agree that we do need metrics but we also need conversations and that also goes back to what Claire mentioned earlier is that we do need connections between people. So here's your employer, your boss or your team telling you that we need some metrics.

**[00:02:30] Isabel Drost-Fromm**：How about we use time to use emerge how how Time to merge a pull request that way. Let's say we reduce that and minimize it. What's the worst outcomes that can happen? Well, it's your colleague going to AI, making a change, and rubber stamping that change, pulling it into your code base without any review and without any understanding. And we've heard about the. um, trouble that that can bring in the future in our opening keynote, where people stop understanding their code page code base and need to untangle that in the future. So minimizing

**[00:03:12] Isabel Drost-Fromm**：time to merge pull request may not be the ideal thing to do.

**[00:03:20] Isabel Drost-Fromm**：How about when measures a number of connect teams?

**[00:03:24] Isabel Drost-Fromm**：OK, how about we maximize the number of connected teams?

**[00:03:29] Isabel Drost-Fromm**：In front of my inner eye, I see something like a spider web that is very chaotic. And I would like to quote one colleague of mine who came up with the comment, said, if all of the teams have to work with all of the other teams, then something is utterly wrong with your. architecture with a team architecture.

**[00:03:54] Isabel Drost-Fromm**：How about we count the number of cross-team pull requests?

**[00:03:59] Isabel Drost-Fromm**：We can count them. We can monitor them. If we maximize them, we are back to the previous slide. So I would like to have you share, what are your most destructive metrics, either that you've seen in the wild or that you can think of? And if you've seen something destructive, just you know, pretend that you've only seen them proposed, if you wouldn't want to share them otherwise.

**[00:04:40] Isabel Drost-Fromm**：Well, that's a classic lines of code.

**[00:04:46] Isabel Drost-Fromm**：And in the age of AI, I would assume number of tokens used, right?

**[00:05:22] Isabel Drost-Fromm**：So we all know that when a measure becomes a target, it ceases to be a good measure. So what we need now is to look at which measures we actually wanna roll out and how we wanna do that.

**[00:05:36] Isabel Drost-Fromm**：What I used for that is an approach that I first heard about at the Chaos Project at Linus Foundation, which looks at open source community metrics, community health metrics, which is called the goal question metric approach. And here's the idea is to first look at your business question. business goal then formulate a question that helps you answer whether you're reaching that goal or not and then only then come up with a metric. So let's say my goal with InnerSource is to reduce the time spent creating workarounds. Now my question could be do InnerSource contributions take less time

**[00:06:19] Isabel Drost-Fromm**：then the work around and wait for the team.

**[00:06:24] Isabel Drost-Fromm**：Now, ultimately, the metric would be time to resolve a feature touching a cross-team code base and compare contribution versus older branch and measure that end to end. Like don't only look at GitHub pull request merge times, but look at as early as you can. where the feature request comes in or where the team starts thinking about fixing this issue.

**[00:06:52] Isabel Drost-Fromm**：This metric in our case had a few side effects. It was a conversation starter because people suddenly needed to think about what is an in-house contribution after all? Is that just a configuration change that I make? Or is that something where a feature request comes in from my customer?

**[00:07:14] Isabel Drost-Fromm**：Monitoring this contribution time tends to find trends and tends to identify issues. So it's not about maximizing or minimizing it, but just look at the trend over time. And then the. One of the side effects also was it's some of our teams, especially if you go cross-unit or cross-business unit, some of the teams use different tooling. So the question comes of where do we actually measure that thing?

**[00:07:49] Isabel Drost-Fromm**：So do you have any metrics that work well for your organization?

**[00:08:02] Isabel Drost-Fromm**：I don't see any, no metrics. I see a conversation about a pattern coming up. Ah, there's a few coming. Nice.

**[00:08:20] Isabel Drost-Fromm**：Another goal could be, given the Cyber Resilience Act, we want to become more active upstream. Does InnerSource help us? Now, the question could be, does InnerSource help us lower the barrier for upstream contributions? Another metric is very obvious. Monitor upstream contributions, including non-code changes, as we heard earlier that. Coding changes are just the last step, not the first one, and plot that based on the majority of the team.

**[00:08:55] Isabel Drost-Fromm**：Now, a lot of things remain invisible in metrics.

**[00:09:02] Isabel Drost-Fromm**：Now please, now I know that at least one of our speakers has been running internal surveys. I would like to hear from you if you have been running internal surveys where you asked your colleagues about their experience with InnerSource and whether those surveys uncovered surprising findings.

**[00:09:29] Isabel Drost-Fromm**：Oh nice, quite a few people running service.

**[00:09:35] Isabel Drost-Fromm**：So a little bit of background from my experience, we did run surveys as well also on multiple years in a row. We did find quite a few things that were not visible in the metrics. We found some things that we thought could be blockers, but were easier to address when we had numbers to back that up.

**[00:10:04] Isabel Drost-Fromm**：Another thing that I do in my organization actually is to stay in touch personally because there are some things you see neither in metrics nor in surveys nor anywhere that's being tracked obviously. So what I try to do is to run a monthly meetup where people can communicate with each other about their industrial experience. But I also try to stay in touch with,

**[00:10:34] Isabel Drost-Fromm**：in my case, it's teams because we are below 200 people in our organization. Otherwise it would likely be business units. And it doesn't have to be the head of the unit. It doesn't have to any people lead. It just needs to be one person per sub-organizations that's interested in InnerSource. Because oftentimes you can catch issues. by communicating with these people before they bubble up and explode. So it helps to put that on the table and to talk about that in kinds of retrospectives.

**[00:11:12] Isabel Drost-Fromm**：So the monthly meeting we use as a space for people to learn from each other, to voice concerns and to raise issues early and safely. Like, oftentimes in an organization, you have teams that are ahead of the curve, that are trying stuff out and that find blockers early on. So whoever comes after them should know the people to talk to, to figure out what the issues were, and to avoid them. And for that, it needs a bit of safety, too. to discuss what what happened and what went well but also what didn't go quite so well.

**[00:11:52] Isabel Drost-Fromm**：So to summarize that, the idea is to create metrics starting with the goal not just look at the data that I have and go from data to metrics, but to look at what is it that you want to achieve for ZInnerSource in your organization and to create the metrics from that. And here's the warnings that may be pretty tricky to implement these metrics, but I would still advise you to stay away from the easy to implement metrics and to invest the time and effort it takes to create metrics that support your business goals.

**[00:12:27] Isabel Drost-Fromm**：However, also also make sure that you go beyond metrics, because oftentimes when issues bubble up in metrics. something has been going wrong for a very long time and you can shorten that.

**[00:12:41] Isabel Drost-Fromm**：And as we've heard multiple times today already, especially in the time of AI where people reduce time spent communicating with each other, make space and time for personal interaction, not only to solve issues but also to discuss and to figure out what others are doing. And with that, I'm happy to take questions.
