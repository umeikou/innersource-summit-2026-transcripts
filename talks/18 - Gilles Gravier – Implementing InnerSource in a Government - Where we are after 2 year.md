# 18 · Gilles Gravier – Implementing InnerSource in a Government - Where we are after 2 years

**全片位置**：06:42:10–07:00:08（全片时间轴）　|　**本段时长**：00:17:58　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Gilles Gravier | 316 | 15.2 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:05] Gilles Gravier**：So, hello everybody. Just as a quick introduction, I'm Gilles Gravier, as was presented. I'm an open source strategy consultant and I work for my main client, which is the Geneva Canton IT. Strangely enough, in Geneva, we have a Geneva Canton and a Geneva City, so both of them have different githubs on the outside. I work with the Canton. And I'm going to talk about what it takes to implement InnerSource in the government, or actually what it takes to try to implement InnerSource in a government. This is actually an update after two years, if you remember my presentation on InnerSource Commons 2024.

**[00:00:49] Gilles Gravier**：Well, nothing much has changed. In fact, even though things have moved forward, and we'll go a little bit into the detail, but here I'd like to give you a bit of a story. When Albert Einstein retired and decided to go spend the last days of his life, some journalist asked him, you know, where do you want to go? And he said, I want to go to Switzerland. Why is that? He says, because over there. for the reminder of my life, Switzerland, everything takes 10 times longer to happen. And this is the case in Geneva as well. Geneva being part of Switzerland, he went to Zurich, but Geneva doesn't escape the rule.

**[00:01:31] Gilles Gravier**：So we'll talk about InnerSource in Geneva.

**[00:01:37] Gilles Gravier**：So first of all, this is a bit of a synopsis of what we're gonna be talking during this session. It's hard working with the government. There's a lot of red tape. People are not necessarily ready to change.

**[00:01:52] Gilles Gravier**：But worse than that, on top of the people in the organization, you have politics.

**[00:01:59] Gilles Gravier**：And these politics tend to frighten everybody. So, between you, who says this is what should be done, and the politics, who says, yep, that works, you have people who are afraid of talking to the politics. And that slows everything down. So, you have to do a lot of persuasion, a lot of explaining, a lot of demonstrating that elsewhere it works. Hence, InnerSource Commons is an amazing organization for that, because there's a lot of experience shared. And it makes it easy to actually show to the rest of the world, in particular your clients or your employer, that it can work.

**[00:02:40] Gilles Gravier**：So we've been trying for the last two years to set up an InnerSource program office. in the Geneva Canton, and so I'm going to talk about this process and what's been going on for the last couple of years.

**[00:03:00] Gilles Gravier**：So this is going to be a short presentation, not because it's just a couple of years, but because I want to fit in the 20 minutes allocated. So, first of all, we actually decided that at the state of Geneva, InnerSource would be driven by the open source program office. First of all, because it's way too complex to create two entities, creating one is already a bit of a hassle. So, we decided that we need to force B. roughly the implementation of open source methodologies, best practices, and so on inside the corporate firewall. It could be driven by the open source program office. Unfortunately, we can't create an actual horoscope.

**[00:03:44] Gilles Gravier**：because what happens there is that when you create an office of something some politic decides that why do you need an office is that a different entity a different organization blah blah. So to avoid this mess we decided to create an open source program not an office a program and inside Geneva State administration. Programs are very complex things that are driven using methodologies and tools and require things like program managers and require attachment to a parent, a branch or organization inside our own organization. than they require.

**[00:04:27] Gilles Gravier**：specific type of people. You have to have somebody who mandates the program. You have to be somebody who is the sponsor of the program. You can't just have an hospital that has a head of open source or a chief open source program, chief open source officer. No, you You have to have a whole...

**[00:04:50] Gilles Gravier**：collection of people. And that's before you even get the stakeholders in legal risk, finance, HR, development, communication, et cetera. So it's a bit of a mess. It's a bit complicated. But we decided to go this way because, in a way, that fit the model. of the organization. And that's something that's really important. Wherever you are, whatever organization you are, however messed up it is,

**[00:05:22] Gilles Gravier**：you will need to find a model that works. If you can't call it an ISPO or an OSPO, you create it, you call it something else. And it could be your open source expert team, it could be your... your open source office or it could be your open source program office, whatever, find the way that works for your organization and then be ready to implement it using the processes of your organization. So we decided to create an open source program office and to have that also drive InnerSource. So because we have that, we are reasonably well covered

**[00:06:04] Gilles Gravier**：for being able to drive open source and InnerSource in the organization. Of course, and let me take a step back, of course, we've been doing open source for the last 20 years, and we've been doing InnerSource, and I put quotes there because we'll talk about that later, but we've been doing in a source also for. at least a good 10 years but we wanted to do it in a proper way. It took over six months, six months to identify a program manager and we actually found somebody who has two programs that they're managing. So they're not fully invested in this but at least administratively we're covered to have this.

**[00:06:48] Gilles Gravier**：and they have been identified since mid-September. We are mid-November. We have yet to have an actual meeting with them to identify the big programs of our open source program office and inter-source program office. So as you can see, when you're working in an administration, especially a Swiss one where everything takes 10 times longer to happen, be ready to wait. It can take. lot of time. You have to be patient and while you're patient you have to keep doing your business. So we've been doing InnerSource, we've been doing open source, quite a bit of it without a program and and that creates a lot of

**[00:07:26] Gilles Gravier**：hesitations because since we don't have an actual program office it's very hard to be coherent in what you try to do, because every team thinks they're doing it the right way and has different rules. And then somebody comes up with an idea, implements it without asking people who actually know better. And then you realize that you have something that's a bit strange. We'll talk about that in the next slide.

**[00:07:53] Gilles Gravier**：So, InnerSource. So what we do.

**[00:07:58] Gilles Gravier**：is trying first we try to define what InnerSource was that is still work in progress to be honest initially to just give you an idea of how crazy this can be so we have basically we use GitLab internally we have GitHub externally for open source we have a GitLab internally and People decided that code that is put on GitLab internally, even though it's visible by everybody internally, again, everything on GitHub is internal, pure internal. So whatever I say about GitHub means internal.

**[00:08:41] Gilles Gravier**：So everything that is put on GitHub can be accessed by anybody and leveraged by anybody. But somebody had an amazing idea, and they said, why don't we put a flag for projects on GitLab that are in InnerSource?

**[00:08:58] Gilles Gravier**：And so it took about a month of meetings to actually explain to our team and developers that if it's accessible internally and people actually reuse it. There it is, it's InnerSource. It doesn't need a flag to be made InnerSource. It's internal, it's accessible, you can use it. Documentation is reasonably OK, so that you can use it. But if it's not, you can always ask the people who wrote the code to help you. And then you use it. And of course, if you find bugs, you do merge requests and things like that on GitLab. But it took some time to actually convince and to make people understand that you don't have to flag code that is in InnerSource.

**[00:09:37] Gilles Gravier**：As long as it's accessible and usable, there you go. And if people use it. then you've satisfied the main InnerSource objective, which is people reuse your code.

**[00:09:48] Gilles Gravier**：So we had that bit of an internal

**[00:09:56] Gilles Gravier**：misconception to handle about what is in InnerSource and what is not in InnerSource. Basically, if it's inside, if it's on GitLab, it's in source. The first big realization that we did was implement a portal. Now, it's been two years that I've been working with them on open source and in InnerSource. The portal is up since last month, two years. We're using an open source portal. You have a screenshot of what it is. We have quite a bit of code now on it.

**[00:10:25] Gilles Gravier**：It's pretty good. Backstage works well.

**[00:10:30] Gilles Gravier**：And it works nicely. It searches on GitLab.

**[00:10:35] Gilles Gravier**：repositories, people can find them, search for them. So it's quite interesting. We've had some discussions whether or not we should use AI to allow searching rather than searching by keywords. We're not there yet, but it's, you know, things are working progressively in that direction. So I can say that this is a first real victory. apart from the fact that we now have a good definition of air source. But it's a reasonable – it's a reasonable success that we have a developer portal. And then by the way, you can see it's in French because Geneva is a French-speaking canton. The second thing that is actually really in InnerSource, and it works well, is we have

**[00:11:16] Gilles Gravier**：a full CIACD process that includes all kinds of stuff before publishing code and making it ready to use. Things like it doesn't have secrets or it's generic enough that it can be reused by somebody else rather than being specific to a code. Thank you.

**[00:11:34] Gilles Gravier**：But, so this is, you know, it's moving forward, it's moving forward very slowly. Now, we have a link to open source by the fact that our open source publishing leverages our InnerSource tools. What does this mean? That means that once we have code on our GitLab, we need to make two copies of the code. One copy, which is for internal use, it can have configuration files and logs of debug and things like that, which might include some private information. And we have a version that is made completely generic. And that version is going to be used to create the specific internal version, but also to be synced with our external GitHub.

**[00:12:20] Gilles Gravier**：So that means that once we have developed code internally, we can synchronize it to GitHub and make it open source and allow people to use it, to fork it, to make pull requests. For example, today we have the Canton of Bern who is using one of our tools that is used part of our tax declaration. And they're working on, it's not there yet, they're working on implementing an actual connector for a different antivirus than the one we use. We developed our tool because we have a specific antivirus that we use so that when people upload documents in their tax declaration, they get checked.

**[00:13:02] Gilles Gravier**：They use a different antiviruses which uses a different API. Okay, so.

**[00:13:08] Gilles Gravier**：Initially, they asked us, can we use your code? Can you make it available to us? And somebody started saying, yes, we will. Let's write a contract so that we can actually share the code. And I came up and said, wait, wait, wait. Why do we need a contract? Let's just make that code open source so that not only Bern can use it, but other cantons in Switzerland can. So it looks unconvincing, but we actually did that. It's open source. If you look it up, it's called GE like Geneva slash televerse, which means upload, French word for upload, GE dash televerse, and there's a front and a back end. So you can find it on GitHub and on our GitHub. If you want the address, just search for GitHub,

**[00:13:50] Gilles Gravier**：Etat de Genève, state of Geneva. So it's uploaded, Bern has made a fork of it, and they're working on implementing their API and they'll make a pull request, which should happen next week or the week after, or something like that. But it's working well. And so I'd say this is quite an interesting success of our InnerSource and open source story. We also have another tool that was developed internally that's been put on GitHub that has, I don't know. I think 28,000. uploads of the Docker file. So it works well, people are using the stuff, but we still have a lot of hesitation as to can we do it, should we do it, why are we doing all of this?

**[00:14:35] Gilles Gravier**：So our next steps around InnerSource, what do we do? First of all, we have to keep InnerSource moving. So we run regular meetings so that people who have questions, because believe me, people still do have a lot of questions about what they can do, what is actually InnerSource. And we still have to explain what is InnerSource actually last Monday, so two days ago, what are we, Thursday. four days ago. I actually had to, again, explain to somebody that if it's on GitLab, it's inter-source. You don't need to ask if it's inter-sourced or not. You find it on GitHub, you think you can use it, go ahead and use it. It makes sense. And if you find bugs, or if you want to propose enhancements,

**[00:15:20] Gilles Gravier**：go ahead, make merge requests. It's all inter-source. Takes time, not everybody understands that yet. The inter-source to open-source model is currently being refined. As I said, it works, but we're adding to the model a lot of processes to avoid secrets like the usernames, passwords, machine names, etc. from being published outside. because everybody's afraid of that, because people realize that if it's on GitHub and you actually find a secret and somebody decides to update the code, you can still review previous versions and you'll find the secret. So people are saying, oh, wait. So because it's like that, instead

**[00:16:04] Gilles Gravier**：of doing uploads of newer versions, we'll just delete everything and upload a complete new version and not keep a log. or a history of previous versions, which is like, nah, you don't want to do that. So we're developing tools. We're trying to make that work. And also we're doing a lot of evangelization. We have an internal mailing list that everybody can Contribute articles to in terms of what they've posted internally externally or general open source or InnerSource news So we have that published regularly so people think about InnerSource think about reusing code We don't even have people publish metrics about how much time they gained. One of my developers, developers in my team,

**[00:16:46] Gilles Gravier**：actually explained that they gained four full development days by reusing code and just adapting it to what they needed compared to rewriting from scratch, where they were looking at rewriting. So we have metrics that we're sharing. We're trying to make people aware of this so that people think. about reusing code. It's not easy. It takes time. Most younger developers actually are in sync with that. They know about InnerSource. They know about open source. They're happy to share their code.

**[00:17:19] Gilles Gravier**：But the rear guard, the old people, the guys with gray hair like myself, or gray beard, take a lot of time to get used to these new models. So we're progressively getting there, but it takes a lot, lot longer than what we had planned initially. So there you go.
