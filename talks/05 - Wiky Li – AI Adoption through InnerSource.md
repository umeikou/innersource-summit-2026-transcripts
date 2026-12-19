# 05 · Wiky Li – AI Adoption through InnerSource

**全片位置**：01:23:00–01:42:12（全片时间轴）　|　**本段时长**：00:19:12　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Wiky Li | 259 | 16.4 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:04] Wiky Li**：Thank you for joining this session. So, I'm Wiky Li from China. So, we are running the InnerSource team in China to accelerate the AI adoption through the InnerSource community. So today, I would like to share our experience. how we run that in the InnerSource community to accelerate the AI adoption. For today's session, I will cover three items. The first one is about AI coding challenge, especially for the AI coding, you know, scale out in a large organization. And the second thing is about our ETC approach,

**[00:00:50] Wiky Li**：effective harness. tooling, and InnerSource community to solve these challenges. And last one is about, I will share you some case study or examples how we are to leverage the ETC mechanism.

**[00:01:10] Wiky Li**：Start from the challenge, when we, so recently, if you look. look at the AI codings, you know, industry, that AI coding practice is evolved very quickly. You know, from the, I think, last two years, we are talking a problem engineer, the contest engineer. Now we are talking the harness loop engineer, even on some graph engineer. So it's evolved very quickly. But if we look at the result, implementation result,

**[00:01:45] Wiky Li**：here is some report, screenshot, or insights from the DORA report last year.

**[00:01:53] Wiky Li**：So the results quite varied. So AI is more like an amplifier to amplify your strengths, even your weakness. So if your team is a strong team with the standards, with the pipelines, with all the guardrails, that definitely can help you to accelerate the delivery efficiency. But if your team never have, do not have weak controls, lack of standards, it will bring some chaos.

**[00:02:28] Wiky Li**：So here are five challenges we identified when we're scaling the AI coding adoption. The first one is that we are not talking about the coding generation. We are talking about end-to-end efficiency. So the second thing is that we need to integrate the enterprise contact with the AI She's in. ensure that AI is generate some coding or context based on our background or our knowledge. And third thing is about quality and the security.

**[00:03:07] Wiky Li**：The last one is about engineer experience. So we do not want to. the AI adoption is only for a small group of people. We want the AI to empower every engineer in the organization rather than, you know, only a couple of teams. That's definitely not the efficiency gain for the whole organization. Oh, okay. Second part, I will talk about the ETC approach we are adopting to solve the five challenges. So when we come out to the ETC approach, when we look at the traditional way, when an engineer to master a new skill,

**[00:03:52] Wiky Li**：we actually use the ETC approach. Firstly, we may buy a book called Effective Java or C-Sharp. to harness that skill. Then the second one is to install a good tool, help us to develop for the coding part. And last one, normally we will draw in. join a community like a Stack Overflow to ask questions, to share the experience. So this is a traditional way how the engineer to master a skill. So we applied the ETC approach for the AI coding adoption as well.

**[00:04:36] Wiky Li**：So first one is about effective harness. which we co-build the skills, the data rules, and share the practice how we're using AI. The second thing is about tooling. So we bought a lot of popular tooling, like they have compiler, Cloud Code, Open Code, the vendor product.

**[00:04:58] Wiky Li**：The second thing is we also build some InnerSource tooling. It's not. just for coding, for the whole end-to-end, from analysis, design, deployment, anything in the delivery life cycle. The last one is about the community, because all those tooling, all the skills, all the contests we needed to co-build to share, that will be an approach to accelerate the... AI and to scale the adoption.

**[00:05:36] Wiky Li**：Here are some case study how we are running the ETC approach. So give you example for the coding agents we bought from the industry. Our approach is to use SDD and TDD as a guardrail to ensure the output quality and to reduce the ambiguity.

**[00:06:02] Wiky Li**：So SDD, I think there are a couple of the frameworks you will see in the industry. OpenSPI is one of the framework we are using quite popular to, you know, to from the design coding

**[00:06:17] Wiky Li**：and even the implementation. But the second thing is about how we ensure that the AI is you know, generate the right code with a good quality. So we are using the TDD plus STD.

**[00:06:37] Wiky Li**：Previously for the traditional way, TDD is more like a concept rather than a practical way because every time you needed to take care of, you know, the cost or, you know, the ROI. So we are not fully adopt the TDD for the traditional development. But when we're talking about AI coding error, coding generation is not a blocker. So TDD is like a mandatory way to define the test cases, define the scenarios to, you know, to got a very fun. whether the AI coding generation is correct. So there are two things I would share here

**[00:07:19] Wiky Li**：is we're using the butterfly test case design checklist to cover all the scenarios. And second thing is using the given one then to define the criteria for each scenario. Then those TDD cases, test cases. you know, to verify the AI coding generation.

**[00:07:42] Wiky Li**：The second thing I want to share is about InnerSource tooling. We have now just bought some vendor products. We also built some internal tools through the InnerSource approach. So, one example is for the software. end-to-end delivery, we are building the multiple agent solutions from the design, from the requirement analysis, design cogeneration, review, testing, and deployment. So it's multiple agents to work in sequential way to deliver, you know, the user requirement into the production. And apart from that.

**[00:08:22] Wiky Li**：We started these InnerSource communities from 2022.

**[00:08:30] Wiky Li**：So every year we have an event to encourage the people to submit the InnerSource products. Then we have an SME group to evaluate this product and identify the goods. quality in a source product to promote it. So this year is a fixed year. We run the InnerSource campaign. So when we, if you look at the numbers after the AI coding, the InnerSource tooling, it's grew sharply, we saw a lot of submissions. Because, you know, it's quite easy to, you know, to build a tooling in the AI era.

**[00:09:13] Wiky Li**：So how can, so one of the challenges for us is that how can we to select the good quality in-source tooling from those, you know, huge submissions. The traditional way we are using the SME sub-matter experts to review the, you know, each product, their role report, their documentation, it's never work because it's too many. So we are in our in-source community, we build an AI evaluation tool, which is based. to grab their report information, their documentation, their adoption rates, et cetera, then we will

**[00:09:56] Wiky Li**：have the six dimensions and report for each product, then it's quite useful and cost-saving. especially for the pre-selection phase so we can say, you know, to like a short list, the potential quality quality fund product, then we will assign SMEs to do the human review. So here is some example for the, you know, for the address of submissions. We run that. agent or to evaluate the products. So every product will have the evaluation report.

**[00:10:37] Wiky Li**：So based on the score, that is quite easy for the InnerSource community to show the list of the good InnerSource products.

**[00:10:48] Wiky Li**：The second thing I want to share is about effectiveness, effective harness. So you know that if you want to use. the AI better, so that the guardrails, the practice, the knowledge, even some skills is quite important. So, if you spend time on those guardrails and skills, we needed to, you know, to. encourage more people to use it, to feedback it, enhance it, and make it better and better.

**[00:11:25] Wiky Li**：So we create, in our InnerSource community, we build an AI coding practice sharing platform. We call it PromBook. So a couple, two years ago, it's a we only have a feature like a prompt library. So how to share the prompt, how to write a good prompt. And then we have the agent skills. You know, people can submit their skill. Then we have an auto approach to evaluate the skills and then share the skills. We integrate those skills with the developer tools to bring the better engineer experience to...

**[00:12:01] Wiky Li**：you know, every skill could be like, could be assessed by every engineer in a quite easily.

**[00:12:12] Wiky Li**：So this is the community. We build the like a prompt book, share print platform to, and those people went out during this journey with, before we. We didn't know each other at the beginning, but because of the community, because of the Innosauce Parlor, we gathered together to co-build this parlor.

**[00:12:39] Wiky Li**：Last one is about community. So, as I said, AI coding is not for the small team or, you know, Oh, oh. a couple of engineers to improve efficiency. We want everyone in the organization to be catch up and no one should be left behind. So we use the community to scale the AI adoption. Here is one example and a program we are running for three years. and to accelerate the AI adoption. We started this program in 2024. So at that time, we introduced the GitHub compiler.

**[00:13:24] Wiky Li**：But when we see the data, look at the usage, people are just using the sample prompt for the code generation. The quality is even a lot of people didn't use the AI. So we start a game fund challenge to build a stock trading product, a small app to trade in the Hengsheng index in Hong Kong because Hengsheng Index belongs to HSBC Group. So we link up with the Hengshen index and to build this game. then every engineer team, they form a virtual team. then use the AI to design the algorithm

**[00:14:06] Wiky Li**：to build the trading app, then we have a computation. So that's quite interesting. And we have like 500 people join the computation. And last year, we evolved the cookup to that stage. We are now Because we do not want people to play the AI coding like a game or just perform. We want to bring more business values. So last year, we focused on business-focused challenges to every team needed to build solutions for the target.

**[00:14:50] Wiky Li**：challenges to bring more value to the business. And this year, we trust more of these events as well. So we are focused on that AIS DLC to let every team to... build guardrails, like SDD or STD, TDD, or multiple agents solutions to deliver the business solutions and from the end-to-end efficiency, rather than coding part or the single part we want to be end-to- end efficiency and so with the strong guardrails.

**[00:15:31] Wiky Li**：OK. The last part is about some recap and key takeaways.

**[00:15:38] Wiky Li**：So what I'm sharing is that our ETC approach, effective harness, tooling, and community.

**[00:15:48] Wiky Li**：We learned this approach from the traditional way, how the engineer to master a skill. to solve the five challenges in the enterprise level for the AI adoption. So how to end-to-end improve the efficiency and generate anything based on the enterprise context and the outputs.

**[00:16:16] Wiky Li**：coding or any context should follow our quality gate and security gates and then it's about the scaling. We want everyone to be a part of this journey. No, I don't want anyone to be left behind. So that will be helpful for the organization end-to-end to improve the efficiency.

**[00:16:40] Wiky Li**：And the last thing I want to share is about some takeaways from a personal experience that's for the AI arrow, how we can survive in this AI arrow. First one, if we're dealing with AI tool or agents, so always keeping the human in the lead. We are in charge of everything and accountable for the decisions. So I'll never, you know, to like like the AI to autopilot always take the lead that agent or tooling is just you, you know, your employee something, you know, or your.

**[00:17:26] Wiky Li**：Your teammates so you you get the teammates to deliver the the right thing and you have the You have the criteria to judge The output the second thing is that for the InnerSource?

**[00:17:42] Wiky Li**：InnerSource build products, so we are not collaborated with humans. We also collaborated AI to build the InnerSource products.

**[00:17:56] Wiky Li**：So the standard, the technical standard, the category is more important than ever before because that's one can help the AI to join as a virtual teammates to co-build the product. The last one is that for the AI adoption, try to scale the AI adoption. I think the community may be a good choice or a good channel help us to create like a cross-department platform.

**[00:18:37] Wiky Li**：to share the co-built products, to share the experience, you know, then that's every team can be empowered in our area. So that's pretty much about my sharing. Thank you.
