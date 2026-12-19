# 31 · Dave Nielsen – Introduction to Company Brain

**全片位置**：11:30:05–11:51:33（全片时间轴）　|　**本段时长**：00:21:28　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Dave Nielsen | 375 | 18.2 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:05] Dave Nielsen**：and I ran an organization, it was a nonprofit, very, very small organization called Cloud Camp, and we helped organize unconferences about cloud computing when cloud computing was very new around the world. And I personally traveled to 175 of these myself, and then I helped a total of about 375 of these unconferences around the world. And so doing that, there's a lot of conversations and a lot of that content was shared with others. We enjoyed it, we learned a lot, and then we left. And then that information kind of just went into the ether and we carried it with us to other conversations.

**[00:00:48] Dave Nielsen**：And I've always felt like that was. a great opportunity missed to, you know, capture that information and do something with it. So that's something that I've always wanted to work on. And so in my various developer relations efforts, I have worked on that in various ways and tried different things. And one of the things I tried recently is I ran an unconference for the California Community college system. And they were interested in finding out what the California Community College teachers were thinking about AI, because this was about a year and a half ago. And so we ran an on-conference and we actually recorded the discussions. We had about 20 different sessions on topics,

**[00:01:32] Dave Nielsen**：everything from what tools to use, how do I prevent students from cheating, how do we make it equitable. a wide range of topics. We recorded these, we took notes on paper, we took notes on Google Docs, we collected all this and we put it into a large document. We transcribed the audio into text and put it into a very large document. And then you could upload that to an LLM and ask questions and find out what people thought, find out what tools they were using, find out how to make it equitable. It was a really... really interesting and exciting experience. And so that is one of the reasons why I've been

**[00:02:11] Dave Nielsen**：gravitating towards this Company Brain idea. So, you know, what is a Company Brain? Well, in a nutshell, it's a system that pulls knowledge from a variety of sources, like Slack and email, and then it structures it. And that's the trick. How do you get all this? unstructured data to get structured and then then how do you keep it current that's it's a real trick it's and this by no means they solve problem uh and then you want to make this available to for example agents in a way that you can trust that the information that they are using is accurate so you then you can trust the agents because you really can't trust agents if you can't trust the information that they're acting on.

**[00:02:55] Dave Nielsen**：So this idea of a Company Brain, specifically this term was a fairly recent term, but the idea has been around for a while.

**[00:03:06] Dave Nielsen**：And so, you know, why do we call it a brain? Well, so when you have all these facts floating around in conversations and you can extract them, you know, you're trying to... keep those facts and you can use those facts to make decisions and you can share expertise and find out the history of something and that's a lot of what we do when we remember our brain. We also can relate to different people that we are having conversations with and projects you can store this information in a knowledge graph if you'd like or in a graph database and that helps Great. and retain these relationships to customers and systems and all sorts of things. So you're able to connect the pieces of information.

**[00:03:45] Dave Nielsen**：And then you can then use this information to apply it to new situations that have similarities. And so you can actually learn from the past and then use that information to move forward and learn from. So Where does this all come from? How do we make these connections? Well, there's a lot of different terms and ways in which folks have been trying to accomplish this in the past.

**[00:04:14] Dave Nielsen**：For example, three or four years ago, the idea of RAG, I think this actually came out about six years ago, but it became really popular about four years ago. Retrieval augmented generation, where you grab the unstructured text, you chunk it into pieces. You then put it into a vector database, into a multidimensional array. And then that information could then be used to find similar information. And you could actually ask a question, which would then be put into an array, sent to the vector database, retrieve similar data. You then send the question and the data to the

**[00:04:53] Dave Nielsen**：LLM and it would then use that data to answer your question and that was very impactful but it had some serious problems especially around hallucinations which have probably all heard about and then so that was a gap but it was still very useful very useful for finding information getting general answers as long as you didn't rely on it you know too much and then Then the idea of a second brain came up and this was really a knowledge system used to go beyond, just rag and create a copy of the information that you might be using to kind of keep track of what you might've missed

**[00:05:38] Dave Nielsen**：or kind of take that whole concept forward. And then. Andrej Karpathy came up with this concept called an LLM Wiki.

**[00:05:47] Dave Nielsen**：And really what it was, it's a different take on the concept where if you were to ask a question, and AI gives you an answer, maybe that's useful to store, too. And so you could basically have a store all of the information that you found out in this LLM Wiki, and then you can. Use that as yInnerSource for future questions. So it's a great way to kind of capture the knowledge you've learned, but can't remember everything. And then we have this Company Brain concept, which was popularized by Tom Bloomfield of this past summer at Y Combinator. The term comes from long before that, but really

**[00:06:31] Dave Nielsen**：That was captured, that term was coined because he saw, and Y Combinator saw that there was this whole opportunity to capture all of this unstructured information that's in Slack channels primarily, but it could be anything, email, it could be text messages, any form of communication that's not being captured in the past because we just didn't have the tooling. But... the information in it is very valuable. So if you can figure out how to capture and extract the information and then use that information, you can take advantage of that in a way that never has been done before. So, and then I like this idea of a community brain, which is similar concepts,

**[00:07:12] Dave Nielsen**：but instead of using Slack or something, you could use whatever. community tools you're using. It could be at a conference collecting content. It could be some of the same tools, or it could be, you know, public channels as well. So that's an idea that I'm excited about. And who needs this? Well, really anywhere where you have knowledge sprawl, you know, especially in chats and docs, it can be even structured systems like CRM, but you're typically not accessing that information along with others. And you can, you know, phone calls, tickets, transcript, transcriptions of videos, all this kind of stuff, pull this together and then you can save that information that...

**[00:07:56] Dave Nielsen**：maybe somebody said before and only they really remember and now they're not there or they're not in the company more or they've moved on to a different role and that information has gone with them. Well, you can now keep that information or at least find it even if you're still at the company or you remember the conversation happened but you can't remember where you can find it. So. It's also very useful in finding out where, when information changes,

**[00:08:26] Dave Nielsen**：so conversations can happen over time, the same conversation, but something might change. Maybe a preference changes, tools change, people in the meeting change, conversations. about what to do next, change, and all this can be captured and tracked much easier through a company brain. And then using AI, you can then use that information to get answers that really were not possible in the past. Okay, so what's an example? So I've run some Company Brain hackathons, and this is one example. There are many.

**[00:09:04] Dave Nielsen**：But this is a demo app that was actually the winner of the last Company Brain hackathon I ran.

**[00:09:14] Dave Nielsen**：And what the purpose of this one was, is they were trying to track tools. Like what, when you're managing your project or a large project and you're trying to understand what tools are being used.

**[00:09:28] Dave Nielsen**：Can you use the conversations and the code and anything else in the messaging, the product requirements, all of that to track over time what is the tool we're using now and maybe what happened in the past? Because what you don't want to do is recommend, hey, this is the tool that we're using as a team, especially a large distributed team. when the teams moved on to another tool. And so that was one way that they demonstrated value by keeping track of what's the latest that we're using. And then it can track other decisions that were made as well. So it's keeping track of the most recent conversations and decisions and facts about in that team.

**[00:10:13] Dave Nielsen**：Pretty interesting. Another example, which. I think most of us are familiar with now is using while you're having a conversation using your AI coding agent with your code, there is memory that happened that there's conversations you have with the agent that has very useful information. And so. what you could do is you could just rely on the agent. The agent itself has its own memory and it's purposely using that memory to provide additional context as you go on,

**[00:10:55] Dave Nielsen**：but it's just specifically for that project and so that information doesn't get shared across other projects. Sometimes that information is only remembered for the duration of that coding session. So you may wanna remember it for future coding sessions. You may wanna remember it across multiple projects. You may wanna remember that information across multiple teams. And so you can use a Company Brain to store that information. Now, the way that works is fairly interesting. It can actually be done. automatically. And the way that would be done is you would find a tool or a service that provides

**[00:11:39] Dave Nielsen**：a plug-in for your coding agent, whether it be, you know, Cloud Code or Codex or whoever. That plug-in then tells the coding agent to do two things. Number one, When instructions have been given to the coding agent, it tells the coding agent, hey, use AI, use the LLM to identify what's important in these instructions and then send them to the Company Brain.

**[00:12:11] Dave Nielsen**：So it's going to store what it thinks is, what the AI thinks is important. It's going to make an LLM call and then save that information to the Company Brain

**[00:12:20] Dave Nielsen**：Then it's going to also ask, hey, given the information in this prompt, what information in the Company Brain is relevant to send to the LLM when I make my request? So it's a second call, but this time it goes to the Company Brain and it doesn't require an LLM call. And then the third time. It's actually going to make the call with the prompt and the additional information that you shared so that the additional context can help fill in the gaps that perhaps you didn't include in your prompt. And this can reduce tokens, it can reduce coding time. It is certainly not proven yet as a.

**[00:13:05] Dave Nielsen**：you know, for everyone, but this is a good example of where people are using it today. And then, obviously, you get back to response from the LLM and that updates your code. So, this is Coding Agents, definitely a way to use a Company Brain concept.

**[00:13:23] Dave Nielsen**：Onboarding apps, this is, I think, very useful for anybody joining a company. joining a team, joining a community, and you have tons of questions, and you're gonna ask somebody, like, hey, which tool are we using, or what channel, or what times are we meeting, all these kind of things that change often, especially. And so, you can just have your team use this tool to ask the questions with the specific purpose of saving what the most recent. fact is. And then if the answer doesn't come back right away, it can go into a queue where

**[00:14:02] Dave Nielsen**：the assigned expert or a community member can respond and provide that fact. And now that fact is now useful for everybody. So this is in lieu of perhaps having a Google Doc that you're constantly having to update. And this becomes like a self updating tool.

**[00:14:22] Dave Nielsen**：Okay, so here's an interesting one that I don't think people think about much when they're thinking about a Company Brain, but I ran into this example also at a hackathon.

**[00:14:37] Dave Nielsen**：And this team was building a smart camera. and security camera. What that means is they intercept the bits coming from the camera to the display. And they use AI to perform object recognition. And they also know, of course, where that camera is pointed. And so they collect information about that view. Like, where is that camera? What is it? supposed to see? Is there a schedule of when people are coming and going? Perhaps it's like a convenience store and the camera's pointing straight out the door and it sees the bus stop and it sees, you know, whether it's raining, it sees when, what time of day people are getting off a bus, we see a crowd of people coming by, it sees cars pull into

**[00:15:22] Dave Nielsen**：the driveway. It can have all that historical knowledge in a document. And then As it sees the information, it can pull that knowledge out of that Company Brain and then show to the security person, here's what I see and here's the context about, why is there a bunch of people getting off of the bus right now? Okay, it's three o'clock, it's getting on the bus. It's three o' clock, people get on their school bus. So... you're actually using the images as your context and then using the identification of those images as the context to send to the Company Brain to pull out the appropriate knowledge.

**[00:16:07] Dave Nielsen**：So there's just a lot of different use cases. Here's another one, one of my favorites. This is one that is fairly expensive to do right now, so you probably won't see it a lot, but I think we will see a lot of this in the future. And this is personalization for all of your customers. So if you're a SaaS company, let's say, and you have a million customers, you might wanna have a million Company Brains.

**[00:16:33] Dave Nielsen**：You know, maybe we call these customer brains. And, you know.

**[00:16:39] Dave Nielsen**：The the reason why I think this is extremely useful is that it's such a better way to store information about your user's preferences. So for example the way that we've stored information about our users in the past is like we give them a form to fill out says you know what's your Favorite, I don't know You know, what's your job title? Or, you know, what company do you work for? You know, that kind of thing. Or maybe it's more along the lines of, you know, what's your favorite drink? Or favorite, you know, do you have pets? Whatever the information is, usually we've given them in the past a text box

**[00:17:22] Dave Nielsen**：to put that, to answer that information. And so when it changes, you overwrite and basically lose the past information. And I think this is a really good example of where

**[00:17:37] Dave Nielsen**：deleting information is not always the best way to go.

**[00:17:42] Dave Nielsen**：And storing the context of that information can be very helpful as well. And specifically, what I'm referring to is if you

**[00:17:52] Dave Nielsen**：delete that information, you lose that context, forget is actually a better way to go, strangely enough. And what do I mean by that? Well, first of all, think about our own brains. Like in your own brain, I'll bet you cannot purposely delete information, right? In fact, if you tried to delete information purposely in your own brain, I bet you'd remember it more, you know? And so it's actually very useful to forget sometimes because that information is not relevant now, but. it might be relevant in the future. And so what a Company Brain can do for your customers,

**[00:18:37] Dave Nielsen**：so a customer brain, is it can identify the new information and then know that that's the new information, but it can remember the past information. It can remember that in a, basically in a knowledge graph or a graph-like database where it keeps all the other information, but it knows what's more recent. And then if somebody says, for example, and this is kind of a lame example, but let's say somebody says, my favorite drink is coffee. I'm a coffee drinker.

**[00:19:10] Dave Nielsen**：Then that may be time of day related, or maybe I stopped drinking coffee one day. I no longer feel like drinking coffee. So I say my favorite drink is tea or soda or water. But that might just be short-term. And so the Company Brain is able to remember much, much more detail and historical information. All right, I'm running out of time here. So I just need to share with you that this is a process that's been going on for a long time.

**[00:19:41] Dave Nielsen**：We start off with SQL databases. We needed to store data differently. And so we had no SQL databases and eventually unstructured database systems. And now we have this company brand. So it's an evolution.

**[00:19:55] Dave Nielsen**：We need all of these systems for various reasons. But I think it's going to be very valuable to connect them because. Our traditional systems are more consistent, but they're not as fresh. And so getting access to this fresh information, I think is gonna be very useful. There's a ton of companies doing this. I think right now there's probably hundreds of startups involved in this. Maybe we'll even hit two, three, four, 500 at some point. It's a massive space and everyone, it's not that hard to get started. So lots of companies get started, but it's hard to do well. We've seen this happen in the past. We've seen like in the NoSQL space, we've seen this same thing occur.

**[00:20:34] Dave Nielsen**：We had at least 200 NoSQL companies.

**[00:20:39] Dave Nielsen**：And so this is the area where I think there's lots of innovation happening right now. And I think... Everyone is gonna want a brain of some sort for their company, their organization, their team, their individual projects, their customers, their cameras. You're gonna wanna pay attention to this. There's a lot of opportunity to be innovative. And so here's a screen I created to help you understand what you need to do to get started.
