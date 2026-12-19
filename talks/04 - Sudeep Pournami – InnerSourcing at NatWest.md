# 04 · Sudeep Pournami – InnerSourcing at NatWest

**全片位置**：01:09:20–01:23:00（全片时间轴）　|　**本段时长**：00:13:41　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Sudeep Pournami | 221 | 11.6 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:06] Sudeep Pournami**：Right, so we are turning possibilities into progress, as you see there. We are a huge organization in terms of our size. We are having retail, private, and commercial institutional banking operations. As you noted in within the video as well, we have a pool of really talented people in our organization who all need to work together. to be building solutions which can help our customers. That is the, let's say, backdrop of this conversation. I am an architect who is trying to codify architecture so that the way in which these solutions are built

**[00:00:50] Sudeep Pournami**：are effective, fluid, and less time-consuming as possible. That's what we're calling architecture as code. I'll let you read through the slides quickly as well, but the key thing here is to have architecture as code done effectively. We need to be looking at four pillars, we feel. We need to be lookin' at having good references of architecture. We need to have a good vehicle. to codify and self-serve architecture. And I'll go into a quick example of how we do that in a bit. We need to have a good way of testing out new tech and new architecture, that's what we call incubation.

**[00:01:34] Sudeep Pournami**：And we need to be able to sort of govern and police the use of tech in an effective non-intrusive way as well, that's what we're calling governance.

**[00:01:45] Sudeep Pournami**：With all of that, we should be able to achieve architecture excellence. That's our thinking, and you should listen to our architecture fellow, Srividya Gopalan, who's also my boss, who talks quite eloquently about it. You can find the article that's on the screen in the Economic Times as well. But just to bring this concept of architecture score to life a bit more, what we are truly trying to do here is to allow for builders in the organization, say a senior engineer who is trying to propose a new solution, to be able to do that without being delayed. Why am I talking about delay here?

**[00:02:27] Sudeep Pournami**：In large organizations, when you have an idea that you need to productionize. Mostly what happens is you pull together something like a design artifact, a high-level solution design diagram or something of that nature. You syndicate that. You go through in some cases particular review authorities, design authorities, arrive at opinions, feedback, cycle through them. A very helpful process. to improve your design, perfect your design, but unfortunately quite time consuming as well. And depending on the amount of access that you have to people,

**[00:03:10] Sudeep Pournami**：that will define the amount of time that you take for it. This becomes a blocker at times.

**[00:03:16] Sudeep Pournami**：What we are trying to do in architecture as code is to provide a plethora of tools. which allow your builders, your engineers,

**[00:03:29] Sudeep Pournami**：to build and deploy governed, proven solutions. To do that, we need to have architecture move left. In the product development life cycle, in the software development life cycle, We need architecture to be on the fingertips of the engineer. So to give an example, what if NatWest recommends Python flask-based third-three tier applications, and also where required Java, Spring Boot, and Spring-based applications. But... If one of my engineers is building using Golang,

**[00:04:14] Sudeep Pournami**：they need to be aware that the precedence and the patterns are against what they're doing there. But equally, they need to be supported to say, if you think there's a genuine need to do Golang, here you go. This is how you create an ADR. Our target state is one where. These information will be available directly from your IDE. So while you are coding in Golan, your AI-assisted IDE, be it Kiro, be it any other, would essentially prompt you that here are the patterns which you could use for the context that you're trying to build. If you really want Golang, here is how you create a new ADR and here is how you

**[00:04:56] Sudeep Pournami**：create a new architecture to set a record. That's the target state that we're trying to get to. So now that is the context of architecture as code. Just wanted to give everyone the view of that. Now if you think about it, this will only succeed if you get really good buy-in from the community. This will only succeed if the community sees this as their own solution. And this will only succeed if, the features that we are building to support it are genuinely needed by the builders. Put those two requirements together. One, buy in from the community. Two, genuine inner sourcing features.

**[00:05:41] Sudeep Pournami**：where the reason why we looked at inner sourcing as a method to deliver architecture as code. And I think that point is very important. If you look at larger organizations, and this is my opinion, there is, in some cases, a method whereby a particular project or an activity that's progressing is labeled inner sourcing. And that's more of... a decision taken by the delivery team to say, I'm building something, you could use it, you could improve it, you could let me know what to change and I will change. I genuinely don't believe that's Inner Sourcing. That's just a labeling of Inner Sourcing. We don't want that to be the case in our case in NatWest.

**[00:06:24] Sudeep Pournami**：So we generally have a need for Inner Sourcing. So to do... architecture as code and in a source manner. What we essentially did is we put together a construct, a platform, and a framework for architecture as code. There's an internal naming for it, but essentially what we did is we designed our architecture as code system to be genuinely in a source enabled. What I mean by that is we created a very decoupled, pluggable architecture, a three-tier web API-based architecture was put together.

**[00:07:06] Sudeep Pournami**：But more importantly, we became the first in a source contributor rather than the the owner of the system. We tried out a couple of agents which we wanted to build. We started off with a foundational technology catalog kind of a feature where I could map all solutions in the bank into a single view. And that view would be visible from either a UI or an API or from the IDE. to what I was mentioning earlier. So we became the first contributor, but we utilized that framework

**[00:07:48] Sudeep Pournami**：and we advertise that framework to a lot of opportunities. What am I talking about in terms of opportunities here? This, to give you an example, we took the framework of architecture as code building to an internal

**[00:08:04] Sudeep Pournami**：architecture training cohort that we had, an enterprise architecture training cohort, Thinktogaph in that regard.

**[00:08:14] Sudeep Pournami**：And we knew that that program needed very valuable capstone projects to be given to their candidates who are going through training. We asked the question, why would you not use? a framework of this nature, a platform of this nature, so that they could build features on architecture as code platform as a part of their program, as a part of they're learning rhythm. That was accepted very well. In fact, the design authoring solution that I talked about earlier, right? The one where... an engineer can define what you want to build and basis of which the system would create a design artifact for you.

**[00:08:59] Sudeep Pournami**：And then that would refer back to your architectural patterns, foundation technology, all of that, and be available on your IDE to tell you go, go Lang or go Python, that was indeed built. using this particular Epic AppStorm project. So that became two agents that we are productionizing next week, actually, and that came through from the enterprise learning cohort. On similar lines, what we also did is we have a really good appetite to be bringing in AI enabled new talent into the organization.

**[00:09:43] Sudeep Pournami**：So our intern programs, our graduate programs are booming now. And their quality is next world, if you ask me. I think a completely AI native workforce, able to think outside of the box,

**[00:10:01] Sudeep Pournami**：not slowed down by... precedences that I have or my generation has been very invigorating and it's been quite refreshing to see. But our intern program also needed quite important problem statements. And we wish we were very, very keen that the problem statements are not like look at this. project, look at this area, do a bit of a confluence page building on that. No, we didn't want that to be the case. We wanted it to be actual hands-on. So we gave the same framework, the same platform to 100 interns, and we gave them about four weeks to build features.

**[00:10:47] Sudeep Pournami**：For people who have done things of similar nature before would be thinking, that's gonna be a merge request, a merge bottleneck. You're not wrong, yeah. It was quite challenging to look at all the merges which were requested. But even with about 55 percentage merge happening with a lot of effort, we figured out about seven agents. We managed to build seven agents only from the intern. community in only four weeks. And if you look at why I'm doing this, go back to that point. I needed scale. I needed to be able to build these features, the features that people wanted, and I wanted to build that in scale.

**[00:11:30] Sudeep Pournami**：And this was a bit of a light bulb for us to say, ah, this can work. This can work. So now we have a fully established in a sourcing rhythm. we have multiple parallel features being developed. And more importantly, the community has bought in. The community is seeing this as something that is theirs. And I believe genuinely that that's going to be the real value that the system brings in. Where we are, let's say, work in progress is the maintenance, the maintainer council rhythm. We do not want the maintainer group

**[00:12:14] Sudeep Pournami**：to be not representing any areas. So we are going with a maintainer council approach where all technology representative areas in our organization will be having a part to play. Also, we'll have contributors acting as our maintainers who are required as well. So that's something that we're figuring out, to be very honest. Getting that through an organization of our size has been slightly tricky, but we'll get there. We'll get there. So that's this is top tour of architecture as code and how design.

**[00:12:55] Sudeep Pournami**：itself considered in a source, not as an afterthought and how that's giving bearing fruit for us and in terms of the outcome that we're trying to achieve as well. So my only takeaway to call out here is if you're doing in a source, do it for the right reasons. Do it when it's genuinely useful and do it with your design. buying it fully, then you can get quite a lot of benefit out of it.
