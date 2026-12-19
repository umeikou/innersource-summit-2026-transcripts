# 32 · Fei Wan – The Next Wave of InnerSource: From Code Reuse to Agent Reuse

**全片位置**：11:51:33–12:10:47（全片时间轴）　|　**本段时长**：00:19:15　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Fei Wan（Comcast） | 313 | 14.9 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:06] Fei Wan（Comcast）**：Hello, everyone. My name is Fei Wan. I'm a distinguished architect at Comcast.

**[00:00:14] Fei Wan（Comcast）**：My focus is on the agentic, my focus is on the cross-organizational problems and the AI native SDLC transformation. I'm also an InnerSource Commons member. I've been involved in the InnerSource Commons community since the pandemic. It's been a great pleasure sharing and learning from each other in the InnerSource community. I've learned a lot and also met a lot of great folks. So today I will talk about the next wave of InnerSource from code reuse to agent reuse.

**[00:00:55] Fei Wan（Comcast）**：Last year, last November specifically, I gave a talk about reimagining the InnerSource at agentic AI error. Last November was pretty much the time when we noticed things were changing. The agentic harness were getting powerful, and the models were getting really smart. So last year, I talked about how we could use those agentic workflows that are portable across different tools to apply the company rules to make those pay books executable. And also, of course,

**[00:01:34] Fei Wan（Comcast）**：rubrics that usually we have to read and score, all of those can become agentic workflows to make and executable.

**[00:01:44] Fei Wan（Comcast）**：One year went by. So now we actually know what I was referring to as the agent workflows got an official name. It's the agent skills. I think you have heard many talk about the agent skills today. This is an open standard from Entropic. When this is an open standard, it means pretty much All the agentic harness support this method, regardless what is Cloud Code, Codecs, GitHub Copilot, Cursor. All of those agentic harness support the agent skills. And this makes it possible to really turn the expertise to be executable.

**[00:02:30] Fei Wan（Comcast）**：And when we have the InnerSource community coming together to collaborate, we can get to the reuse at the enterprise scale with a high quality.

**[00:02:42] Fei Wan（Comcast）**：You might wonder, what is agent skills? We've heard about that a lot. So this is the open standard. It's a reusable kind of package for expertise. Let's use architecture discovery as example.

**[00:03:00] Fei Wan（Comcast）**：The folder name is architecture discovery. So that becomes the name of this agent skill. And within this folder, you must have a skill.markdown file. This is a required file. It has the metadata to tell the agent what the skill is about, what kind of problem it can solve. It also has the sections for the instructions telling the agent how to execute this when this agent skill is being invoked. It also has a set of optional folders, for example, the scripts, the references, the assets.

**[00:03:40] Fei Wan（Comcast）**：These include executable scripts or additional information. The references, the examples, or templates, a lot of things that you can add in the skill directory. to make this comprehensive. So you might think this is just like, hey, one agent skill. It can do pretty sophisticated stuff.

**[00:04:06] Fei Wan（Comcast）**：Why does this matter for InnerSource? Because we see a lot of similar patterns.

**[00:04:12] Fei Wan（Comcast）**：This is kind of portable because this is open standard, so you can use on all sorts of coding harness. Cloud, Code S, GitHub Copilot, anything. When the big company sometimes has multiple tools in adoption, this is one method that you can share across the teams working for all those tools.

**[00:04:36] Fei Wan（Comcast）**：Secondly, these files are reviewable. Markdown files, those are just plain text files with some syntax there. Everyone can read it. The scripts, just like the code we have in InnerSource, this entire thing can be kept in GitHub or other version control system to manage that. We can, of course, also do pull requests, create issues, just as how we do InnerSource management. And because this has the optional folders, so this is also very extensible. You can add more examples. You can have reference materials to help the users or the user's agent to know how to use this.

**[00:05:22] Fei Wan（Comcast）**：Let's use one specific example. Again, I will use the architecture discovery. So now imagine you got this agent skills that's being shared with the teams in the company. So you run into a code base that you have to maintain for others. The previous author has left the company. Hundreds and thousands of lines. How do you make sense of that code base?

**[00:05:51] Fei Wan（Comcast）**：Even the documentation in a code base is out of data. Now what do you do? Spend weeks, months digging through that? Or if you have an architecture discovery skill, using that in your agent harness, Cloud, Codex, GitHub Copilot. and send this repo as an input, ask the agent to use the architecture discovery skill to understand the code repo. In just a few minutes, you could get an architecture overview document that explains the code repository in details from high-level architecture view. It can tell you about what are the components. how they interact with each other,

**[00:06:37] Fei Wan（Comcast）**：some nice architecture diagrams to visualize this, all the technologies that's been used in this repository. So that's much better if you have this kind of agent skills that can turn complex expertise into something executable.

**[00:06:58] Fei Wan（Comcast）**：And really the product is not just the diagrams in the architecture document. Treat this as more like a repeatable way of applying expertise. Very often we don't have all the architect skills across the company, but if you have this kind of agent skills, everyone can be an architect in just a few minutes, understanding the code base at high level.

**[00:07:28] Fei Wan（Comcast）**：So this is a great skill. Let's publish that. Everyone will start using that, right? Well, we've been practicing InnerSource for many years. And we know publishing something as InnerSource doesn't mean it will be reused. It's the same kind of challenges of InnerSource code reuse for agent skill reuse. People will still build their own version. We have fragmentation. Sometimes people have no idea this even exists. We need to solve the discoverability problem. And of course, the trust. Why would I use it? How do I know it works? How do I know if it works in my environment? And of course, this sustainability.

**[00:08:12] Fei Wan（Comcast）**：Who's going to maintain this after its launch?

**[00:08:17] Fei Wan（Comcast）**：This is really the same problems that InnerSource practices have been solving, and we can use the same method. Without that, we would just have lots of duplicate agents across the company.

**[00:08:33] Fei Wan（Comcast）**：How do we scale this kind of agent skills? Let's see how it got started. It actually just started from a local laptop. An expert was able to solve a problem repeatedly with the expertise. And the expert could codify that as a repeatable task. and turn that into agent skill. So the agent skill starts from a local agent skill. Once it's been published for others to use, it becomes shared agent skill. Other users in the company can discover it, get it working on their machine, and contribute back

**[00:09:16] Fei Wan（Comcast）**：if there's additional use cases to cover.

**[00:09:21] Fei Wan（Comcast）**：And with the community contributing and using and sharing those, this becomes more trusted. And just as when we do InnerSource code reuse, we know automated test is important for us to test the contribution before we can accept it. In the agent world, there's a similar concept. We call those as evals. So that's the additional thing we need to do to add the evals to those agent skills to build a confidence and also test all those agent skills when we port it across different. Agent Karnas, does it work in Codex? Does it work in Cloud Code?

**[00:10:05] Fei Wan（Comcast）**：Do we get the same quality? Or when we changed models, maybe from a more expensive model to a cheaper model, do we still get the same results? That's where the evals comes to play.

**[00:10:20] Fei Wan（Comcast）**：Once this gets really tested with all the different scenario, team scroll even. more confident in this agent skill. And they start composing this in their workflows. So this becomes composable and could even become a critical path for the bigger organization.

**[00:10:44] Fei Wan（Comcast）**：We talk about agent skill as open format. It's great for the portability. However, we know it takes us, the humans, to execute. It doesn't mean this is an operating model. An InnerSource is the critical piece to bring the social and the technical practices around the agent skill.

**[00:11:09] Fei Wan（Comcast）**：So that, for example, we have this InnerSource marketplace. We could get the InnerSource agent skill marketplace for discovery. This is where we can catalog those agent skills and also invite people to contribute.

**[00:11:27] Fei Wan（Comcast）**：This is where we also maintain the same stewardship. We have the maintainers. to maintain the agent skill just as any code reuse. Review those. And with the eval and adoption feedback, the users can create issues for any problem they run into. This is where we grow the confidence with the agent skill when it gets adopted. All those InnerSource practices helps to make. a powerful agent skill to be more sustainable. And with the community coming together, that makes everyone's life easier.

**[00:12:09] Fei Wan（Comcast）**：I've talked about eval multiple times. What is this? We know it's something that helps build a trust. But technically, what exactly is this? So if you think about automated tests, you have different test cases that needs to run. And all those test cases, they need to run.

**[00:12:31] Fei Wan（Comcast）**：All those test cases must pass before you consider the change is working properly. This is a similar concept in the agent world. So this is a repeatable test of the agent skills with the harness, with the model, and a set of use cases. Let's say if we're testing the architecture discovery, you could have a set of repos. that have different languages being the input, run the agent skills with different combination of models, harness, and you get output. So you can grade this result. Is that accurate? Is that complete?

**[00:13:15] Fei Wan（Comcast）**：What kind of evidences does it use to get to this conclusion? And of course, run that many, many times. Because the agentic world, it's non-deterministic. So we need to run that many times to make sure it's still reliable across the runs. So repeat this across when there's a change to the skills or when we are changing this to a different harness or change to a different model. to make sure we're not introducing failures or regressions and make sure all those changes are still not hurting the quality of the result.

**[00:14:00] Fei Wan（Comcast）**：This also means there's a new way for the community to contribute, not just on bug fixes and the features. Because if we don't have InnerSource and something just doesn't work for a user, the user would just walk away quietly without letting you know because, hey, it's not working. So that's it. But then with the InnerSource community, the users could become a contributor to say, hey, I will create an issue. I will tell you what happened, why this is not working on my use case or my environment. And then this can be turned into an evil case.

**[00:14:43] Fei Wan（Comcast）**：It might be there is one situation the agent skill did not cover. Another contributor from the community might be able to improve the skill and pass that eval case so that the agent skill becomes more powerful, and the whole community benefits from that.

**[00:15:05] Fei Wan（Comcast）**：With this kind of InnerSource collaboration, users using this issue to tell us about a failure. and turning that into a eval case. And someone else fixed the issue and make the eval case to be part of a regression test. So we have confidence all of those future changes still work with this use case. This brings us better accuracy, more completeness for the different use cases. and more reliability across different harnesses and models.

**[00:15:47] Fei Wan（Comcast）**：We talked about how agent skills is a way to make the expertise to be executable and how the InnerSource community can come together to not just use that, but also contribute with different use cases and also the eval and make it more comprehensive. What can you do? Think about.

**[00:16:12] Fei Wan（Comcast）**：Maybe one problem that's tough to solve, but we have some experts who know how to solve it. Make that repeatable expert intensive task, capture that solution, and ask the agent to package that as agent skill. Once you got that packaged as agent skills, You can publish that for others to use. People can take that agent skill to different agent corners. Cloud Code, Codecs, GitHub, Copilot, the list goes on and on. And when you publish, you can also, of course, document what's the usage, what's the limitation, and contributions are welcome.

**[00:16:58] Fei Wan（Comcast）**：Once people start using that, you'll get more feedback. If you haven't introduced the eval for the agent skill, this is a time to start thinking about it and doing it. Define what's a success when this agent skill runs, and make sure their representative output are being tested, and run that across different harness, different models, different use cases.

**[00:17:25] Fei Wan（Comcast）**：With this keep accumulating, we can improve this agent skill, invite users to provide more test cases, and get those fixed. And more importantly, we always talk about ROI for the InnerSource. Think about how to do the measurement. These could be the success for reuse. If we use the architecture discovery as an example.

**[00:17:51] Fei Wan（Comcast）**：Understanding hundreds of thousands of lines of code and create an architecture artifact usually is a weeks of effort if you can find an architect who can do that. And now this turns into a minute. If 100 people doing that times that, you're saving years of effort over there.

**[00:18:15] Fei Wan（Comcast）**：So the next wave of InnerSource is really starting with us. I think we are moving from not just code reuse, but also agent skills reuse. That's the open standard. Makes all these expertise portable across different harness. And InnerSource is where the community comes together. bringing those use cases, bring the expertise in different areas, make those collective. That's how the next wave of InnerSource is turning into.

**[00:18:54] Fei Wan（Comcast）**：Thank you.
