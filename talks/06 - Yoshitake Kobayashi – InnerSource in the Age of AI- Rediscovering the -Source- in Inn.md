# 06 · Yoshitake Kobayashi – InnerSource in the Age of AI: Rediscovering the "Source" in InnerSource

**全片位置**：01:42:12–02:04:45（全片时间轴）　|　**本段时长**：00:22:34　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Yoshitake Kobayashi（东芝） | 348 | 16.5 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:05] Yoshitake Kobayashi（东芝）**：Now I would like to start my presentation, which calls InnerSource in the Age of AI, Rediscovering the Source in InnerSource.

**[00:00:18] Yoshitake Kobayashi（东芝）**：I'm Yoshitake Kobayashi from Toshiba, and I have several hearts inside and outside our company, but the most important for today is the bottom one. So some of you may know the Japanese version of the InnerSource learning path. I translated it with friends in the community. So this is why I came here today here.

**[00:00:42] Yoshitake Kobayashi（东芝）**：So when we hear source, most of us think of the source code, I think. Depositories, full request. That is what we always share. And when people explain InnerSource, they usually start with source code, too. But I think there is a second meaning we should consider, the source of knowledge. What do we know about our systems? Why they work this way? Who to ask? In the age of AI, The second meaning becomes very important,

**[00:01:20] Yoshitake Kobayashi（东芝）**：because this is what AI needs to work for us in a company. AI can write a code, but AI can understand our systems only through the knowledge we share. So my question today is this. If source means knowledge, What changes in AI era? Let me start with a small story.

**[00:01:47] Yoshitake Kobayashi（东芝）**：It's about slide template. Some time ago, I made a map template. Map is a tool. It makes slides from markdown. Many engineers wanted to write slides as easy as possible as plain tickets. But they also had to use our company fault. That was a small pain, so I made a template in the company format and shared it inside the company. I even made a poster to introduce these solutions. I wanted to find users and get ideas. So feedback comes in.

**[00:02:31] Yoshitake Kobayashi（东芝）**：and the temperature goes better now.

**[00:02:35] Yoshitake Kobayashi（东芝）**：This is the kind of InnerSource working well. A simple answer to common pain spread by itself. After a while, it becomes very stable. And it need almost no maintenance. And it become quiet. I thought it has finished something.

**[00:02:57] Yoshitake Kobayashi（东芝）**：But then one day, I saw another team's slides by chance. And I saw my template. It was my template, but not exactly same. So they had added their own improvements. So I talked to the persons, are you using map template? And they said, yes. So that was very... happy to me, but then I learned the other teams also did the same things. Each team took a template and made it better in its own way. I didn't know about it until that day.

**[00:03:41] Yoshitake Kobayashi（东芝）**：So this is a picture. As a product, it was a success. but the improvements never came back. The original didn't change. The source of knowledge didn't grow.

**[00:03:56] Yoshitake Kobayashi（东芝）**：And here is the important part. I asked the persons, they wanted to give the changes back. They had to motive, but cleaning up the changes for others takes time. even this AI era, and they had no time. So it was quiet, but it was not finished. And I found out only by chance. So why this kind of thing happens? And what changes with AI?

**[00:04:31] Yoshitake Kobayashi（东芝）**：Before I answer, let's look at what we really build with InnerSource.

**[00:04:39] Yoshitake Kobayashi（东芝）**：It is not only code, shared repositories, review histories, decision records, meeting notes, and transcripts, and something like that. This shows how we reach the decision.

**[00:04:54] Yoshitake Kobayashi（东芝）**：So the history shows what changed, and also why. That why is a key point today. All of this together gives us a source of knowledge.

**[00:05:09] Yoshitake Kobayashi（东芝）**：In software, reuse is normal. We copy a library, we fork a repository, but in hardware Many people think reuse is difficult. A board design depends on the specific parts. It's tested, certified, and then frozen for years and years.

**[00:05:33] Yoshitake Kobayashi（东芝）**：When they try to create next board, it uses different parts and has different specifications and limitations. So the old design usually doesn't fit for that. But let's look at the different way. When we designed that board, we made many decisions. Why this part? Why this margins? Why this choice and not another one?

**[00:06:07] Yoshitake Kobayashi（东芝）**：We can use these reasons even if we cannot re-use the design. So hardware is the same, I think, so that knowledge is able to travel. If we leave the reasons, the next team can re-use the thinking, even for a new board.

**[00:06:28] Yoshitake Kobayashi（东芝）**：So, how you can keep the Y? One simple way is the ADR. Here ADR means any decision record. It is not only the architecture. And it can be very right. And this is just my opinion. At the minimum, three items, maybe this is a beginning. So the decisions, the reasons, and the date. So this card is a real one I use. When I wrote this slide deck, I worked also with AI. And when I removed one slide to the appendix,

**[00:07:14] Yoshitake Kobayashi（东芝）**：that is recorded why I removed it. So this kind of things I can reuse. when I think, yeah, what I did and why I need these decisions.

**[00:07:31] Yoshitake Kobayashi（东芝）**：So in my work, I also ask AI to write other fields, such as alternative considerations, to make the decisions.

**[00:07:42] Yoshitake Kobayashi（东芝）**：So for example, for workflow, we built with AI agent. AI can write a draft quickly, but people check the why. Only people know it. To be honest, the first reader is myself.

**[00:08:00] Yoshitake Kobayashi（东芝）**：These records help my next decisions. And sometimes, when we open it, that maybe use the others later.

**[00:08:12] Yoshitake Kobayashi（东芝）**：So now, let's put it all together. When we work in the InnerSource way, we build a source of knowledge. AI can read this knowledge. And AI helps more people reach that source. AI makes it easier to read new code, find what already exists, and join other teams' projects.

**[00:08:38] Yoshitake Kobayashi（东芝）**：So each one makes the other stronger. And look at what is changing. Our main asset is not only called now, it is also decisions, rules, and intent. Our jobs moves from writing every line to checking and judging.

**[00:09:01] Yoshitake Kobayashi（东芝）**：Knowledge moves from people's heads. to place AI can reach, and AI can bring the right information to us, but only when the network is connected.

**[00:09:17] Yoshitake Kobayashi（东芝）**：So silence serves AI. Inertia feeds it.

**[00:09:24] Yoshitake Kobayashi（东芝）**：So why didn't the map changes come about?

**[00:09:29] Yoshitake Kobayashi（东芝）**：The loop doesn't always work. The same AI can take us in two directions.

**[00:09:38] Yoshitake Kobayashi（东芝）**：First one is AI can help us find other people's work and use it. And second one, AI can make it very easy to build our own versions. Then we don't even look. That is hard. So people don't mean to do it. It's just faster by using AI. Each person works faster. But together, we end up with many copies of almost the same things. AI do not choose that direction.

**[00:10:19] Yoshitake Kobayashi（东芝）**：The problem is not new. Before AI, when you use another team's code and got stuck sometimes, you might be asked to the owner. That question was more important than it looked.

**[00:10:37] Yoshitake Kobayashi（东芝）**：It told the owner that someone using just their work. So sometimes it comes with a bug report or a good idea. So it was a signal, but to the source.

**[00:10:55] Yoshitake Kobayashi（东芝）**：So with AI, you often don't get stuck. AI makes it for you or fix it for you. So there is no questions and no signal. My map story happened even without AI. Forks always live quite quietly. But with AI, it is easier than ever to make your own fork. You can copy something and change it in the midst. So forks happens much more often than before. And each one lives quietly.

**[00:11:35] Yoshitake Kobayashi（东芝）**：Folks that never come back are not new. What is new is how many there are and that we don't notice them anymore.

**[00:11:49] Yoshitake Kobayashi（东芝）**：So why don't the changes come back? There are three roles. First, no motive. It works for me. Why should I do more? And second is no time. So they are very busy. Cleaning up a chance for others takes a lot of work. Third, no way to explain. If they are like most of the changes, it may not know why it changed. Then it is hard to send a public request, because They are quite difficult to explain that. In the map case, the motive was there. The time was not.

**[00:12:34] Yoshitake Kobayashi（东芝）**：So please notice one thing. Only one of three is about people's feeling. The other two are about cost. So time to prepare and work to explain. So please remember this. I will come back with two. So let's think about friction. So some friction stops us. Code is hard to read. Things are hard to find. When we work across teams, the hard part has always been missing context. We are happy to use this kind of frictions by using AI.

**[00:13:18] Yoshitake Kobayashi（东芝）**：And AI is very good at removing it. But some friction is useful. We get stuck, so we ask. And asking starts conversations. And sometimes our relationship, sometimes So. contributions. These kind of frictions start collaboration.

**[00:13:43] Yoshitake Kobayashi（东芝）**：The problem is AI can't tell the difference. It removes both, unfortunately. When the friction disappears, the signal also disappears, too.

**[00:13:59] Yoshitake Kobayashi（东芝）**：But the same AI can also bring the signal back. This happens to me. It was stuck on a problem. So I asked our company's AI to find a document from another department. They wrote it to explain something to their own team. But it was reachable. and AI found it. The document solved my problem, and it connected me with the people who wrote it. And a connection from a document that nobody wrote for me, this is a real story.

**[00:14:41] Yoshitake Kobayashi（东芝）**：So let's look at the two stories side by side. The map template, I shared it. It grew in other places, and I found out later.

**[00:14:53] Yoshitake Kobayashi（东芝）**：The department document, they wrote it for themselves. It helps someone, and they found out later. In both stories, we found things by chance. In the first one, the knowledge went out and didn't come back. In the second one, knowledge that nobody planned to share started a connection. So chance opens the door, but we cannot rely on chance to find each other. If we leave knowledge on purpose, easy to read, and easy to find, the doors open wider and more often. So.

**[00:15:38] Yoshitake Kobayashi（东芝）**：Chance is not a strategy.

**[00:15:41] Yoshitake Kobayashi（东芝）**：We need a strategy. So from here, I will talk about what I have started to build. Some of it is already part of my work. Some of it is next step. Think about AI in two places. AI at the front is with each of us. In our editor, in our chat, it helps us a lot. But it also makes folks very easy. The AI at the back end is behind the shared source.

**[00:16:18] Yoshitake Kobayashi（东芝）**：It reads across teams and repositories. Air at the front makes each of us faster. There at the back end connectors.

**[00:16:31] Yoshitake Kobayashi（东芝）**：So that top row is already happens today, you ask, and there I find. So this is possible search. And it is already useful, like in my story. The bottom row is what I have started working towards.

**[00:16:52] Yoshitake Kobayashi（东芝）**：Back end noticed things by itself. It find the fork that moved away from the original. It summarized the changes and tried to explain why. And it makes a draft to bring the challenges back. So the original team can review it. This is a move from passive search to active connections.

**[00:17:21] Yoshitake Kobayashi（东芝）**：In AI agents, the harness is everything around the model, its tools, its context, and its rules. I'm starting to build a harness for the whole company that default setting that every AI in the company uses. Let me show four of them. First, connect to knowledge. We decide what AI can read. We need to protect real secrets strictly, something like our private informations. But think about the know-how people build. It is internal, but it can be shared. Thank you very much.

**[00:18:04] Yoshitake Kobayashi（东芝）**：It should be open inside the company by default. Second, reads first. Before AI makes something new, it looks for what already exists. Third, a path back to the source. When something move away, the way back is ready. Fourth, the truss signals. So who reviewed it? Where did it come from? Is this still valid?

**[00:18:36] Yoshitake Kobayashi（东芝）**：So many teams already shared instructions for AI. It is not new. We are still missing, is a third one. The way back.

**[00:18:51] Yoshitake Kobayashi（东芝）**：That is center of what I would like to build. The harness does not replace culture, it sets the default so culture can work.

**[00:19:06] Yoshitake Kobayashi（东芝）**：So let's go back to the map. This is the same picture as before. This time, the harness finds the work and summarizes the changes and makes a draft, brings them back. So remember, this is three words. No motive, no time, no way to explain. So two of them were costs. And... This is exactly what the harness takes care of. It does preparations. It helps with explanations. So changes, it's a chance, helped us once only. The harness can help every time. So people can act on the motive they already have.

**[00:19:51] Yoshitake Kobayashi（东芝）**：And this time, the source of knowledge keeps growing.

**[00:19:56] Yoshitake Kobayashi（东芝）**：And harness itself is a part of source. So it can be also using InnerSource way. So if you share this harness, it's grow. This is a kind of source of knowledge too.

**[00:20:13] Yoshitake Kobayashi（东芝）**：A harness can save the time. It can help explain a change, change, no sorry. It can help explain a change. But there is one thing I can't give, the motive. The motive belongs to people. Source used to mean code.

**[00:20:33] Yoshitake Kobayashi（东芝）**：Now, it also means knowledge.

**[00:20:37] Yoshitake Kobayashi（东芝）**：And knowledge connects people. Look at this picture. There is a people in both sides. and the source of knowledge. is in the middle. AI is on top, AI speed up, our intent to connect.

**[00:20:52] Yoshitake Kobayashi（东芝）**：But the intent is ours. So AI can make the way back short, but we need to decide if we take it. So here is the small steps. You should do that.

**[00:21:07] Yoshitake Kobayashi（东芝）**：And recently, Have you been talking only to AI at work? Be honest, I was. So I set up my own harnesses. It records just for me who I worked with and what we worked on. AI makes our work faster, and AI agents are starting to work with each other, too. So this is exciting. But I don't want to forget one thing. The value of people working openly together, connecting, and create value that no one can create alone. So here is my interest.

**[00:21:47] Yoshitake Kobayashi（东芝）**：Here is my request. Not only with AI, let AI bring us together, too. So. ThinkOpen is a starting point of everything I do. So open what you write, open yourself to people. Every time I did, I met people and I also get new staffs. So this is a very good thing. This is what I mean by ThinkOpen. Thank you very much for listening.
