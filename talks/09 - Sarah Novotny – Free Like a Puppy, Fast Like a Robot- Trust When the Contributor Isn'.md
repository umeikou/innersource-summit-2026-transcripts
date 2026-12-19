# 09 · Sarah Novotny – Free Like a Puppy, Fast Like a Robot: Trust When the Contributor Isn't Human

**全片位置**：02:43:17–03:45:32（全片时间轴）　|　**本段时长**：01:02:16　|　**说话人**：2 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Sarah Novotny | 815 | 46.7 分 | 84.2% |
| SPEAKER_1 | 主持人（未自报姓名） | 166 | 8.7 分 | 15.8% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:05] Sarah Novotny**：So I'm Sarah Novotny. I've led open source work for 15 plus years and am currently instead doing research at Trinity College in the combination of political science, data science, and digital arts. So I've taken a whole different look at this. But we're going to talk for the moment about open source, InnerSource, and how all of this collaborative nature of work is changing in the age of AI. So as you all know, in your work with InnerSource, that open source is everywhere. And to Georg's point and the whole AI capture rate initiative, what we really mean when we say open source

**[00:00:49] Sarah Novotny**：is everywhere, ideally, is that shared code, reused code is everywhere. Some of which is in InnerSource, some of which is open source, some of which is maybe even just shared code among a group. But this need to build upon the work of others is part of why I love collaborative focuses in software and why I've made this my space to work. But of course, we also know that most organizations and projects don't actually know what is in their code, what components they depend on, where there are under-resourced or under-utilized

**[00:01:32] Sarah Novotny**：or under-supported pieces of code. We've all seen this amazing and prescient comic by...

**[00:01:43] Sarah Novotny**：by Randall Munroe, and he of course has made this so clear that we are supported by not only the shoulders of giants, but these tiny little rickety bricks that may not have enough attention. So as we talk about how do we keep moving quickly in the age of AI in a way that actually is still gracious and and building upon the super important pieces of open source, InnerSource, and generally collaborative computing, we need to think about trust. And trust doesn't start just at the software layer, but trust is not only a mathematical

**[00:02:25] Sarah Novotny**：slash research concept, but it also extends from the way you build your hardware all the on up. to the software as we build it. So one of my favorite references for this is The Trust in Computer Systems in the Cloud by Mike Bercel. And in his introduction, and I'm just going to read it because it's so astonishing and so much fun to give it with inflection. He says in his introduction, as we consider how businesses deploy software A from software provider B, Thank you. Using libraries from open source community C and proprietary software provider D for consumption by organization E and its user group F on hardware supported by a manufacturer G

**[00:03:09] Sarah Novotny**：running on a BIOS from H from an operating system from Y and a virtualization stack from J using storage from K over a network from L owned by a cloud service provider M, we realized that we are already halfway through the alphabet and have yet to consider any of the humans in the mix. And I think that's a super important point in this because I'm focusing and thinking a lot about how trust moves through technology and computer systems and the building of software specifically. So we have gone through half the alphabet in his description and we haven't even talked about the people that write the software, much less the new tools which write the software. So what really is trust?

**[00:03:53] Sarah Novotny**：The firm belief in the reliability, truth, or ability of someone or something. And that is what underpins our engagements. Now, any of you who've worked in cybersecurity for any length of time have met Alice and Bob. And Alice and Bob do things together, and they form a bond, they form a trust. But the piece of trust that Mike is talking about and the piece of trust that we need to think about in building within this world of AI is transitive trust. Because if Alice trusts Bob and Bob trusts Carol, then when Bob shares something that Carol did to Alice. We have a form of trust called transitive trust.

**[00:04:36] Sarah Novotny**：So how do you vouch for someone? How do you offer that trust to the next person who might be interested in understanding something? This is how we build communities. When I saw the Berlin Buzzwords work come up, I'm like, oh, Isabel Fromm, that's great. We have. we have trust because we know who is working on that. So we trust that the speakers will be relevant. I saw in the chat, you know, thank you to Danese Cooper for making so many friends around the world. That is through this transitive trust that we know that the people that are

**[00:05:17] Sarah Novotny**：in this community come with a similar set of values are working toward the same space. and that we are building mutual reliability based on truth and ability. So great, this works fine when it's to humans.

**[00:05:33] Sarah Novotny**：I love this plan. It seems to have worked very well for communities and humans for hundreds of thousands, well, hundreds and thousands, and maybe tens of thousands of years in modern society and many, many more before that. there's in-groups, there's out-groups, and by vouching for someone you end up being given some amount of trust to then earn from. So you start a little bit ahead of someone who just walks up to the group. Now how does this change when you are bringing forward something like AI, which is a tool, which we've been told through all of marketing and all of the excitement and buzz in the industry is going to change the world, is going to do all these things for us,

**[00:06:15] Sarah Novotny**：is going to save money, is going to save time, is going to make us all that much stronger, taller, prettier, more handsome, capable, all of these things. Well... When we are using these tools, as in any tool, whether it's our IDE or our chat prompt, we are using these tool for us, and then when we put our names in front of it, we are offering transitive trust to this work. Now, the challenge here... is that that can often break trust between the humans. And this is the piece that we really need to be paying attention to, because when we're talking about open source,

**[00:07:00] Sarah Novotny**：we need to be thinking about our InnerSource. We need to be thinking about whom we are building with, whom are we building this trust with? And it's certainly not the tool. And we're seeing this problem across communities, across the globe right now. One of the communities that I work within is getting an enormous amount of contribution of very low value because someone is trying to go really fast and is just handing it off to a tool and then not necessarily synthesizing what the tool has given us. but also then handing it right back into the community who then has to bear the weight of either refusing the contribution, rewriting the contribution, reworking it.

**[00:07:42] Sarah Novotny**：And that is not building trust with that community with that new community member. So this gets to sort of a sense of how can we trust tools? And we do trust tools all the time. The fact that I am on a video talking to you all means that I am trusting, you know, that my computer and all of those different tools that Mike Burcell listed are using and delivering the content that I am offering to you as I intended it. For the most part, this works. However, new tools, we have to remember, need to always be vetted for what they are good for and how they are to be used because you have to have some sense of context around.

**[00:08:24] Sarah Novotny**：tools and how you trust them. I don't trust a crowbar to wash a window. That is not what the tool is used for and this is the reason that you have to learn with new tools and recognize that your trust or the tools that you are using and the name you are putting on things and the accountability that is landing is still is right now the promise that we have. is that reproduction costs are going to zero and that we can use AI to build things and that we can do all of these amazing things with or without A, engaging others in the community, B, relying on other existing code bases, C, moving super fast without bothering

**[00:09:09] Sarah Novotny**：to talk to anyone else. And these are sort of the promise, but that promise is undermining trust. in software development and in software broadly. It doesn't really show up writ large yet, but you're seeing more outages and things and you're seeing more oopses on the internet and more people going, ah, yep, sorry, shouldn't have deployed that. So as we're seeing reproduction costs be pushed towards zero, we have people concerned that we are still dependent on all of these. all of these other. libraries, open source projects, and that we are not spending time on the humans and that community of trust that we need to build in order to develop and deploy good software.

**[00:09:53] Sarah Novotny**：So I think that the key asterisk here, even as everyone in venture capital and the media says, reproduction costs go to zero, AI is amazing, it'll solve all our things, is that this is as long as the tokens are subsidized, as long as... as we are pushing things forward. But the more dependent we become on these tools, the more captured that market becomes and the less control we have over the ability to move away from dependence on these new tools. So. This gets us back to, we're still being promised Free Lake Sunshine, we're kind of having it now promised as tokens, which isn't quite right, but Free Lake Sunshine has never been true about

**[00:10:37] Sarah Novotny**：software and it's never been true about open source software, InnerSource software, AI-generated software. It is always that you have to spend time and effort on maintenance.

**[00:10:50] Sarah Novotny**：maintenance costs never go to zero. You are building software today which you presumably will use for many years and any of us who have been in the industry for more than 10 years know that every band-aid you have ever made in a quick fix that I'll get back to later is probably still production somewhere. somewhere. So you need to be considering that the building cost. And this is the pitch to people who are pushing you to use AI first or AI-generated code very rapidly. Maintenance costs are the bigger cost of software development. It has not ever been the development costs. And those maintenance costs are deferred problems.

**[00:11:34] Sarah Novotny**：They're deferred challenges because complexity continues to grow. And that complexity, whether it's AI-generated. or human generated, or AI interpolated and maintained, or human maintained, that complexity is a deferred cost. And that cost is going to need more time or more tokens or more gray matter or wetware to untangle. And so the more we are paying attention today in how we are using tools and how we are building the trust system. to be able to move quickly. is the more we are doing this the better off our organizations will be in the future.

**[00:12:16] Sarah Novotny**：So open source is in fact free like a puppy as we know but I would argue all software is moving toward free-ish freer like a puppy and that InnerSource is one of those ways that you can continue to build community around the work and the trust that gives you the required context to be able to understand and use the tools as they are working with you and around you. So what are we really needing to convince people to invest in? We need to invest in that context. invest in that judgment, invest in those humans

**[00:12:59] Sarah Novotny**：because any tool is going to need some human at some layer to drive it, to understand it, to apply it appropriately, to use it in context and to make sure. make sure that we are building appropriately and building within the bounds and constraints and trustable frameworks that we have and want for our organizations.

**[00:13:28] Sarah Novotny**：So my pitch always and forever is grow your people. One of the challenges that we see, especially as we are being given new tools, is that the first issue, the easy entry point, the get to know us type issues or problems or opportunities are being taken by a tool because it's faster to just. give a tool a prompt that offers an answer back that you can use than it is to grow. another human to spend time mentoring. But even if you are working with one of these new AI tools,

**[00:14:12] Sarah Novotny**：even if you are looking to move quickly, please bring a buddy along, find someone that is early in career and make sure that you are investing the skills they have in order to grow the skills that they want and they will need in the future. Now those skills that they have in open source communities, I recommend or InnerSource communities, I recommend regularly that you find people who are earlier in career who might want to do some of the organizing work because that organizing work may be a hassle for someone who is more senior, but that is something that someone who is early in career can offer while then learning the new skills.

**[00:14:52] Sarah Novotny**：I'll tell a quick personal story here, because one of the communities that I'm working in right now is the Coalition for Secure AI. And I have been wanting to grow my security skills for years, like cybersecurity skills. And so I went to this community and said, I don't know much about cybersecurity. Thank you very much. Thank you. Nobody knows much about AI usage in these new ways right now because we have researchers, but we don't have a lot of practitioners. So as we bring this group together, I am happy to bring my community organizing skills, my skills with open source over the many years and use those skills to help you grow this community and this collaboration

**[00:15:33] Sarah Novotny**：so I can sit in and listen to all the cybersecurity conversations. And in that way, I have grown my cybersecurity skills enormously over the last two years while still offering something back to that. that community to that organization. So that trade, that trust, that offer of my skills to be able to move things forward in a direction that this organization wants is one of the ways that I was then able to grow my own skills.

**[00:16:06] Sarah Novotny**：So beyond growing skills, As organizations, we need to develop good incentives. Everyone saw how the summer of token maxing went and that was probably predictable. If you are asked to spend more tokens and go faster without necessarily putting further constraints on those incentives or further framing for what you wanted out of this. then we're going to get what we got, which is people using AI and spending tokens in a way that was not necessarily delivering value. So when you're developing your incentives for use of AI, for InnerSource, for building collaboratively.

**[00:16:50] Sarah Novotny**：spend all time on the incentives and spend time aligning the incentives to your outcome goals. Cause I don't think that anyone said what we want you to do is spend more tokens. I think people said people in that particular initiative wanted their employees and their... developers to spend more time evaluating and understanding how best to use these tools. So setting up your incentives is critical in this. And then of course, making sure that you use tools with care because ultimately one of the challenges we find is someone drops in and have always found

**[00:17:33] Sarah Novotny**：in these sorts of shared build environments, someone drops in a pull request that may fix something and maybe it has a super clever regular expression that no one took the time to really parse through. And that ends up being super complicated later or has a boundary condition that someone didn't think about or. didn't work through and there is a bug in it and you can't. necessarily find it easily. So you need to understand who has the accountability for the use of these tools. And I would argue that still needs to be the human who is providing it. So this isn't suddenly a way to raise one's stature through, you know, a million pull

**[00:18:16] Sarah Novotny**：requests in the last 30 days. I think this is a way to raise your stature by improving and growing.

**[00:18:25] Sarah Novotny**：um, more thoughtfully within these communities and making sure that you are developing the relationships that support them because without that accountability, what we have are robots talking to robots going really fast and building a house of cards that someone someday, especially if tokens become more expensive is going to have to untangle and For any of you who have ever adopted a code base that you didn't write, untangling that or didn't have even any introduction to, untangling that is a nightmare. And that nightmare is right now a deferred cost

**[00:19:08] Sarah Novotny**：that our organizations are not thinking through as well as they should. So, my call to all of you and what I recommend everyone does is participate in InnerSource as an act of operational resilience. You need to be sure that you're building trust and making choices in a way that benefits everyone and not just the executives and the shareholders of an organization. It is our responsibility as leaders in the community, as leaders in a company, as leaders in a project, to make sure that we are developing the next generation of people who will be maintaining these tools and the lore and the history

**[00:19:53] Sarah Novotny**：and the maintenance of them for the next generations. And that is the super important part of how to both. maintain and continue to move quickly is by understanding your tools and using them within the proper context while still growing people around you to make sure that there is someone to follow you. That's my thoughts on all of this.

**[00:20:21] Sarah Novotny**：I had a couple of references that will be available for those of you. One is the book that I mentioned and one is a lovely, lovely blog post that was put up about trust and building trust as a way to have future capabilities. And then, of course, I will actually take this talk and build it into a blog post and post that later today, I think. Thanks very much.

**[00:21:02] Sarah Novotny**：I can talk more about trust or I can take a peek at the chat.

**[00:21:12] Sarah Novotny**：Did we have any chat?

**[00:21:16] Sarah Novotny**：Ah, we have a Tom back.

**[00:21:17] 主持人（未自报姓名）**：Hi, Sarah. Thank you for that. Sorry.

**[00:21:21] 主持人（未自报姓名）**：slight uh slight telling life up um yeah that was uh that was really interesting thank you for that um don't think we've got any questions in the chat um keep them coming in if anything occurs to you um whilst you listen to this but um yeah uh i have a couple of questions um so please have a chat so um yeah i think this is This is so relevant in 2026, the world we're living in right now.

**[00:21:54] 主持人（未自报姓名）**：This might be an impossible question to answer, so apologies. But one of the challenges I see is the sort of moral objection side with AI. So there are some developers who are just Yeah, at a moral, philosophical level, completely against AI. And they're sort of being all-stormers more and more to work with people that are using AI. And so if you have any insights on how you handle that philosophical disagreement between developers.

**[00:22:28] Sarah Novotny**：Yeah, I do have thoughts about that. I think it ends up being a question per project because every community will develop and align their own standards and choices. and where you have a community inside a company. it is potentially a different challenge because you have a hierarchical choice. The company will choose AI or not. Where you're working outside of those bounds, a community will align on a choice. And we're seeing those choices play out right now in a number of places. We saw Reddit slash open source say no AI anything ever.

**[00:23:12] Sarah Novotny**：And then the rest of the modern. We're like, um, but then we're not gonna talk about Linux anymore. So how are we gonna do this? So I think this is a question right now where people need to keep talking about it and the reasons they're objecting. There are valid reasons to object to this and there were valid reasons to, there are valid reasons always to object to new technology and the way it is being governed until we come to a new. sort of norm for how these things are regulated, used, chosen, etc. Um, I think. I think the big challenge ends up being inside a company,

**[00:23:56] Sarah Novotny**：you're usually bound by what your company is choosing, whether you would use or not use AI. But outside, I think you are going to find people self-selecting, but I would argue that... Self-selecting out also takes you out of the conversation. If you say, forget it, I'm not contributing or talking to or using Linux anymore because they're willing to use AI, that takes you out of conversation. And that makes it a reactionary us versus them instead of what are the right bounds for this.

**[00:24:31] 主持人（未自报姓名）**：Yeah, I guess it's a case of you can disagree, debate, raise concerns, but you don't have to completely remove yourself from the ecosystem.

**[00:24:42] 主持人（未自报姓名）**：Oh, so we did have a question from Claire Dillon. What are your thoughts on the AI tools emerging to help govern AI contributions? What are the boundaries of their applicability?

**[00:24:53] Sarah Novotny**：I think it's going to be turtles all the way down at some point, to use a fun metaphor.

**[00:25:02] Sarah Novotny**：I think like all tools, they need to be proved out and vetted. I don't think we have a good understanding as to whether these are good tools or bad tools. They are just tools. They don't have intent. they will need to be evolved. I mean, if you remember some of the early tools that we used to develop, like they were not as effective. They were slower. They were not, you know, historically, every tool, every new type of tool goes through a. an evolution which improves its safety, improves its security, improves its capabilities. And right now, AI tools to govern AI contributions

**[00:25:45] Sarah Novotny**：are great, but you still have to be accountable for wielding those tools. You still have to be responsible for what this is, whether this is a, you know, a. sampling of decisions to make sure that it's making the correct decisions or an exception policy if someone wants to disagree with something that goes to a human. Like these are sort of the safety and accountability sort of processes that were put in place with early intrastrialization. Like you didn't, when. When we talk about things like tools in a factory line right now, you don't check every output from a die any longer. But you do make sure that you take a sampling of them

**[00:26:29] Sarah Novotny**：and make sure that everything is working within bounds. And I think we're moving toward that more automated space. of governing AI and governing AI contributions, et cetera. But I think we have to evolve the tools.

**[00:26:47] 主持人（未自报姓名）**：Yeah, and Claire had a follow-up, I guess asking about not just using the AI to check or using the AI review tool. to check for the correctness on security but actually to help to help the humans understand the pull request so in this world of where you know AI writes a bunch of code humans then use AI to review the code so yeah that that kind of context and understanding part I guess feature as well.

**[00:27:20] Sarah Novotny**：Yeah, and it's a great point, to Claire's point. You can use AI to create things or approve things or move things faster, but it is important to also realize that you can offer as a prompt, go look at this pull request, verify that it's secure, check all of these things, don't make any mistakes, which of course is just bunk anyway. And you can say, now explain to me what this piece of code is trying to do. What does this function do? Is there a better way to do this? and you can use it as a way to explore, you can use AI as a way to explore a code base or explore a patch

**[00:28:04] Sarah Novotny**：to help you understand it better. I do find right now, especially for these, there are sort of AI contributions that are just hooked over the wall right now, that when I use different... chat tools or code tools to explain PRs, it doesn't necessarily or hasn't necessarily reached a spot where it explains things for me as well or as clearly as I want. So I spend more time trying to get. I spend more time trying to get someone or the tool to tell me what someone was trying to do with this, which isn't really someone, again, to that point of human trust. It is the other guy's AI, what they were trying to do in a pull request, then...

**[00:28:48] Sarah Novotny**：sometimes the value of the pull request. And so in some of our communities, some of the communities I'm active in, I actually am now asking the person who is proposing this change to come present to the working group. what that addition is supposed to be. There was a set of conformance tests that I could not wrap my head around. And even after 30 minutes with an AI trying to help me figure out what we were trying to test for, how we were trying to task for, why it was relevant to what we were writing. I still didn't get an answer I was satisfied with. So I ended up reaching out to the person who submitted the pull request because it's the tool plus a person usually.

**[00:29:32] Sarah Novotny**：I ended up reaching to that person and saying, I need you to come explain this to the working group. And that will be this afternoon. So I'll have to let you all know how that goes. And if that person understands it in a way that can be, we literally said explain it like I'm five because we're not figuring out what this is supposed to be doing.

**[00:29:52] 主持人（未自报姓名）**：Yeah, yeah, I guess, yeah. Building those cultures and expectations where, you know, just because you've used AI doesn't mean that you don't have to be able to. come to those sort of sessions and yeah and explain it yeah yeah and um yeah it was interesting what you were saying about using the right prompts to write the ask right ask the right questions during that review process um and so yeah it's a it's a real skill that we're all going to have learn, I think. Kind of on the skills and development point, I know you did cover this and talked about growing people, but Olive was asking, do you think we're at risk of taking away the opportunities

**[00:30:32] 主持人（未自报姓名）**：of junior developers who need to learn and build trust by letting AI do all simpler tasks?

**[00:30:39] Sarah Novotny**：I think we absolutely are at that risk. I think. smart organizations are not allowing that and are making sure that they are investing in developers, that younger developers, early and career developers to work on them. Now this may be with the help and support of AI tools and it may not be. It may be with a more senior developer as well, but. There is, there needs to be a culture established to make sure that the younger developers do not believe that this is, you know, insert the problem in one end of a pipeline, turn the crank on the black box and output the far end without understanding anything in the middle.

**[00:31:24] Sarah Novotny**：And if that culture is not established, and the only thing that is rewarded is the speed at which PRs come out, then yes, we are very much at risk of hollowing out that younger generation.

**[00:31:40] 主持人（未自报姓名）**：Do you think it's possible for a uni developer to sort of be able to understand code? in the right level of depth, purely through sort of reviewing generated code? Or do you think that there has to be a certain amount of handwritten code to build those skills?

**[00:32:00] Sarah Novotny**：I may be old school, but I think there has to be some amount of handwritten code. I mean...

**[00:32:08] Sarah Novotny**：Maybe in the abstract in the very far future, this is a possibility because like we we learn to speak languages without being a linguist. So maybe, however, not understanding, you know, not understanding the order of descriptors when you say something is a tall blue organized stack instead of an organized blue tall stack.

**[00:32:41] Sarah Novotny**：Not knowing the actual linguistic rule for that is not necessarily a hampering for knowing it. but that doesn't mean that it makes the correct, that you will always get the correct outcomes. So I think having some amount of hand coding and some amount of that success and failure of building something is. is important. I don't think the 30 minutes looking for a semicolon is necessarily the right

**[00:33:15] 主持人（未自报姓名）**：place to place that value. Yeah, I feel like, so, slightly before our time, I think, but the move into high-level programming languages, and I think a lot of the low-level developers sort of saying all how are are people going to use these high-level languages when they don't understand processor architecture, they don't understand memory management, and the other thing understanding the fundamentals can give you an advantage but it isn't always necessary depending on the use case.

**[00:33:48] Sarah Novotny**：Yes, it is very dependent on the use case. So this goes back to the context for the tool, because I will argue I did come from those lower level languages, unfortunately.

**[00:33:59] Sarah Novotny**：If I look at the memory utilization on my laptop today, I cry. The amount of memory that is used doing everything because we don't have downward memory pressure, we don't have, we aren't, you know, we haven't learned these things, it's astonishing. Like when I look at, you know, three different webpages using, you know, half a gig of memory, it's like, seriously, how is this acceptable?

**[00:34:27] Sarah Novotny**：But I might just be an old.

**[00:34:32] 主持人（未自报姓名）**：So we have a new question from Isabel.

**[00:34:35] Sarah Novotny**：Isabel, yeah, I saw that one. Moving fast and overrunning the community.

**[00:34:42] Sarah Novotny**：This is a really big problem right now. And this is where community norms have to come into play. We have, in fact, in this community that I was talking about where we have a conformance test that came in that several of us can't make heads or tails about or a set of conformance tests. We have had a lot of inbound people who want to participate. but are wanting to participate for, I would say possibly disingenuous reasons. I'm not entirely sure. Their pull requests always involve a reference out to the thing they're working on, this other thing that they're working on. They're going really fast.

**[00:35:28] Sarah Novotny**：They're overrunning the human pace of review. And We have pushed back in that and we have actually said in this particular community a couple of times like You have to come participate in other ways. You can't just ship us, you know 45 prs in the next know, 60 minutes and expect us to then merge this in and support whatever your position was. You have to come talk with us. You have to come make the arguments in the other forums. You have to come participate. And it can't just be copy paste the output from your chat bot because I think many of us have kind of figured out the the smell of chat generated language at this point a few times in a few spots,

**[00:36:11] Sarah Novotny**：or at least we'll recognize it often enough that we're like, this is something that is not. that is not helping the broader community. And so I think you end up really having to set the norms for the community and expectations for the community that, you know, we're not gonna offer. the ability to create pull requests to anyone anymore. I hate closing that down, but you have to create an issue and you have to describe the problem first. Okay, so now it's a different hoop, but at least it's over here and it's not in the pipeline to pull requests. And, you know, some people are still moving through the flow that way. Some people are.

**[00:36:54] Sarah Novotny**：Some projects are developing a vouch system where you don't get to come in and participate. This closes down the ecosystem of open source in a way, and the InnerSource in a way that I don't really like. Maybe it's less difficult in InnerSource because you already have the closed system usually of the company, but. but I don't like it because it disproportionately affects underrepresented minorities. If there are already not enough people participating, then getting someone to vouch for you or bring you in as a first-time contributor is harder. For me, this is really about culture.

**[00:37:37] Sarah Novotny**：and setting the norms of the community and it's again to Tom's question about you know how do you how do you know people will say this is okay and this is not okay to use AI and you have to have that conversation as a group and figure out where the boundary is and what your expectations are.

**[00:37:55] 主持人（未自报姓名）**：Yeah I think there's definitely a theme of AI bringing in almost the same the same age-old problems just 10x in scale.

**[00:38:10] 主持人（未自报姓名）**：And I think as well, you talked about, obviously, the parallels in open source. And it's been really interesting this year to see how, at the start of the year, a lot of open source projects were. were closing down their sort of bug bounty programs or things like that, just not accepting security reports because they were getting so much slot from AI. And yet, merely less than a year on, and the models have advanced so far that they're now turning around saying, okay, this tooling has advanced to the point where it is worth the pain and the time of sifting through. sifting through all these security reports because they're actually more often right than wrong compared to nine months ago.

**[00:38:53] Sarah Novotny**：Nine months, yeah. And we're seeing, this is the fun of fast changing systems is what was right yesterday may not be right tomorrow. and we have to adapt, but I would argue that we as humans are uniquely capable of adapting, maybe not at this speed, this is new and exciting and a challenge, but we are uniquely capable of adapting and growing.

**[00:39:19] Sarah Novotny**：Growing in a way that helps us understand how the tools are a benefit and stop using the tools where they aren't a benefit

**[00:39:30] 主持人（未自报姓名）**：Uh had another question come in for robert. So Genai assisted coding is also a way for new folks to get involved in communities. You might otherwise would not have Any ideas how to guide them to become a valuable contributor to the community beyond generated code?

**[00:39:48] Sarah Novotny**：participate in other part participate in the evaluation and the understanding of what is there don't just create and put things in so go take a look at the open issues go triage inbound requests and say, I don't understand, you know, as a new contributor and a new. someone new to a program or new to a community, helping yourself learn how the community works and helping yourself understand how that piece of software works is the first step. I usually tell people if they want to join a community, go. listen and lurk for a while, go read issues for a while,

**[00:40:31] Sarah Novotny**：go look at what is accepted and what is turned away, look at what, you know, try to evaluate what the norms are and find a way to then take your specific skills and go in and help. But... If you know if you show up with I have an idea and this stack of generated code It's not the best way to come into a community and it never has been And that's it's just to your point tom faster now and and at volume now

**[00:41:05] 主持人（未自报姓名）**：Yeah, yeah, absolutely, um, there's some interesting discussion in the comments as well about um the risk of sort of AI sensors, you know, accidentally flagging a human contribution because of either being a not a native English speaker or any other reasons they might. Yeah.

**[00:41:29] Sarah Novotny**：That brings up a great point, because people who are non-native English speakers who are wanting to contribute may have great code, but run their prose to describe it through AI to make sure it's more proper English, and that proper English turns out to be flagged as AI. AI generated or even auto translating code or auto translating context or pros would end up getting flagged and that can be a problem. Yeah, we don't have a good answer at this point for this, which is why I keep, I literally in a meeting the other day said I need people to use their wetware to review this because we cannot push it forward the way it is.

**[00:42:11] Sarah Novotny**：and you know like this is this is important we we need people to understand the communities the culture of the communities the the code that is being built the the boundaries of the importance of what's going on the boundaries of best use for these new tools oh my goodness that's a great Claire came up with a great a great phrase there. I mean it's in it's an actual legitimate community mode and uh and I love that I now have a phrase for it so thank you.

**[00:42:48] 主持人（未自报姓名）**：Yeah yeah that feeling of you're not a real contributor unless you contribute code that's a yeah it's good a good thing to challenge, absolutely.

**[00:42:58] Sarah Novotny**：As someone who is not primarily a coder, I would argue I've still made large contributions in a number of communities, and the amount of code I've written for them is, you know, a few bash scripts and maybe some Python, you know, to try and operationalize something silly.

**[00:43:17] 主持人（未自报姓名）**：Yeah. and arguably in the AI age. Code isn't the most important thing anymore, documentation and requirements and all that sort of stuff. And of course, a lot of this comes back to the crux of your keynote around trust, right?

**[00:43:32] 主持人（未自报姓名）**：Lack of trust on both the maintainer and the contributor side can really raise some huge challenges.

**[00:43:40] Sarah Novotny**：Yeah, and Isabel came up with a great one. Committer at ASF means committed to the project, not people committed to the version control or code committed to the version of control.

**[00:43:49] 主持人（未自报姓名）**：Yeah, absolutely.

**[00:43:52] 主持人（未自报姓名）**：Yeah.

**[00:43:55] Sarah Novotny**：Okay, well- Apologies. I was going to say, what was our timing? I thought we had 30 minutes. Maybe we can continue.

**[00:44:01] 主持人（未自报姓名）**：I think we had a full hour.

**[00:44:03] Sarah Novotny**：Oh, we had a full our, my goodness, I am so sorry then.

**[00:44:06] 主持人（未自报姓名）**：No, it's good, it's given us plenty of time.

**[00:44:08] Sarah Novotny**：We can keep talking. Yeah, yeah. I am happy to. So let me then wander in a little bit more of a direction and my apologies for only preparing 20 minutes of slides.

**[00:44:22] Sarah Novotny**：So. To this end, there's lots more spots that we can invest in. And the biggest one, of course, is going to be the people and setting up incentives well. But within communities, with Claire's description and Isabel's anchor point there, making sure that you are growing. your early in career people and new to the community people in ways that help build for the future. That is, I would argue, and I think Claire mentioned this, what if we need

**[00:45:06] Sarah Novotny**：What if we start building a new metric about accountability and succession planning and growth in the community and keeping people involved and moving through? And this is actually something, we didn't have an explicit metric for this within the Kubernetes community, but we did have an entire special interest group that was focused on this. And it was the special interest group. group contributor experience. And they ran a number of programs, including programs like a mentorship program, an onboarding program, a growing, so you want to become a leader program.

**[00:45:47] Sarah Novotny**：And those people were also very much growing their own skills and their own facility within the community, such that they ended up building and growing into leaders themselves.

**[00:46:07] Sarah Novotny**：Aha! That was your slack. I was wondering if it was mine.

**[00:46:13] Sarah Novotny**：So those, that was often seen, the leadership of the contributor experience group was often seen as a stepping stone to the steering committee, as much as being a core code maintainer for a critical subsystem. So figuring out ways to build that structural support. that is inside corporations people hate hate saying you know shadow hierarchies but it kind of is a shadow hierarchy it is it is a it is an organization or shadow organization that helps grow and lead in a way that looks a lot like your manager and may in fact be that much more a

**[00:47:00] Sarah Novotny**：a person connected to the day-to-day problems that you're seeing within the organization than a manager who has a very different set of expectations around the corporation.

**[00:47:12] 主持人（未自报姓名）**：Yeah, that's sort of, yeah, that the sort of invisible glue that holds a project or a company together.

**[00:47:21] 主持人（未自报姓名）**：Yeah, I think it can. It can be really difficult to demonstrate value when you're one of those people, when you're churning out feature tickets or whatever, then the value's really clear, but when you're just making everything around you better in a slightly invisible way, it can be really difficult to demonstrate that, and it's great that I think more and more we're seeing people appreciate that side of things.

**[00:47:45] Sarah Novotny**：There was a great talk many years ago about glue work as being underappreciated within companies because it isn't tied to the release. It isn't tied to that. And we also see, say, in the same problem set, the person who is writing the feature is more. in most companies is more appreciated than the person who is making sure that all the meetings happen, all the communications happen, all the organization happens, it's considered sort of a lesser skill. How does this shift when code is primarily generated or potentially in the future primarily generated? the only work that ends up being

**[00:48:28] Sarah Novotny**：being human or could it end up in the extreme being human is that connected work is making sure that people understand how this all fits together and how this all organizationally moves smoothly and continues to grow and continues to... meet the expectations of the company, because ultimately the company isn't about making new code. The company is about servicing your customers or servicing the set that you, the space that you need.

**[00:49:06] Sarah Novotny**：We have Robert Hansel says, junior developers not getting opportunity to learn and grow because of AI. Same is true for seniors, very valid point.

**[00:49:17] Sarah Novotny**：the not understanding your code base anymore because of the sometimes forced use of AI.

**[00:49:24] Sarah Novotny**：It is, yes, Robert, I would say, in InnerSource and open source communities could serve as a space for honing your craft.

**[00:49:33] Sarah Novotny**：I think the risk there is that we have to then figure out what the... what the community structure is to set up rewards for this in order to make sure that, I mean, any community you create can be focused on anything that you want. Existing communities would need to be brought along to that idea of honing craft as opposed to just delivering all the things that, you know, all that list of backlog that you thought you always wanted. Or we also have the risk of the moment of fulfilling Zawinski's law of everything eventually

**[00:50:14] Sarah Novotny**：expands until it sends email, or in this case has a chat application, because I think at this point everything is expanding until it has a chat interface. So I think. I think we have to really understand what we want out of these communities and where you are in a community, have that meta discussion, have that conversation about how do we make this good for us not just the delivery of software because that was never the only point. in doing things in open source or in InnerSource.

**[00:50:53] 主持人（未自报姓名）**：And do you think these challenges are greater for InnerSource communities or open source communities?

**[00:50:59] Sarah Novotny**：I think you get different challenges between InnerSource and open source because you have... In open source, you have to develop your culture fairly wholesale. And to Ross Gardler's comment many, many years ago, the people who show up generate the culture. The open source communities tend to look like the people who show up and participate in them.

**[00:51:23] Sarah Novotny**：And so I think that's an important thing for open source. Now that might mean that it looks a lot like a company culture. when it has, you know, predominantly a certain, you know, a large proportion from a single company.

**[00:51:37] Sarah Novotny**：For InnerSource, you start with a company culture, and then you have to break away from that. So I think those are very different pain points in how you establish the value that you want out of. out of that collaboration, out of that engagement.

**[00:52:00] Sarah Novotny**：So I think you get very different pain points or challenges out of it. I've done less with InnerSource. I tried to do, I tried to help. I think I've spoken with Isabella a little bit about this. I tried to help some of the open source and InnerSource work inside of Microsoft by developing an organization that supported open source contributors from inside Microsoft. And that was, or open source contributors. of Microsoft from inside Microsoft, gave a space for people to come and talk through their pain points, which is also separate from how do you support

**[00:52:43] Sarah Novotny**：or how do you develop the culture of a community of InnerSource inside a company. But they're adjacent and it's difficult. It really ends up being one of those things that it. the people that are leading it have to really set the direction and have a clear vision for what they want to get out of it, what they can offer to people, how that can then be pitched to the leadership as a benefit to the company, and how all of that ends up working together to build a, to build.

**[00:53:22] Sarah Novotny**：a more robust company, a more robust set of of developers within the company and then ultimately, because it does in most cases come out to value for the value for the company in the output.

**[00:53:36] 主持人（未自报姓名）**：yeah yeah with within a source and yeah internal companies up in general, I suppose that's it's always got to be aligned to the to the objectives of the business right and. Yeah, being able to sell it through that lens is, uh, yeah, always beneficial. I think of course, yeah, open source becomes so much more complicated because the, the, the sort of, uh, the, the motivations are not as obviously like, you know, do fulfill this business objective. The, the, um, uh, the goals are, yeah, sex by community. people with different motivations for participating.

**[00:54:15] Sarah Novotny**：Yeah. You have another layer in open source, where sometimes you have a single strong driving company who wants something to create a strategy across the industry. And that's another weird space that you end up driving culture from. I'm curious, within the InnerSource community, I had so much fun reading the patterns descriptions that you all have posted, because I'm not as familiar with InnerSource perspective, as much as they overlap and intersect with sort of patterns from open source. How How do companies that are established and doing InnerSource well manage something like the 30-day warranty?

**[00:54:59] Sarah Novotny**：Do you have ongoing contributions? Is it more of a, and I suspect the answer may be that this is different per company, but do you have? projects that are open to contributions from across the company and it's still mostly run by the organization that owns it, or do you end up with large scale cross collaborations that underpin work for the whole of the company in the way, say, language does for an ecosystem or an infrastructure project for the industry? Does it end up working well? Does it end up, you know, are these patterns

**[00:55:44] Sarah Novotny**：something that we see them as established and working, but are they well widely adopted? Or are there singular, very effective companies at this point?

**[00:55:55] 主持人（未自报姓名）**：Yeah, I think as with anything complex like this, it depends, but yeah, you were talking about sort of platform level projects and the underpinning things and that does seem to be the sort of area that is a good place to start within InnerSource. Perhaps more so with more so on the on the tooling side rather than necessarily the the platform infrastructure in production, I think people are I think

**[00:56:35] 主持人（未自报姓名）**：Opening up a project contributions and collaborations is often seen as a risk. So So opening up maybe a tool that's just used for internal or a development tool or a CICD tool. These things are seen as less risky, which makes them better candidates for people to dip their toes in. And also we see a lot of different governance models across different organizations. Some have a really strong, like, you must do this to be in a source, whereas other companies have a much looser grassroots-based thing where it's vaguely encouraged, but it's up to local engineering management to sort this out.

**[00:57:20] 主持人（未自报姓名）**：And as always, there's trade-offs there, whether that's, you know, the... the more centralized model tends to have better success when you're trying to do an Intersoft project at a large scale, you know, across multiple org units, but then the grassroots one might create stronger communities and be more fit for purpose, fit for the people working on them, but then they struggle to scale beyond their org unit or their sort of sibling org units. Yeah.

**[00:57:49] Sarah Novotny**：is about jumped in with a 200-person org approximately, you use that warranty as a fallback position and then everybody kind of goes, oh yeah, yeah, yeah, we trust each other enough. So yeah, that seems reasonable. It is also interesting to see how scale plays into this. And the size of the organization and the size of the company and how far how far across how far flung Your contributors might be might also play play into this as well

**[00:58:24] 主持人（未自报姓名）**：Yeah, yeah, and then different org structures in terms of whether they're located in in one country or multiple countries And then you get all sorts of interesting transfer pricing problems, depending on the local tax laws. Whereas, yeah, even a very large company, if it's all located in one country, in one jurisdiction, then. Um It tends to be, you know, there's different barriers depending on the size, but the, um,

**[00:58:55] Sarah Novotny**：so the, the wide structure, the global globalized structure of it, which also leads to the globalized cultures of it, because how people are rewarded in different places ends up being, um, how people are rewarded for what types of work in what ways, um, is, is a is different within different countries, is different within a large company, within different organizations, and what is valued, again, becomes a problem, which goes right back to the whole point of to move fast, you have to grow trust. And right now, we have a tool that, we have a set of tools that right, really,

**[00:59:37] Sarah Novotny**：statistically, statistically pretty good stuff, but statistically speaking, pretty good stuff, but are not accountable for anything. And that lack of accountability. Um is is forgotten when we're sort of throwing things at each other which is undermining the human trust across across the organization So I will well across any organization. I will continue to argue that if we don't invest in the people and building that trust through human connection, through conversation, through helping each other, whether it's understanding something or sharing a load or explaining something, that that is the space

**[01:00:20] Sarah Novotny**：where you need to be investing in order to... make sure that these things can scale for the long term. I think the sort of proposition of the one human multi-billion dollar company or even multi-million dollar company is a very short view goal and that... while it sounds really lovely that I wouldn't have to talk to anyone else and make a million dollars, what happens when I get sick? What happens when my customers take on a dependency

**[01:01:02] Sarah Novotny**：for something that I built and I want to be on holiday? This is a lovely idea, but it is... But I think at this point, it is a sort of logical or extreme extension of the individualism of the United States that has forgotten that the only way that humans are particularly different or have gotten this complex is because we are really good at collaborating and working together. and if we don't continue to invest in that, then it's going to be a very strange and very

**[01:01:43] 主持人（未自报姓名）**：different place to live. Yeah, all comes down to humans. Yeah. Well, that was a fascinating conversation. Thank you so much, Sarah. Thank you, Tom, for tap dancing with me.
