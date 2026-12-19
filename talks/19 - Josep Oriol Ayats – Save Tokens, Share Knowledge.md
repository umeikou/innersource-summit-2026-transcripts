# 19 · Josep Oriol Ayats – Save Tokens, Share Knowledge

**全片位置**：07:00:08–07:23:08（全片时间轴）　|　**本段时长**：00:23:00　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Josep Oriol Ayats | 331 | 19.9 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:05] Josep Oriol Ayats**：This presentation that I'm going to share is the result of an investigation that we made, because at the end of the day, the developers, we are using AI-assisted coding for everything.

**[00:00:19] Josep Oriol Ayats**：And I don't know about the rest of the people, but we usually run out of tokens quite easily, like really fast. So... It was, it popped usually like how can we optimize our token budget, our engineering budget for tokens, how can we make it more efficient. So we looked up on the internet, we looked up how the harnesses work and we found out some interesting approaches. And at the end of the day, we did some tests. And it was like, OK, we are doing InnerSource from other projects that we have tax ago.

**[00:01:02] Josep Oriol Ayats**：And we said, OK, everyone at our company can benefit from this investigation. So let's build a tool. So, what the... What we did was a toolkit for any developer at our company that they can download, install, and use, which is obviously open to every team. And the important part by our InnerSource operating model is that they can adapt it to their own needs and contribute back. This tool, what it's doing is measuring, it's contributing to the conversation between the human

**[00:01:45] Josep Oriol Ayats**：and the endpoint LLM. So by those means, our tools, what they do is they interject the conversation at several points, which I'm going to explain, and whatever happens there is measured. And then the tools that are there are being compared against what would be without them. So we are not only providing tools like, oh yeah, I wrote that this prompt makes it better, and you know, it's not enough. We have measured that those tools actually improved. And obviously all the... All those decisions, all those metrics, all those tools

**[00:02:29] Josep Oriol Ayats**：are very well taken care of, like if there were code assertions or whatever those might be.

**[00:02:40] Josep Oriol Ayats**：So the starting point is that every engineer that is working with an AI assistant. And for coding, the sessions usually are long. So the assistant opens files, searches code, runs tests, reads logs. It uses a lot of tokens.

**[00:03:00] Josep Oriol Ayats**：So for some things, we wrote its own instructions.

**[00:03:08] Josep Oriol Ayats**：We let some of the teams. that were testing some different tools, some different prompts, and at the end of the day we measured what worked and what didn't work. So what happened at the end of the day was that there were a lot of problems that were solved again and again for the same application from the same repositories, and that was kind of a gold mine. for making something that was reusable and was keeping the flexibility of using an AI-assisted coding on any repository that we might have.

**[00:03:47] Josep Oriol Ayats**：So let's see what is an assistant, a harness, doing whenever we are interacting when we are coding. So. The important part is that between every turn, and by turn I mean not only when I speak and when the agent speaks back, it's every state that it changes, like a tool execution or something that happens between, it has no memory, so it's stateless. What this means is that at every turn, all the text, all the information for that session is being sent again and again.

**[00:04:30] Josep Oriol Ayats**：So what this means is that at every turn, this conversation keeps getting bigger and bigger. So at the end of the day, it's like in the first turn that you can see here. There is a very short prompt, some instructions, a tool result that can be very big, and then the yellow boxes would be like your question, or answer me this, or try to fix this, please. Remember to say please when you talk to them.

**[00:05:08] Josep Oriol Ayats**：So at the end of the day, It's It's the conversation should be kept small from the beginning and at every step of the conversation, trying to keep it as small as possible, because at every turn, we are paying for that. And that is kind of the big lever that we found out that we could actually apply. But let's see. What are we built on? Because we are paying subscriptions, we are paying by usage, but we have different categories. So first of all, it's the input.

**[00:05:49] Josep Oriol Ayats**：So whenever we send something new to the LLM, to CodeCode, Codex, whatever, Geekopilot, we pay. some specific price, okay, that's it. Then whenever the conversation keeps going, a cache is being built. This cache, the storage, is paid a little bit more than new tags. So writing in the cache, it's more expensive usually. But the trick here, reading from that cache, that has been previously stored, this is the sweet spot,

**[00:06:30] Josep Oriol Ayats**：because then we pay only for a tenth of the whole price. So, whatever we do, that cash is the target. Like, well, how can we get to everything being there? By the way, a cash, can be interpreted as well as our context that we are using. So this is controlled by the inference providers, like Anthropic, OpenAI, and so. But we can do things to improve the performance so that we keep the payment bill a little bit better.

**[00:07:14] Josep Oriol Ayats**：So we can optimize that. So for example, that is analysis of my usage over one week.

**[00:07:24] Josep Oriol Ayats**：So for one project, one specific project, I had a lot of conversations, a lot of turns, a lot of fix this, fix that. And then the analysis was that for that specific project, the code base of a conversation, very long conversation, 97% was reading from a cache. So actually it's really big because then you put into perspective that whatever is happening

**[00:07:54] Josep Oriol Ayats**：in the big scope of the... of the conversation, you pay very little. So actually, when you do a write, please write shorter answers or be a little bit more concise or that stuff, that may not affect the whole conversation as much. So, in any way. There are some common habits that we found between our developers, which by the way, I've done those all by myself. I pay for those.

**[00:08:37] Josep Oriol Ayats**：For example, while loading tables and by tables, it's not Excel files or CSV files, meaning big results, big summaries, all of that. If a tool returns a table, if a tool returns a big answer, then this is going to be kept in the conversation from the beginning until the end of the conversation or compaction or something that happens between. Also, if we, from our analysis, we So that's the brief. The debrief that sometimes we wrote, like, Claude, please

**[00:09:19] Josep Oriol Ayats**：answer me, but debrief, this is the question.

**[00:09:24] Josep Oriol Ayats**：This is only making the answer a little bit shorter. But all the tool usage is the same. All the explanation is the same. Even it gets worse if the debrief, it's like a moving on on the conversation. So there are methods that help cleaning up. For example, if you are doing a coding session with, for example, Codex or Copilot or Cloud Cowork, you can see the flow of the conversation. And maybe you'll say, OK, I'm getting out of context. I'm going to delete that part of the conversation and going back to another part.

**[00:10:07] Josep Oriol Ayats**：Well, that is an error, because then you're effectively deleting the cache, the memory that is actually helping you. So by that, what What our analysis made is that the tools that we were using in our group, we got the best. We measured what the results were, like applying some techniques into our code bases. And what we saw was super interesting, because, For example...

**[00:10:47] Josep Oriol Ayats**：instead of working with CSV files, if we work with CSV files, for example, or those are having a very, very big impact and not even with JSON files, for example with which JSON files for LMs are super rainfall. So. Going from, for example, a table that is in JSON file, which is very common, to a TSV format, it reduces 64% on a big table. Or, for example, the things that the agents do, like, OK, I have to look for some specific code.

**[00:11:30] Josep Oriol Ayats**：And that look it up, that looking for some code. that is filling up the context window with maybe a hundred occurrences of whatever it was finding. And that is persisted from here to the next, to the next, to the next, the next. So just by optimizing that part, we could delete 99% of the context that was passed there. So big, actually a big, big improvement there. And about the logs that are passed by the tools that are being used. So for example, you're running a test,

**[00:12:14] Josep Oriol Ayats**：and then the test fails, for example, and the output of the test is, I don't know. 30 lines of code of all the error, like following where the error comes, for example. But in order to fix that, we don't need the whole thing. So maybe it's not that useful. We could shorten that log that gets passed away. So for doing that, for example, Keeping up the really important part, we measured an average of 88% reduction.

**[00:12:49] Josep Oriol Ayats**：So we actually made those tools so we can, all the developers there, we can develop without paying so much in the tokens and actually being able to keep developing and doing. Properly our stuff without thinking having to think about about the tokens So

**[00:13:14] Josep Oriol Ayats**：For example How how we could optimize the cash so the cash is the big lever as we said before So if we keep the cash steady we are able to not consume so much tokens. Because when we start a new exploration, let's say we are trying to debug something that our agent can help us with. And then it searches through code base, whatever, whatever. then obviously the context window is going to be filled up, whatever, but then if it gets to 80%,

**[00:13:58] Josep Oriol Ayats**：it's going to solve whatever needs to be solved, and then just a new question is going to be using the cache that is already there, so no new reads, no more cache, no more context window that is being blown up. Instead, if we go and edit the previous cache, we fork the conversation somewhere, that is going to create a new cache writes and it's going to blow up the whole consumption schema.

**[00:14:33] Josep Oriol Ayats**：So, for optimizing, for example, how much output the agent is going to give us, really, there is not so much that we can do. Because the output is directly what Anthropic, OpenAI, and so the model is bringing to us back. But there is a trick. The trick is that we can provide a speaking style skill that tells the model to speak, let's say, more concisely.

**[00:15:14] Josep Oriol Ayats**：And that was a big surprise, because just by asking a question, and with that question, giving an answer concisely. But that was a really, really big reduction in the output for long conversations. Then I don't know if you heard of the caveman skill. Here I wrote a terse style, which is a little bit more simplistic, a little bit more bare bones. Then that skill. Plus, the answer concisely is giving us the best benefits.

**[00:15:56] Josep Oriol Ayats**：And also, maybe we want to understand truly what the agent is telling us. because sometimes agents, or with a lot of instructions, they are speaking in a language that it's like, okay, this looks technically correct, but I don't understand anything that it said to me. Then we can add a clarity style, and then we ask the agent to speak a little bit better, but that... increases a little bit our consumption. So those are some of the techniques that we are providing as well there. But the most effective one for changing the output

**[00:16:40] Josep Oriol Ayats**：is regulating the thinking effort. Thinking effort. that some of the providers say it differently, low, medium, high, x, high, max, ultra code that there are some of them. So the thing is that we get built for all the, not only the result that we are getting, but also all the thinking that the LLM is having. So, in that regard, if we make... DLM think a lot. It's going to be more expensive, not because we are doing way more profound discovery.

**[00:17:25] Josep Oriol Ayats**：It's because it's literally giving way more output, which, of course, it's getting summarized and presented in a nice way. The thing is... if we keep the defaults, usually medium or high for most of the models, the token consumption downstream is going to be way, way more favorable. By the way, we measured that with the same task executed by a Cloud, Sonnet, 5.5. And those are the results that we got. With maximum thinking, the results were the same, but it was blown up.

**[00:18:08] Josep Oriol Ayats**：For coding, you actually don't need so much. So at the end of the day, we built a lot of tools. We implemented a lot of papers. and, uh... All of those, we integrated that into our shared tool, which is called Safe Tokens. And this is a list of the ones that were present by past week. Now there are some more. And this is changing, there are some of the techniques that change the input. there are some other techniques that change or help modify the cache and then some others

**[00:18:50] Josep Oriol Ayats**：that help modify the output. So by using all of those in combination, we can actually affect how much we can use our budget of tokens. So,

**[00:19:09] Josep Oriol Ayats**：In order to monitor all of that, one part of this tool is a super nice CLI monitor, which is showing what is the consumption between the models, between the projects, all of the savings that are happening here, and along with some statistics that might be happening.

**[00:19:34] Josep Oriol Ayats**：for example, with the code. So.

**[00:19:44] Josep Oriol Ayats**：And how the developers use it, they just download it, they just install, and everything gets implemented in a super nice way. Because when you build with the mentality that this application has to be portable to other systems, then you start building with a different architecture in mind. you will start building with extensibility as a feature of the application. So with that, we have been able to create a very, really easy to port application here.

**[00:20:23] Josep Oriol Ayats**：So just to summarize here and to give let's say, a proper introduction to the tools that we implemented there. And this is going to be just one minute.

**[00:20:39] Josep Oriol Ayats**：Before a tool runs, we inject an index lookup.

**[00:20:46] Josep Oriol Ayats**：We provide some methods to do some graphing in the data in the repository. some path traversal techniques there, skipping calls by using decision models, making everything measurable. Then just before sending the result of the tool, then we can do some specific compactions, trimming some of the context, shortening results, and then obviously... the styles, like making it answer more concisely and handling the effort level.

**[00:21:27] Josep Oriol Ayats**：So with that, we have a super nice measuring and counting. So we can actually provide, like, OK, we are using this, and we are getting this benefit. So this is gold. for us. So the usual questions that I get when showcasing this project is, okay, can those tools be all used together? Yes. You can actually switch them on and off and use this and not that, whatever. Every one of those get registered. And if a team has a new technique, developers to develop the new one or. it appears a new harness, this is easily extensible.

**[00:22:11] Josep Oriol Ayats**：So, contribution is the key. We are 100% committed to security. So, we have super high standards on security and not only for deployments, but also for our libraries that we make. So, that is there. And of course, we provide really good documentation. for helping all the developers, which, by the way, the documentation is also in InnerSource. So that is how we are approaching attacks.
