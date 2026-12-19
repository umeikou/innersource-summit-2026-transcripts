# 13 · Thomas Froment – AI & InnerSource: Building Trusted AI Platforms for the Enterprise

**全片位置**：04:55:43–05:22:56（全片时间轴）　|　**本段时长**：00:27:14　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Thomas Froment | 359 | 23.1 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:05] Thomas Froment**：Hello everyone, and thanks to the InnerSource Commons for having me today. Actually, it's really nice for me to be here because InnerSource Commons is actually part of my own journey. I spent several years working on InnerSource, and today, as you said, I work for the Eclipse Foundation, so on the open source side. and over the last few years I've been trying to connect these two experiences actually because I think quite a few things we learn from InnerSource become very relevant again when organizations start building AI platforms and AI capabilities internally today. So what I would like to do is

**[00:00:49] Thomas Froment**：simply share some of these connections with you and based on my own experience and hopefully some of them will resonate with what you are seeing in your own organization.

**[00:01:04] Thomas Froment**：So as you see, I am Thomas Froment, Program Manager for the Development Tools at the discoverance. At Eclipse, I work with communities building and maintaining shared developer tools,

**[00:01:22] Thomas Froment**：and as you can imagine, increasingly AI-related developer technologies. So today, I spent a lot of time looking at collaboration from the open source side, but still have this in-house background in my mind. And that's really where it comes from. So let's start.

**[00:01:47] Thomas Froment**：Then I will start with a few things from in-house experience. And then I would look at what changes from my perspective when we started sharing AI capabilities inside an organization. I will use a few Eclipse Foundation open source projects as a concrete example, but I am not here to sell anything or to sell any open source project along the way. And towards the end, I will come back to what I think we need from a people and organizational perspective to make this. fully sustainable for an organization.

**[00:02:30] Thomas Froment**：Well, my Innosus journey started in Thales back around 2016. I spent about 5 years working on a program where the idea was to quite simple. As you can imagine it's basically like most of you, it's how we can help development teams collaborate across the boundaries of a very large industrial group like Thales. And as many of you here already know, making the tooling parts, making the repositories available uh, was. probably the easiest part of the work. The difficult question were things like,

**[00:03:15] Thomas Froment**：who maintains the shared code, who has time to contribute, time, time, time. Who benefits from the work and how do we create enough trust between teams for people to actually collaborate? So... After Thales, I co-founded a company helping organizations with in-house adoption and that gave me another couple of years to see the same kind of questions, but in very different environments. It's also around that time that I became involved with the InnerSource Commons and at that time we launched the InnerSource French chapter of the InnerSource

**[00:04:00] Thomas Froment**：Commons Foundation. And in 2024, I joined Netflix Foundation. That's it. So what I find interesting Everything is with AI.

**[00:04:10] Thomas Froment**：you will not be surprised that with AI, some of the problems feel surprisingly familiar.

**[00:04:17] Thomas Froment**：But yeah, we can imagine, I think we cannot make an InnerSource talk without the famous silo picture. This is one of the key topic and recurrent discussion in any InnerSource. But this is the reality. So let's imagine, but in the case of AI, we have additional complexity from my perspective. So you can imagine this, what you see here, very typical situation. I have seen this, including in some organization I'm connected with through my work at the Equalization Foundation. Even if we are in an open source organization, we see this in...

**[00:04:59] Thomas Froment**：practice. So we have a team, we're, let's say, adopting a coding assistant, and our team selects a different model, a further one builds an agent with its own prompt tools and access to internal systems, and each of those teams may have a perfectly good reason for making those choices, of course. But as those experiments grow, organizations can also start accumulating, accumulating repeated integrations, different rules of different ways of doing things and capabilities that only a few people actually know how to maintain. The very common situation and but here as you can see you have a new dimension.

**[00:05:44] Thomas Froment**：It's not only libraries, source code, you have a combination of building blocks on AI infrastructure, things that have to be shared or have the same challenge. So you can imagine a connector built by one team, maybe difficult for another team to discover, an evaluation, maybe repeated simply because the previous results or the context behind them are just not available.

**[00:06:19] Thomas Froment**：So this is probably, as I said, it's an additional complicity. And And so the question for me here is how do we turn useful local work, these useful local works and experimentation and sometimes deployment into capabilities that other teams can understand, reuse, improve and maintain? And that is a question and those practitioners are already very familiar with.

**[00:06:51] Thomas Froment**：And so, let's go one step further. One possible answer is to start straightening, I would say, AI capabilities as shared enterprise infrastructure. And that could be, it looks like a theoretical view, but that could be something very concrete, actually. For example, a common integration with an internal service. a reviewed agent configuration, a reusable evaluation material, or maybe just at first some guidance on how a model can access company information. And no, having shared the baseline,

**[00:07:33] Thomas Froment**：it doesn't mean every team needs to make exactly the same choices. teams can still choose what works with their own use case. But the important thing is that when something is useful for others, there is a clear way to reuse it and improve it. And this is where familiar in InnerSource practices become really, really useful, really useful. So a shared capability needs documentation, let's say. Let's take the checklist. It needs documentation, it needs identified maintainers, it needs a contribution path. People need to know how decisions are made and how changes eventually reach other users.

**[00:08:18] Thomas Froment**：And what we share is not just source code and a prompt, an evaluation. and agent configuration can really depend on assumptions that also need to be explained and shared. And without that context, we use is from my current perspective, very, very quickly becomes a kind of guesswork. So for me, the platform is not. just the software. The AI platform is not just the software, it's also the way people collaborate around it. And well, there is another thing I've learned quite quickly

**[00:09:00] Thomas Froment**：with InnerSource. As you know, just because you make the code available doesn't mean people suddenly have a reason or time to contribute.

**[00:09:13] Thomas Froment**：One business unit may pay for the development, while another gets much of the benefits. This is more true in big organizations with multiple entities. This is surprisingly true even in small organizations. A team may really want to contribute but its own delivery commitments leave very little time to work on something that is owned by somebody else. Maintainers can really easily become a bottleneck and this is something inner and open source have in common.

**[00:09:50] Thomas Froment**：There is also, I think, very often, we forget the individual dimension.

**[00:10:01] Thomas Froment**：Internal contributions often have quite limited visibility outside of the immediate programming, I mean, for InnerSource. And this is the difference with public open source. With public open source, developers can sometimes gain recognition across organizations and outside organizations, sometimes worldwide recognition. And you create a visible record, and it's good for them, it's good for then to build relationships with a wider community. And this, from my perspective today, that... partially explain why the two-gram ratio model, so inner and InnerSource, can feel really different. I mean, this individual level is really different. But of course, having said that,

**[00:10:44] Thomas Froment**：none of these benefits happen automatically. And even if you have a level of internal condition in your InnerSource program, in... And in both cases, you still need people and organizations willing to support the maintenance work. And again, As you know, an open repository doesn't create that commitment by itself. And so in practice, contribution needs to be something we recognize and plan. And who has time to review, who pays for maintaining the shared capacity? How does the contributor own the team benefits? And well, those questions need to be part of the design of a shared AI platform.

**[00:11:30] Thomas Froment**：And otherwise, technically, you may be able to share, but organizations still cannot rely and make it work. And I see it in action today in my current position. Another thing I would like to learn from InnerSource, from my past experience working on InnerSource and various InnerSource programs, is that sharing is not binary. And if he's This view is probably, from my perspective, probably even more relevant in the context of AI with this new dimension between model and sharing model, sharing context, sharing AI, agentic AI configuration, and unsharing source code, of course.

**[00:12:12] Thomas Froment**：There can be several collaboration boundaries. So this slide is just an illustration of what I have seen from my own experience, probably some organizations have maybe even more different kind of progression boundaries. So, at one level, some companies share only between the limited number of legal entities for a very good reason. It could be legal, it could be compliance, it could be whatever, export regulation, and so on. At another level, the same building blocks may be available across all the groups.

**[00:12:53] Thomas Froment**：And I even see sometimes collaboration being extended beyond the organization. So, for instance, we've selected partners because we, you, suppliers, partners, contractors, or our customers sometimes, yeah. So, there are different sharing models. and not something you can use automatically and that this is another dimension and the condition under people can reuse and modify what is shared is something really important to analyze here. And some arrangements, as you can see, I have seen some arrangements that are very permissive, but it's not always applicable in all the organization.

**[00:13:37] Thomas Froment**：So, by the way, you are an expert in this room of the InnerSource Commons Foundation. There is an InnerSource Commons pattern around this. It's called the InnerSource license. This is useful when you define the rights and obligations between all the entities.

**[00:13:57] Thomas Froment**：And again, I believe this distinction, having this in mind, is particularly relevant with AI, with this new dimension of what we share with AI.

**[00:14:08] Thomas Froment**：No, we're... For me, now there is another question on top of all of this. What exactly are we sharing? Let's go a bit deeper on this one. Because when people say, oh, an AI system is open, they can actually be talking about very different things.

**[00:14:30] Thomas Froment**：There is the software on the model, the development environment, the agent runtime, the orchestration layer, integration, and then there are the model weights, the training code, information about training data,

**[00:14:46] Thomas Froment**：and the terms governing those assets can be used, and they are really different things. Having access to model weight is useful, but it doesn't automatically tell us everything about how the model was built and what you are allowed to do with it.

**[00:15:09] Thomas Froment**：There are organization-owned assets, prompt, regression material, and so on. The point I want to make here is that it's very simple. When we say that something is open, we need to be clear about which parts we mean exactly and what people can actually do with it.

**[00:15:34] Thomas Froment**：Okay, you may think I'm stating the obvious, but actually it's not so obvious when you look at what people are trying to do, and especially when we are talking about AI infrastructure, AI platform inside AI sharing as an InnerSource program, as part of the InnerSource program. So, well.

**[00:15:56] Thomas Froment**：And again, all the choices can coexist. So making this analysis even probably even more complex.

**[00:16:05] Thomas Froment**：So as a next question is how to make all of this manageable.

**[00:16:13] Thomas Froment**：We say, and if we are an architect in this room, you will say, oh, let's do an architecture. And at the bottom, you can have. shared foundation, shared building blocks. Let's say at least the development environment, but probably you need to add extension mechanism,

**[00:16:33] Thomas Froment**：mechanism integrations, execution capabilities, things that several teams can reuse, can actually reuse for doing an... having the benefits of AI. Then on top of this foundation, Tim builds capabilities for their own work and then an agent can understand a particular business process, a tool may connect to an internal system and the code that the tool may be shared much more widely than the credential of the data it needs to operate.

**[00:17:03] Thomas Froment**：So those boundaries need to be explicit. You need to clarify who can discover it, who can change it, who can execute it. And then when they execute it, which resources are they actually allowed to access?

**[00:17:22] Thomas Froment**：You can imagine the complexity of doing this thing in your own organization. I see. people currently deploying these kinds of things, and this is obviously challenging. Deployment is something else, it's another choice. Some organizations may have cloud services, some may have hybrid, and some may have constraints and want to work in a fully isolated environment.

**[00:17:52] Thomas Froment**：Basically, the same applies for the model selection. You may use one service for one task, another dependent model for a different task, and you can see all the combinations of this. And of course, that works, still depends on the actual capabilities and constraints of each component. And for me, this is a real architecture connection between Inner and OpenSource. So... Finally, using shared building blocks where they help while keeping internal teams a clear way to build, share, and govern what they create on the top.

**[00:18:33] Thomas Froment**：And well. This is a slide on Eclipse Foundation projects. Again, just take them as examples of projects from the Eclipse Foundation ecosystem, just to make it a bit more concrete of when I say you could have shared building blocks or shared foundations.

**[00:18:56] Thomas Froment**：It's one of the stats that some people and more and more people are using as a real open-source building block for doing AI and they are all Eclipse Foundation projects. And it's not only source code, it's projects and services like AI Registry and OpenVSXR. services running and providing some very important features like extensibility for

**[00:19:22] Thomas Froment**：OpenDSX, the VS code with VS code compatible extension.

**[00:19:28] Thomas Froment**：We have a platform at the Eclipse Foundation called Eclipse TIA. This is an interesting, this is a real open source AI tool platform. It's not only an idea, it's a set of building blocks you can reuse to build your own product and to have, let's say, AI enabled development tools or maybe development just to create your own product.

**[00:19:51] Thomas Froment**：More and more AI actors are developing a need to control, and you need to control, what's... the agent will do because of course we develop very powerful agents today and that you want to make sure the agent is so powerful that you want to make sure that you will not break something or just do something wrong so at the Eclipse Foundation we have Eclipse most of the tool providers today in the market are building their own isolation tool. Eclipse Enclave is an open source Isolate. basically an agentic AI isolation framework for AI. And finally, we have this question of trust. As we started, we started this presentation with these two keywords, control and trust.

**[00:20:37] Thomas Froment**：You need to control what you build, what you run. So what you build could be done with things like... but you also need to integrate AI Artifact. By AI Artifact, I mean, for instance, parameters to MCP servers. skills, and you have more and more emerging standards for, for instance, for agents,

**[00:21:04] Thomas Froment**：and MCP agents, and well, you will, you will, you have more and AI artifacts that you can reuse, you can just download them on the web, but in the context. And especially in the case for any ASITM manager, it's a nightmare. You want to make sure you will, and the people who are using this AI artifact will just, will use trustable AI artifact. So for that, we have recently deployed, this is a new thing that we have deployed along with OpenVSX called AI registry.

**[00:21:38] Thomas Froment**：Again, it's one of the solutions, I'm not here to sell anything, and by the way, it's a free open source project, so I'm not here to sell it. So, well, if you are curious, you have more detail on the slide, and that leads to a pattern, I think it's quite simple.

**[00:21:59] Thomas Froment**：And this is this. adopt and share. So you adopt some foundation of open or internal building blocks. You adapt to internal needs. And then you share the reasonable path through InnerSource.

**[00:22:20] Thomas Froment**：And I've seen this on people starting from open source.

**[00:22:25] Thomas Froment**：building blocks or software or services, and then they adapt them to their specific InnerSource needs.

**[00:22:38] Thomas Froment**：Typically, if I give an example, one team may need a connector for an internal service, another team can review it, improve the documentation, or extend it to another use case. So, yeah, there are clear maintainers, and the most important is to have clear maintainers, again, contribution process, that capability has a much better chance, and then this capability has a much bigger chance to survive, we'll say, beyond the first implementation. So, well, sometimes... An improvement may also be useful to be upstream to the open-source project. With my open-source hat, I will not say,

**[00:23:19] Thomas Froment**：don't worry, you don't have to retrofit and to give it back to the project.

**[00:23:26] Thomas Froment**：Typically, let's say bug fix, reasonable improvement. something that doesn't contain internal business logic but in that case it might make sense to contribute upstream. Of course this is where inner source program office can can be really useful they can check that it can be actually be done and so other things can quite reasonably stay internal. From that perspective, I'm not an open-source extremist, I would say.

**[00:24:02] Thomas Froment**：I fully understand that it makes sense in many circumstances to organize your InnerSource platform like that. So, well, and for me... This is a very practical way InnerSource and open-source can basically reinforce each other. This is my vision today. So, technology is part of the story. And for shape capabilities to last, I think there are really three things that we need. As I said, people need to know who maintains the capability, who can review changes. And second, evaluation.

**[00:24:49] Thomas Froment**：So with AI, a change in a model, a prompt in a tool can change the behavior. So we need, in some way, to check that it still does what we expect. And this is challenging. Third, controlled access, if an agent can act on internal system permission, need to match what he's actually supposed to do.

**[00:25:14] Thomas Froment**：And well, this is where familiar in-source practices help again.

**[00:25:23] Thomas Froment**：everything we are used to do as in InnerSource practitioner. So the point finally is simply to that shared AI capability needs to be operated and maintained and not just published. This is feasibility, something you can achieve. I think this is where maybe I will influence your direction, hopefully. If you depend on single vendor open source or proprietary solution for your AIS system, it's much more difficult to do, way more difficult, and possibly not possible to do it at all.

**[00:25:55] Thomas Froment**：So what do I take from all of this before my conclusion? so InnerSource and OpenSource can reinforce each other. InnerSource help us to collaborate. So AI adds another important questions and we need to be explicit, not only about who can collaborate and what is exactly what is being shared. And if I have to suggest one of the starting point, I will keep it simple. Just find one capability that several teams really need, give it a clear owner and contribution path and choose where. where is, where are the shared boundaries? So, and this is, this is the kind of discussion we have at the Sovereign Air Foundation. So, we're running over Thomas, I'm sorry, as well.

**[00:26:40] Thomas Froment**：It's just a conclusion, it's done. So, I'm ready listening to listen to your conclusion to your I wish. Thanks a million. It was really interesting. I could ask a million questions. Do you want to read something? I wanted to interrupt this because I really wanted to get in a quick question before we completely wrap up as well.
