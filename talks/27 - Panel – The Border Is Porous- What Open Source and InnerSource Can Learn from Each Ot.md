# 27 · Panel – The Border Is Porous: What Open Source and InnerSource Can Learn from Each Other

**全片位置**：10:03:14–10:50:44（全片时间轴）　|　**本段时长**：00:47:31　|　**说话人**：5 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_2 | Mark（TD Bank） | 199 | 11.5 分 | 27.9% |
| SPEAKER_0 | Rob Moffat（FINOS） | 216 | 11.2 分 | 27.3% |
| SPEAKER_3 | Peter Smolich（Morgan Stanley） | 159 | 9.8 分 | 23.9% |
| SPEAKER_4 | Elspeth Minty（RBC Capital Markets） | 108 | 8.0 分 | 19.4% |
| SPEAKER_1 | 未确认嘉宾（少量发言） | 22 | 0.6 分 | 1.5% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:06] Rob Moffat（FINOS）**：My name's Rob Moffat. I work for FINOS, which is part of the Linux Foundation. We deal with financial or open source software.

**[00:00:15] Rob Moffat（FINOS）**：And so this is going to be a very finance. angled discussion about open source and InnerSource and everything else in between. So I'm going to leave it up to my colleagues here to give their own introductions. Mark, do you want to go first?

**[00:00:31] 未确认嘉宾（少量发言）**：Say hello.

**[00:00:32] Mark（TD Bank）**：Sure. So Mark, head up the open source program office here at TD Bank. And I'd like to remind everyone, I think we're the fifth largest bank in North America now, might be fifth or sixth, we go back and forth. And I've been in the role about two years. And the way I describe my role is I help the bank get the most out of open source. And so we've and very active in the past two years.

**[00:01:00] Mark（TD Bank）**：You know, I don't want to say starting from scratch, but, you know, really starting from like very small steps. So doing lots of contributions now able to, you know, take part in a lot of conferences, lots of memberships, even contributing.

**[00:01:20] Mark（TD Bank）**：to the open science world with regards to quantum computing and stuff like that. So lots of cool things happening, but still, you know, very early on, but we've been able to do a lot in the past year or two.

**[00:01:33] Mark（TD Bank）**：You know, pass it to Peter.

**[00:01:35] Peter Smolich（Morgan Stanley）**：Hey, my name is Peter Smolich. I'm a Distribution Engineer at Morgan Stanley, focusing on Microsoft.NET technologies, but also on quantum and spatial computing and other emerging technologies. But I'm also one of the ambassadors for FINOS. One of the... SIG leaders, I'm leading the open source readiness, the emerging technologies SIG, the InnerSource SIG, I'm co-leading and I am also co-leading the distinguished engineering SIG inside SIG stands for special interest groups, but I'm also the chair of the oversight committee for FINOS and I'm also on the board of FINOS. I'm a very FINOS SIG person.

**[00:02:16] Peter Smolich（Morgan Stanley）**：and I'm giving it to us but oh but so t-shirts and mugs and stickers yes yes yes yes I have my own clothing brands and my own clothing brand and everything yes if you search for it you will find

**[00:02:33] Mark（TD Bank）**：it sorry you forgot that I just want to mention that

**[00:02:36] Elspeth Minty（RBC Capital Markets）**：Next time we do a panel session, I'm not going after Peter because I always feel like a bit of an underachiever after listening to everything we have to say.

**[00:02:51] Elspeth Minty（RBC Capital Markets）**：So my name is Elspeth Minty, I'm a Managing Director at RBC Capital Markets. I have a number of different roles, but I think the relevant ones for this are part of the architecture group where we're looking to kind of encourage development of shared components and reuse and in InnerSource is absolutely at the core of this. I've also been involved in FINOS for a number of years and I'm part of the Technical Oversight Committee as well.

**[00:03:29] Rob Moffat（FINOS）**：Great introductions guys. Yes, and so... We have a fifth person, Mimi Flynn, who unfortunately is sick today and couldn't make it, but she works in the open source program office at Morgan Stanley, so she's a colleague of Peter's. Unfortunately, yes, she couldn't make it which is a bit of a shame. But yes, as my panel have been suggesting,

**[00:03:54] 未确认嘉宾（少量发言）**：we are...

**[00:03:55] Rob Moffat（FINOS）**：We work on, you know, we meet fairly frequently for open source readiness at FINOS. This is our website. We spent quite some effort a few years ago putting this together, detailing really the issues around open source and InnerSource for the finance community, for regulated industries. And so, As a result of doing that, we've been sort of we've been going to the first conferences and talking about these issues over the last couple of years, and we got invited to come and do a similar thing within a source today so I hope this lands for people and I'm kind of interested in the comments to see. whether the sort of problems that we're talking about

**[00:04:38] Rob Moffat（FINOS）**：with InnerSource and OpenSource and everything in between are felt elsewhere in the industry. I kind of feel like we are a bit of a special snowflake in some respects, but maybe our problems are other people's problems as well. But anyway, let's crack on with some questions to the panel then. So,

**[00:05:00] Rob Moffat（FINOS）**：I'm going to assume today that everybody knows what open source and InnerSource are. You've had a whole day of presentations, I think, by this stage. So perhaps I can sort of ask my panel, within their organizations, within finance, how do they, where does open source end and InnerSource begin, and is that boundary a useful thing in your organizations?

**[00:05:26] Rob Moffat（FINOS）**：Let's go around the same order again, just to keep it simple. Go for it, Mark.

**[00:05:31] 未确认嘉宾（少量发言）**：OK, yeah, so it's funny.

**[00:05:33] Mark（TD Bank）**：It's almost like we've done this. you know, a session very recently, but yeah, that's probably fair enough.

**[00:05:41] Rob Moffat（FINOS）**：We, we, okay. So for everyone else's benefit, we did do this last week, but that was the shorter version, right? This is the extended dance remix of the whole thing.

**[00:05:48] 未确认嘉宾（少量发言）**：And you didn't have me. Yeah, we didn't have Elizabeth.

**[00:05:51] Mark（TD Bank）**：So like that one didn't count. We'll just call that as like a practice.

**[00:05:55] 未确认嘉宾（少量发言）**：Um, but, um,

**[00:05:57] Mark（TD Bank）**：You know, very similar to what I brought up last week. You know, the way I like to understand it is, you know, when it comes to InnerSource and Open Source, I like to think of it in terms of like code, for one, but also community. And so working with people and interacting with people, sharing ideas. And so where I see it beginning and end in the world of, so open source, it's pretty clear that the beginning and the end of it is kind of like on the outside of our four walls of banks. Like this happens out there in the world of public GitHub

**[00:06:39] Mark（TD Bank）**：and the world that is outside of our four walls. And so when it comes to InnerSource, the way I like to think of where it happens is you're also working as a community, you're also sharing code, but it's within your network. So nothing that you're doing specifically within the InnerSource world is gonna leave your four walls and that's okay. because you're still gaining the advantages of everything we get advantages of in the open community, but you're doing it within your own network. So I kind of see like InnerSources within our own, you know, firewalls and networks, open sources, everything that's outside,

**[00:07:24] Mark（TD Bank）**：but also contributing to that as well.

**[00:07:32] Mark（TD Bank）**：And, Elspeth, do you want to go first?

**[00:07:34] 未确认嘉宾（少量发言）**：Well, can I just take the order?

**[00:07:35] Peter Smolich（Morgan Stanley）**：You have one thing after me, you know?

**[00:07:40] Elspeth Minty（RBC Capital Markets）**：I mean, I think, to me, the border is pretty clear. Is it proprietary, or is it something that's public? But I think the... the similarities come in in the mindset, like how you think about code, how you approach developing it and maintaining it, and the same challenges exist in both InnerSource and open source to a large degree. But I think it really does come down to, is this proprietary code?

**[00:08:13] Peter Smolich（Morgan Stanley）**：So Rob and a few of us, me including. put together a few years back an article called the cost of a fork and that was before the AI thing and the AI boom and everything and that was actually talking about how you know if you are having a fork and you are not contributing How does the world is going to change and how does the world is going to look like and the border, I think it's, it's kind of moving or kind of becoming more porous right now because of AI, because it's now. you are able to do things with AI you couldn't do before,

**[00:08:58] Peter Smolich（Morgan Stanley）**：whether we are speaking about clean room implementations, whether we are speaking about being able to just point it to something and say, do something similar like that. So, yes, we do have the clear. whether those are legal or tactical or policy definitions of what is open source or InnerSource. But AI kind of lures them. I think that's the right word.

**[00:09:29] Peter Smolich（Morgan Stanley）**：Yeah. Which means we need new policies.

**[00:09:32] 未确认嘉宾（少量发言）**：Yeah, I was going to say like, you know,

**[00:09:35] Mark（TD Bank）**：when it comes to like the code part of it, it's just, I mean, all of us are using our own Copilots and everything inside our banks and what was that all trained on, right? So, you know, the code part of that gets even more interesting because, you know, what is?

**[00:09:53] Mark（TD Bank）**：code and where did it come from, and so anyways, yeah.

**[00:09:58] Rob Moffat（FINOS）**：Yeah, so I think this is kind of the change that we've been seeing this year, right? It's the, on the one hand, we've got open source code moving sort of left or right, depending on how you think about it, you've got that in a source code, and then finally we've got like internal forks of open source code and internal projects, and I think. As Peter says, it's sort of all starting to blur together now. This report, we wrote this in 2025, which was really talking about the cost of forking external projects internally.

**[00:10:35] Rob Moffat（FINOS）**：And one of the, well, we isolated two key issues. One was. um the security issues you had if you didn't keep your forks up to date um and obviously those are even more even greater now with the number of cvs that people are seeing these days the other was the the cost of maintaining that fork and keeping it up to date with upstream contributions but that on the other hand has changed and i think uh you know we now have ai tools that help us with these with these forks. Now, so this report, which we wrote in just 2025, has really aged like yogurt, I think.

**[00:11:15] Rob Moffat（FINOS）**：But yes, so let me ask this question of the panel then. So given this change in the way we're thinking about internal forks in a source. open source. When should we create an internal fork? When is that justified and when should one be avoided?

**[00:11:44] Elspeth Minty（RBC Capital Markets）**：I'll kick off. I mean, I think it's about the life. What is going to be the lifetime of the fork. if you're forking because you're going to do a contribution, then fine, go for it. If you're forking because you are intending to make changes that are never going to get public, then yes, there is a big advantage now of AI being able to maintain that, but it's still not zero cost. like there is still a cost to having to do that. And over time, that cost increases.

**[00:12:23] Elspeth Minty（RBC Capital Markets）**：I mean, I think if you are forking to do anything really beyond a short-term fix that is going to go upstream, and maybe you need to get it into production internally before it goes upstream, I think you're building up technical debt. And it's technical debt that has a real cost over time. The security aspect with the CVEs, Rob, that you mentioned is a big part of that. And it's not just that you're not getting fixes for CVEs. It's that you're not being flagged. as it being this code, because it's part of your code base.

**[00:13:07] Elspeth Minty（RBC Capital Markets）**：It's not a dependency. So even detection becomes an issue as well.

**[00:13:16] Peter Smolich（Morgan Stanley）**：And also making sure that you adhere all of the licenses.

**[00:13:20] 未确认嘉宾（少量发言）**：Yeah.

**[00:13:21] Peter Smolich（Morgan Stanley）**：So it might be too early to start advertising Ostra here, But when we look at the... whole security aspect, the... the fact that you can now kind of crowdsource security fixes, in... when you are kind of staying on this border between open source and InnerSource, is actually pretty nice and gives you an opportunity for collaboration between companies to making sure that their security posture is kept up.

**[00:13:53] Rob Moffat（FINOS）**：Yeah, let me try and catch the slides up with where you are, Peter. So yeah, so this was 2025, and in 2025 we were also looking at like the rates at which like compute was increasing and AI models were strengthening, and this is like a logarithmic chart from 2025, and then we also are looking at CVEs as well, so you can see me see this charted. CVEs in 2024, and then cut to 2026. And this line gets even steeper. So although it's still logarithmic, it's a steeper logarithmic chart than it was before. And then the CVEs have just gone off the scale more recently than that.

**[00:14:37] Rob Moffat（FINOS）**：And so as Peter says, we're now seeing efforts like... Ocera, which is an effort by FINOS to do sort of backpatching for unsupported versions of software, and this is something we run as part of FINOS. And then there's Acrates, which is the Linux Foundation's efforts to help provide a consolidated CVE reporting system so that maintainers don't get drowned in, in. reports, and then things like Glasswing and Lightwell as well. Again, projects looking at aiming to find and remediate CVEs across the industry. Yeah, so does that catch us up, Peter?

**[00:15:23] Rob Moffat（FINOS）**：Yeah, and I think, so looking at all these things,

**[00:15:33] Rob Moffat（FINOS）**：I think you can probably say, I think before, actually, Peter, you made the point that within your organization, you might see an open source project being brought in house like an internal fork being created. And then other teams discover that they're also Thank you. forking the same projects and then you begin an InnerSource project around supporting that internal fork, at least until the project is secure again, or it can't complex the features you need, is that...

**[00:16:07] Peter Smolich（Morgan Stanley）**：Yeah, I mean, you know, you have to have the right policies to prevent having, like, two internal forks of something to exist, you know?

**[00:16:14] 未确认嘉宾（少量发言）**：So.

**[00:16:17] Peter Smolich（Morgan Stanley）**：If you are not having a process around internal forking, you might end up with two separate forks, probably having even clashing version numbers when they are getting released. So that's not something that you want your company to go towards.

**[00:16:38] Mark（TD Bank）**：And I think, I don't know if we have a slide for it. Robert, like Frank Nagel's famous quote, collaborate on the core, compete on the edges, right? And I think like this slide that you have up there now, like this is collaboration between lots of different companies and banks to address, you know, a lot of the stuff that we're dealing with.

**[00:17:02] 未确认嘉宾（少量发言）**：So I, you know, if...

**[00:17:07] Mark（TD Bank）**：think that also applies internally as well because if you're talking about multiple teams forking the same project like internally we should be collaborating on that as well and I think that that's one of the the concepts I really like that concept I think it applies both to InnerSource and Open Source and especially now on the day of all these vulnerabilities like if we don't collaborate, then we're all going to spend 20 hours a day just fixing vulnerabilities and I think we probably want to do other stuff

**[00:17:38] Peter Smolich（Morgan Stanley）**：as well besides that so you know either you are spending 20 hours a day or you are spending 20 000 dollars of tokens neither of them is a good thing yeah yeah we clearly don't all want to be

**[00:17:51] Rob Moffat（FINOS）**：spending the same tokens, fixing the same CVEs, and hoarding those fixes internally. That just, as Mark says, that's just not a way to compete properly, is it? Let's talk a bit more about the pure InnerSource within finance. So from what you've seen, which enterprise processes are the ones that often undermine InnerSource? What are the things that happen within finance that get in the way of InnerSource happening?

**[00:18:22] Peter Smolich（Morgan Stanley）**：One of the biggest problem is who pays for what you know, and it's

**[00:18:27] 未确认嘉宾（少量发言）**：The

**[00:18:28] Peter Smolich（Morgan Stanley）**：Most is example you create a PR against a project you don't own Who is going to pay for the CI CD time who is going to pay? for the maintenance of that release that has your changes. Who is going to be responsible for decommissioning that release when the time comes? When it comes to small enterprises, you know, I don't know, 100 people, 150 people, this is kind of a cost that you can swallow and kind of bend it when you are entering the... 10 of thousands or even 100 of thousands of people, companies, this is no longer something you can scale up to. Because, you know, you need the, the accounting to be precise to the cent,

**[00:19:12] Peter Smolich（Morgan Stanley）**：when it comes to who has been charging back to what kind of efforts to whom. The other is, again, policies, so there might be code that... that you want to set up for different level of contribution. So one of the projects we have as part of the OSR, the osrfinance.org, is an InnerSource license generator. So companies of the big... investment bank sizes, we need internal licenses, like license would say that, okay, you can contribute, but you don't have control over the real cycle, it's the owner team does have it, or you can contribute, but then you have to...

**[00:19:56] Peter Smolich（Morgan Stanley）**：provide support for the changes that you made and so on. So, which is slightly different than the license you would get for MIT or Apache and so on, these licenses. This is different. We are not speaking about GPL versus a GPL kind of change. This is more like an internal process approach. on how you want to understand. So yeah, and we have this in InnerSource license generator as part of the tool set we created because the size of the companies we're operating at do need this kind of tech.

**[00:20:31] Mark（TD Bank）**：Yeah, I was just gonna add as well because you kind of mentioned like, you know, who... who manages the poor, question who. But the other thing is, who gets the bonus

**[00:20:41] 未确认嘉宾（少量发言）**：if this thing is like

**[00:20:42] Mark（TD Bank）**：carrying millions of dollars for the business? You know, that's the other thing. And then the other thing is if you're-

**[00:20:49] Peter Smolich（Morgan Stanley）**：The other side of the chargeback. Who gets the chargeback?

**[00:20:54] Mark（TD Bank）**：Yeah, and then the other thing is if you're tracking your time on some sort of time sheet, like what- project or cost center code do you apply it to? Do you have a code to apply your time to or, you know, so that's another consideration, yeah.

**[00:21:14] Elspeth Minty（RBC Capital Markets）**：And incentives as well, like what, as an individual developer, what is the incentive to do this as an in-source? Rather than... writing from scratch, which you can probably do faster in a lot of cases,

**[00:21:32] Elspeth Minty（RBC Capital Markets）**：or it's something that gives you some experience with something you've never tried before. There is a whole host of reasons why for an individual it can often make sense to just do it themselves, but it's it's And it's like, how do you switch that around? How do you make it beneficial to the individual developers to either originate an Innosauce project or to contribute?

**[00:22:04] Peter Smolich（Morgan Stanley）**：You know, whether your manager will be happy or reprimand you. for doing this. I think that's key. And it might depend even inside the organization, that's why it's not like one bank fits all kind of approach here. Yeah.

**[00:22:21] Rob Moffat（FINOS）**：So does that happen? Do individual managers get to decide how they view open source projects or is

**[00:22:30] Rob Moffat（FINOS）**：Is there some kind of policy or?

**[00:22:35] Elspeth Minty（RBC Capital Markets）**：I think there's always a policy.

**[00:22:36] Peter Smolich（Morgan Stanley）**：There's always a policy for everything.

**[00:22:38] Elspeth Minty（RBC Capital Markets）**：Yeah, there's a policy for everything, Rob.

**[00:22:41] Mark（TD Bank）**：Yeah, well, at last week's open source finance forum, we had someone TD talk about the TD open source standard. So, you know, that's like, yeah, we. we all have standards and policies and controls and controls for our controls and lots of things that should be guiding this stuff.

**[00:23:05] Rob Moffat（FINOS）**：So going back to the individual contributor thing though,

**[00:23:09] Rob Moffat（FINOS）**：so as perhaps, and we see a lot of, this is FINOS now, we see a lot individual contributors within. financial services firms, often they'll come along, they'll just start PRing our projects and contributing to them. Maybe it's an area they like to work in, or maybe it's just a pet project for them, or something like that. But one of the good things about open source is that obviously they get that sort of global recognition for having contributed to things that's on their CV, their GitHub profile and everything. With InnerSource, that recognition is somewhat harder to achieve, isn't it? I think, how might that work in your organizations?

**[00:23:54] Rob Moffat（FINOS）**：What is the way in which developers internally can benefit from doing InnerSource projects? Because that plank isn't there anymore, is it?

**[00:24:05] Elspeth Minty（RBC Capital Markets）**：I think it's even stronger than that, because when it may not just be a case of, well, you're not getting the recognition, it may be a case that you're getting asked, why are you spending time doing this when you've got a deadline coming up? So I think it is like the support from management and the individual manager is, I don't think it's enough. I think it has to be. an institutional understanding and support that InnerSource is the right way to do this. And this is something that we are willing to commit resources to, whether it's developer time, CICD time, whatever, because in the long run, we know it will save us money.

**[00:24:50] Elspeth Minty（RBC Capital Markets）**：It's the short-term that makes it a source really difficult. It's the long-term arguments are there, but you need to take the cost and pain in the short-term to get to those benefits. And I think that's where in a lot of cases the struggle is. But I think your point about the individual developer, it's a really important one, because like... I will spend my personal time contributing to open source projects because I feel like I am benefiting the community. And yes, there is an aspect of ego in there because my my name is on it in public and I can point to it.

**[00:25:29] Elspeth Minty（RBC Capital Markets）**：But then I don't generally develop code for the companies I work for unless they pay me to do it. It's it's a it's a different mindset

**[00:25:42] Peter Smolich（Morgan Stanley）**：Yeah, so that there's the side of of of financing and sponsoring here as well, so yeah

**[00:25:52] Rob Moffat（FINOS）**：Okay, so um So last week I I struggled to work this into the conversation as well

**[00:26:01] Rob Moffat（FINOS）**：Somebody in the chat actually is helping me out here, because I think it's Jeff, asks about token usage. And so I wanted to try and bring up the question of how AI might change in a source being done in your organizations. And Mark, you've actually prepared some slides to talk about this, right? social do you want to kick us off on that question because oh yeah jump in so oh you changed it uh

**[00:26:33] Mark（TD Bank）**：yeah sorry yeah new math what was the new math before that was that was the uk version i guess

**[00:26:38] Rob Moffat（FINOS）**：right is that yeah well even though we were in america yeah you picked me up on that and made change it to math.

**[00:26:46] 未确认嘉宾（少量发言）**：I kind of liked it, like I think it sounds better, but yeah, so one of the things that

**[00:26:55] Mark（TD Bank）**：we talked about and have been talking about amongst ourselves for a while is the concept of communication patterns within complex organizations. Everyone who's read the mythical man month is familiar with Brooks law, and I think a lot of people are familiar with Conway's law as well. And it's all about communication patterns and the more people that you add. It's like your communication patterns don't just... you know, like you add one person, you don't get one new channel of communication.

**[00:27:38] Mark（TD Bank）**：You add two, you don't get, so you see the formula there. And basically what this is talking about is that when you add more people, the communication patterns between those people gets more complex, more expensive. And you think about, Any of our companies, I mean, TD has like over a hundred thousand people. I don't know about Morgan saying, like RBC is similar as well. So communicating in our companies is very time consuming and expensive. If we want to send an email, do a Teams chat, I think we've all been in meetings where there's 10, 20 people. we all start calculating in our mind,

**[00:28:23] Mark（TD Bank）**：how much is this meeting costing because of all of these people?

**[00:28:27] Peter Smolich（Morgan Stanley）**：And- Believe it or not, people created small plugins for Zoom and Teams, which does this calculation for you on the fly.

**[00:28:34] 未确认嘉宾（少量发言）**：Exactly, yeah.

**[00:28:36] Mark（TD Bank）**：And so one of the-

**[00:28:37] Rob Moffat（FINOS）**：Are they InnerSource plugins there, Pete?

**[00:28:39] 未确认嘉宾（少量发言）**：Yeah, yeah.

**[00:28:40] Mark（TD Bank）**：So one of the famous lines from the mythical man month is, so if you have a project that's late, when you add more people, it gets more late. And the, I mean, the math behind that you see that there is, you know, the math behind it is if you add more people to your project, your communication patterns go up. and you have to communicate more with those other people and that takes time, that takes effort, that takes money. And so what we've been talking about is when it comes to agentic and it comes to agents doing this work, does that change? And especially when it comes to

**[00:29:22] Mark（TD Bank）**：source because if you have agents that are able to do things very quickly within our complex companies, but can they do that in a way that Brooks law no longer applies? And so a use case for this came up recently out of Stanford, where in a week's time, they have 37,000 agents come up. with a new, I think it was like a drug or a new, something to help people with lung cancer. And so if you think about that, like 37,000 agents in a week's time

**[00:30:05] Mark（TD Bank）**：came up with this new therapy, just imagine applying Brooks Law to that. that would be, what is it, like 684 million channels of communication between those 37,000 people. But with agents, they were able to do all that work effectively within a small period of So, the question is, one, does Brooks' Law no longer apply with agents? And then second, with regards to InnerSource, are we able to do InnerSource better and cheaper with less expensive communication patterns if we're leveraging agents?

**[00:30:48] Mark（TD Bank）**：Rob, because I think I missed anything there.

**[00:30:50] 未确认嘉宾（少量发言）**：No, I think that's the...

**[00:30:51] Rob Moffat（FINOS）**：the thesis, isn't it, right? The communication patterns are changing, but that fundamentally affects the economics of organizations and teams, and therefore should affect the way we organize

**[00:31:05] Peter Smolich（Morgan Stanley）**：software in our companies. Although, and I will wear my oversight committee and AI security hat here, We have to be careful, because we have seen what happens when thousands of agents come together and have a bad idea. So you need additional governments, guardrails, harnesses, and so around this to make sure that they are not going the wrong way.

**[00:31:36] Rob Moffat（FINOS）**：Yeah, that's it. Alspeth, did you want to jump in on this, or?

**[00:31:44] Elspeth Minty（RBC Capital Markets）**：I don't think I have much to add to what Peter and Mark have said.

**[00:31:49] Rob Moffat（FINOS）**：So, I mean, so I think this is talking a little bit to Jeff's question about token usage and trying to get. more efficient use of tokens within an organization. We've not really hit it head on. Would anyone like to sort of talk a bit more about that specifically? I'm not sure it's completely in our questions. Yeah, I think, again, going back to

**[00:32:19] Mark（TD Bank）**：Brooks law when it comes to you know, measuring those communication patterns again, it's doing it in a way that people talk, people send emails, people send text messages. But if you want to think of it as like the new math, those 37,000 agents were consuming tokens, I'm assuming, unless they were. running locally and using an open source model, then the tokenomics actually changes there quite a bit. But again, it's like, if you think about what becomes expensive with agents, it may not be the communication pattern

**[00:33:03] Mark（TD Bank）**：that becomes expensive.

**[00:33:06] Mark（TD Bank）**：Because,

**[00:33:08] 未确认嘉宾（少量发言）**：you know, like,

**[00:33:09] Mark（TD Bank）**：if you have agents that are talking to each other and working together, like the communication pattern is just totally different than humans. What may become expensive is again, the tokens, the infrastructure, and then what happens with regards to, and Peter, you kind of touched on it, like what happens if they provide something to humans? And again, it takes us... know, 10 years to figure out what they actually did. So, I don't know if there's an easy answer to this, but I think, you know, we may be shifting from expensive communication patterns to

**[00:33:52] Mark（TD Bank）**：tokens, but also the time it takes to review what the agents have actually provided to us after this

**[00:34:01] Peter Smolich（Morgan Stanley）**：You know, you go from monitoring communications, which is something you do, to kind of jailing agents, like ... yeah. Which is an interesting change, in what you have to do. But, on the other hand, if I talk to my policy people, they say it's not that much different.

**[00:34:27] Mark（TD Bank）**：Yeah. Yeah. And I mean, Rob, kind of bringing this back to InnerSource as well. I mean, I'm not sure if we touched on it before, but like one of the things that I've seen holding back InnerSource is the expensive communication patterns, because you have to share details with your manager, you have to share detail with the other team, you have to justify your work. So If you give that to a controlled agent with guardrails,

**[00:34:58] Mark（TD Bank）**：do those communication patterns go away and do you just get a poor request that you have to review, right?

**[00:35:05] 未确认嘉宾（少量发言）**：So it's interesting.

**[00:35:08] Peter Smolich（Morgan Stanley）**：You know, in a company of the big size, having an internal community, a user group internally might be... a lot of policies and a lot of things that you have to do for it. If this happens through agents,

**[00:35:21] Elspeth Minty（RBC Capital Markets）**：it might be something easier to do. There is a lot of legwork when you're doing an in-source contribution. You have to have the conversations up front. People need to know what's coming and that takes time from both sides. So I can absolutely see. Agents being a real a real help in short-cutting. Yeah

**[00:35:44] Mark（TD Bank）**：And that's a good point as well is with regards to context If you give an agent your entire code base How long would that take a human to be able to consume and understand that that's expensive as well?

**[00:36:03] Rob Moffat（FINOS）**：So, I guess what we're probably giving the impression to the people at the conference is that, like, banks are full of policies and, like, procedures and governments, and I...

**[00:36:18] 未确认嘉宾（少量发言）**：It's not necessarily not true.

**[00:36:21] 未确认嘉宾（少量发言）**：I think it probably is.

**[00:36:24] Rob Moffat（FINOS）**：Something like InnerSource and OpenSource are things that we think... through in the policies and governance kind of way.

**[00:36:33] Rob Moffat（FINOS）**：But yeah, one of the questions that we didn't get to in New York, but that I wanted to get to was like, so we have open source program offices. We have InnerSource teams. We have architecture teams. We have engineering teams. We have all these people writing policies, governance, controls.

**[00:36:52] Rob Moffat（FINOS）**：Is this sufficient for this kind of InnerSource explosion that Mark's talking about here, like this AI-enabled InnerSource explosion? Or are we going to need to see some big changes in banks to sort of cope with that? Or are those existing structures going to be enough?

**[00:37:15] Elspeth Minty（RBC Capital Markets）**：I think there's big changes for everyone. I don't think it's just banks.

**[00:37:20] Elspeth Minty（RBC Capital Markets）**：And I've never written a procedure in my life, but I do write patterns.

**[00:37:26] Elspeth Minty（RBC Capital Markets）**：But I think a lot of it, though, is I think the biggest change for me is that it's forcing us to think in what are we actually trying to achieve. early on in the process rather than let's just throw together some code and put it out there and see what people think. If you're going to get a good result from using AI to generate a project or code or anything, you have to go in knowing what it is that you want to get out. And I think that's often not a case with a lot of the way that we have done, certainly myself,

**[00:38:11] Elspeth Minty（RBC Capital Markets）**：I've done projects in the past. I'm more of an experimentalist. But I think it is changing the that we think about things. I think that the same... structures for me probably, like the OSPOs, the InnerSource groups, probably more as much engineering as developer groups. There's still a lot of value in those, but I think it's kind of

**[00:38:37] Peter Smolich（Morgan Stanley）**：changing a little bit the way we think about things. We use this point to advertise another to those things. So, calm.

**[00:38:48] Peter Smolich（Morgan Stanley）**：something that helps if you have this many policies and this many offices and this many everything is if there's a way to communicate and discuss architecture in an AI understandable AI verifiable explainable but also at the same time human understandable human modifiable and so on way so That's why COM, C-A-L-M, was created, which is a way to describe architecture, in a way that's both human understandable, but also machine readable, machine available, machine applicable, actually, as well. So...

**[00:39:29] Peter Smolich（Morgan Stanley）**：Yeah, if you look it from this angle, you need common language. Same way you try to standardize how you represent the bond at the company. You know, you don't want 20 teams representing bond different way. The business object, same way you don't want multiple teams to talk about architecture. in a different way and have a different understanding what is a port or what is a security barrier looks like, and so on.

**[00:40:01] Mark（TD Bank）**：Yeah. And the other thing I'll add is. Um. I think all of us within banks would please ask, no more procedures, no more controls. We have enough. The one thing that we need to do is make those controls and procedures and standards, make them AI native. So we're allowed to take advantage of all of these amazing. agentic measures and everything that we have available is just rewrite these things so

**[00:40:29] 未确认嘉宾（少量发言）**：they take advantage of that.

**[00:40:32] Peter Smolich（Morgan Stanley）**：So many parts of the thing from like understanding LDS, writing release notes, generating evidences, because everything can be AI driven or AI done fully. Yep.

**[00:40:46] Rob Moffat（FINOS）**：Yep.

**[00:40:47] Rob Moffat（FINOS）**：Yeah, I'm just actually thinking about that Calm example, Peter, because Calm's a really interesting project in that it was contributed initially by Morgan Stanley. And it felt like it could have been the sort of project that Morgan Stanley kept as an InnerSource project and just wrote themselves. But you decided to...

**[00:41:07] Peter Smolich（Morgan Stanley）**：open source it yeah there are multiple reasons for that so one of the reason ones first we saw that it will help us discussions with vendors you know and you know you are able to go to software vendor and tell them okay this is how my infrastructure looks like now can you describe your part of the and we will see how they match. the other thing that we figured out that if we make it open source and available through something like FINOS then vendors would be able to use the system themselves so right now we have two three different vendors that are using com inside their application so you can generate something with

**[00:41:48] Peter Smolich（Morgan Stanley）**：that application and it will generate the architecture for that something this is mostly code generation or security tools. that will generate the calm description of what they just did as well.

**[00:42:01] Peter Smolich（Morgan Stanley）**：So we obviously saw the value of being open source, but also we saw why other banks would like to contribute to it. Hence it ended up in FINOS and not just a Morgan Stanley open source project.

**[00:42:15] Elspeth Minty（RBC Capital Markets）**：And it was open source right from the start as well?

**[00:42:20] Rob Moffat（FINOS）**：And just to sort of close the loop on this, we have other projects and I'm thinking like Legend where there is an open source core and then they have in a source extensions internally in their organization. Is that something that you can see happening for Calm as well?

**[00:42:37] Elspeth Minty（RBC Capital Markets）**：I think it already has.

**[00:42:39] Peter Smolich（Morgan Stanley）**：Already has, so Calm has internal modules of course, same way as TraderX or. or all these other projects that you have seen in Taifunos, do have, at many of the companies, like InnerSource plugins or InnerSource parts as well. Making sure that, you know, no company wants to replace and rip off and computer replace what they have, but when it comes to the surface, yeah. you are happy to modify the surface to align with one of these tooling.

**[00:43:14] Rob Moffat（FINOS）**：Nice. So yeah, I think that's a good example of that sort of spectrum, that porous border that we're talking about between the InnerSource. We've got one last slide, and then we'll go to the questions, I think. But I just wanted to put up this last slide, which so we wrote that report in. last year about internal forks and the cost of internal forks. And we've been forced to rethink this whole thing and look at the idea that perhaps internal forks are, as Mark said earlier, the economics of all this is changing fast. And so internal forks, that's true for those too. In certain cases, they're much more valuable. you've got a different vulnerability profile

**[00:43:59] Rob Moffat（FINOS）**：and you've got an ease of patching them now that you never had before.

**[00:44:05] Rob Moffat（FINOS）**：So, yeah, so this is kind of, obviously, anything AI is out of date by next Tuesday, but this is kind of what we're seeing at the moment in our projects and our organisation. Ellsworth, do you have a view on this or?

**[00:44:20] Elspeth Minty（RBC Capital Markets）**：is probably new to you. Yeah, I've not seen it before, and I'm kind of interested in it, so I'm not sure I agree with it. Just to be difficult. I mean, yes, it does make it easy. AI does make it easier. I don't think it makes it cheaper, and I don't think it makes it more practical. And actually, I think it could do the opposite. If it's easy to fork code, we're going to end up with people with different, every individual project is going to have or could have their own forks of the sets, slightly different forks of the same projects.

**[00:45:05] Elspeth Minty（RBC Capital Markets）**：and then you end up with...

**[00:45:08] Elspeth Minty（RBC Capital Markets）**：um interoperability issues it's and you know the the amounts of work that you're going to end up doing just or the AI is going to end up doing and tokens that you're burning to maintain these these things um i think it's i mean i don't think for me the underlying idea of manage this stuff if it's open source, manage it in open source. If you need to make a contribution, make that contribution. That to me is still the key. It just feels like really bad engineering practice to say, okay, forks are good, are okay now.

**[00:45:54] Mark（TD Bank）**：Yeah. The one thing I find interesting in this conversation and I think this is kind of timely based on something else going on in the AI community is the concept of a key man or a key person risk, right? If you have forked this thing and there's one person who controls it and that person gets sick or moves or moves to another job, whatever, then. who's gonna manage that, right? And this is one of the things, I mean, I know there are numbers with regards to, you know, projects that are no longer being supported, but that's, I think, less of a problem than a lot of the code that we have internally.

**[00:46:39] Mark（TD Bank）**：Maybe some cobalt code floating around there that no one knows, you know, hey, who wrote this and are they still around? I mean, if you're forking anything internally and that person who's kind of controlling that leaves, like, what do you do? Does it just die? So that's another consideration to think of.

**[00:47:01] Peter Smolich（Morgan Stanley）**：You know, when you are thinking that, oh, AI will just take that over, yeah, think it again. Not necessarily going to be working. Thank you.

**[00:47:09] Rob Moffat（FINOS）**：Uh, yeah, fair enough.
