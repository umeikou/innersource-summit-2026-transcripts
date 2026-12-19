# 02 · Yuji Sanada – Hidden Barriers to InnerSource

**全片位置**：00:29:42–00:48:37（全片时间轴）　|　**本段时长**：00:18:56　|　**说话人**：1 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_0 | Yuji Sanada（三菱电机） | 218 | 13.9 分 | 100.0% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:05] Yuji Sanada（三菱电机）**：I'm Yuji Sanada from Mitsubishi Electric Corporation.

**[00:00:10] Yuji Sanada（三菱电机）**：Today, I will share what we learned as InnerSource group across our group companies and what we found behind the barriers to knowledge sharing.

**[00:00:24] Yuji Sanada（三菱电机）**：First, let me briefly introduce myself. I started my career at another company, where I developed software for digital TVs and worked on Chromium open source community for HBB TV. After joining Mitsubishi Electric, I worked on AOSP, AI video analysis, and technical data research.

**[00:00:51] Yuji Sanada（三菱电机）**：Today, I'm a senior manager in the strategy planning group, working on open source and InnerSource strategy across the group companies.

**[00:01:04] Yuji Sanada（三菱电机）**：At Mitsubishi Electric, OSPO means the open source and InnerSource program office. I started as a software engineer, but today, I work on company-wide strategy, so I have seen both sides of this story.

**[00:01:25] Yuji Sanada（三菱电机）**：So this story started at InnerSource Summit 2025. Last year, our OSPO head, Mr. Oidate, presented the InnerSource value co-creation model, which we call IVCM. It has three layers. Implementation sharing is about source code. Approach sharing is about useful methods and ways of working.

**[00:01:57] Yuji Sanada（三菱电机）**：And challenge sharing makes common business or engineering problems visible.

**[00:02:04] Yuji Sanada（三菱电机）**：The main idea is simple. Even when we cannot reuse source code, we can still create value. by sharing useful approaches and learning from common challenges.

**[00:02:21] Yuji Sanada（三菱电机）**：In the same 2025 presentation, we also introduced a system for helping engineers find and use shared knowledge.

**[00:02:34] Yuji Sanada（三菱电机）**：Useful knowledge was spread across many repositories, including source code, issues, requests. and documents.

**[00:02:48] Yuji Sanada（三菱电机）**：At that time, GitHub Copilot spaces could use only one repository as its lag target. To solve this, we developed a crawler that collects information from those repositories on our schedule.

**[00:03:07] Yuji Sanada（三菱电机）**：It stores the collected information in one aggregated repository. Engineers could then ask questions through Copilot and get answers based on the knowledge in the repository.

**[00:03:22] Yuji Sanada（三菱电机）**：This makes stored knowledge easier to find and reuse. At the same time, Our InnerSource activity was growing across the group companies.

**[00:03:38] Yuji Sanada（三菱电机）**：Now let me show you how far the activity has grown. As of November 12th, our community had more than 4,000 members, and GitHub-based platform 2,000 users and over 1,000 repositories. The activity started with early adapters. Over time, it expanded to business unit and group companies.

**[00:04:14] Yuji Sanada（三菱电机）**：So InnerSource was becoming a group company's wide activity.

**[00:04:21] Yuji Sanada（三菱电机）**：As activity grew, we expected more knowledge to become visible across the group companies. But that did not happen as much as we expected.

**[00:04:39] Yuji Sanada（三菱电机）**：So we had made shared knowledge easier to use. We also had a growing community and a program built for sharing.

**[00:04:51] Yuji Sanada（三菱电机）**：What we learned was that being able to share and sharing in practice are two different things. Only some knowledge became visible.

**[00:05:05] Yuji Sanada（三菱电机）**：we saw the same pattern across the source code, documents, designs, and know-how. So our next challenge was to turn gluing participation into knowledge flow across organizational boundaries.

**[00:05:23] Yuji Sanada（三菱电机）**：We saw this not only a gap, but also an opportunity.

**[00:05:29] Yuji Sanada（三菱电机）**：To explore that opportunity, we stepped back and looked at our company as a whole.

**[00:05:40] Yuji Sanada（三菱电机）**：So Mitsubishi Electric works in 12 business fields, from space systems to home appliance.

**[00:05:51] Yuji Sanada（三菱电机）**：Each field has its own products, technologies, customers, and knowledge. This diversity gives us many possible connections. Knowledge from one field may help another, and combining that, knowledge may create new value.

**[00:06:13] Yuji Sanada（三菱电机）**：A conglomerate can be more than a group of business. It can become a knowledge network.

**[00:06:23] Yuji Sanada（三菱电机）**：The connection shown here are our vision, not where we are today.

**[00:06:29] Yuji Sanada（三菱电机）**：In other words, Knowledge Flow can turn the diversity of a conglomerate into a competitive advantage. To make this vision real, Knowledge needs a clear path from one part of the company to another.

**[00:06:49] Yuji Sanada（三菱电机）**：That path is what I will show next.

**[00:06:55] Yuji Sanada（三菱电机）**：This is a knowledge sharing pipeline.

**[00:06:59] Yuji Sanada（三菱电机）**：It applies to code, designs, documents, and know-how. It shows what happens before. People can share that knowledge.

**[00:07:13] Yuji Sanada（三菱电机）**：The first step is review. People need to know which rules apply. and who they need to ask.

**[00:07:23] Yuji Sanada（三菱电机）**：The next step is decide.

**[00:07:27] Yuji Sanada（三菱电机）**：People need to know who can make the decision, what can be shared, and under what conditions.

**[00:07:37] Yuji Sanada（三菱电机）**：Depending on the case, the information owner, managers, or people from legal or legal... IP or security may take part.

**[00:07:50] Yuji Sanada（三菱电机）**：The path is not always the same, and it does not always go through the engineer's direct manager.

**[00:07:59] Yuji Sanada（三菱电机）**：Knowledge flow only when the organization can review and decide.

**[00:08:06] Yuji Sanada（三菱电机）**：So what makes these two steps so difficult?

**[00:08:14] Yuji Sanada（三菱电机）**：So, what we found was not one single barrier. Several conditions were working together.

**[00:08:23] Yuji Sanada（三菱电机）**：On the left, we have organizational systems, which means rules, laws, and decision paths.

**[00:08:34] Yuji Sanada（三菱电机）**：People may not know what they can share. The person... who can decide maybe in another part of the company, and the review may have many layers.

**[00:08:48] Yuji Sanada（三菱电机）**：On the right, we have people and practice, which means experience, support, and confidence.

**[00:09:00] Yuji Sanada（三菱电机）**：People may have limited experience with sharing. and they may not know whom to ask. So in this way, they want to share. They may stop because the risks are unclear.

**[00:09:19] Yuji Sanada（三菱电机）**：When these conditions come together, keeping knowledge inside feels safer, while sharing feels like extra work. This means the conditions around people also influence their decisions. So if we want a different result, we need to work on both sides.

**[00:09:46] Yuji Sanada（三菱电机）**：the two sides need different approaches and change happens on different time scales.

**[00:09:56] Yuji Sanada（三菱电机）**：For organizational systems, we need clear rules, roles, and decision paths. We also need simpler review and contract processes.

**[00:10:10] Yuji Sanada（三菱电机）**：We have made progress with our internal rules, and we are also preparing useful guidance on customer contracts, including copyright issues.

**[00:10:25] Yuji Sanada（三菱电机）**：Changing to company-wide rules takes time because they affect many parts of the company. We need to check them. carefully and make sure they do not conflict with other rules. We also work with senior business leaders and specialist groups such as legal and IP.

**[00:10:51] Yuji Sanada（三菱电机）**：Changes in people and practice can happen faster.

**[00:10:58] Yuji Sanada（三菱电机）**：Communities and events help people learn by doing, while tools help them find the knowledge and people outside their group.

**[00:11:13] Yuji Sanada（三菱电机）**：As both sides improve, sharing can become part of the daily work rather than extra work. So while we continue our long-term work on rules, we are also creating tools that people can use now. One of those tools is InnerSource Regular.

**[00:11:40] Yuji Sanada（三菱电机）**：The AI systems I showed earlier helps engineers use shared knowledge,

**[00:11:47] Yuji Sanada（三菱电机）**：but it does not show them the full picture of what exists across the group company. With almost 1,000 repositories, how can an engineer find the right one?

**[00:12:03] Yuji Sanada（三菱电机）**：Another group may be using a similar technology or solving the same kind of problem, but the two groups may not know about each other. So we built an InnerSource radar, which places repositories in a 3D space.

**[00:12:28] Yuji Sanada（三菱电机）**：Each point is a repository.

**[00:12:32] Yuji Sanada（三菱电机）**：Engineers can move from the full map to one repository and see its connections.

**[00:12:41] Yuji Sanada（三菱电机）**：The current version mainly uses the programming language metadata, but we plan to include information from readme files and other sources later. This makes related repositories easier to find across the organizational boundaries.

**[00:13:00] Yuji Sanada（三菱电机）**：It may lead to use decision or joint development.

**[00:13:09] Yuji Sanada（三菱电机）**：And InnerSource Radar also has a collaboration map.

**[00:13:14] Yuji Sanada（三菱电机）**：It uses pull request reviews to show connections between people.

**[00:13:21] Yuji Sanada（三菱电机）**：Each point is one person. And each line shows who reviewed the full pull requests.

**[00:13:30] Yuji Sanada（三菱电机）**：An organization chart cannot show these working relationship, but this map can. It shows who connects different groups, where reviews are active and where connections are still limited. So one view shows how close the repositories are, while the other shows how people are See you next week.

**[00:14:00] Yuji Sanada（三菱电机）**：Together, they help engineers find both knowledge and people.

**[00:14:10] Yuji Sanada（三菱电机）**：So, InnerSource Leader is one example of how our OSPO creates opportunities for co-creation. The people involved include engineers and committees and senior business leaders and people from legal IP and security. The OSPOR connects these groups. But we do not make every rule or risk decision by ourselves.

**[00:14:40] Yuji Sanada（三菱电机）**：We create chances for people to work together.

**[00:14:46] Yuji Sanada（三菱电机）**：We also listen to people in the field and bring common issues to the manager for groups that can help.

**[00:14:57] Yuji Sanada（三菱电机）**：This can lead to guidance that people can use. Sometimes, Ospo creates it, while in other cases, we work with legal IP or another group. So our Ospo acts as a hub for cooperation and for improving the conditions for sharing.

**[00:15:26] Yuji Sanada（三菱电机）**：When these activities come together, they create this cycle.

**[00:15:33] Yuji Sanada（三菱电机）**：First, people capture code, documents, and design, and this lessons in repositories.

**[00:15:44] Yuji Sanada（三菱电机）**：Before that knowledge becomes available across the company, The organization reviews it and decides the sharing conditions.

**[00:15:56] Yuji Sanada（三菱电机）**：After it is shared, engineers can use AI and tools such as the InnerSource radar to find the knowledge and people across the group company.

**[00:16:13] Yuji Sanada（三菱电机）**：They may reuse the knowledge. adapt it to a new context, or work with others to create something new.

**[00:16:25] Yuji Sanada（三菱电机）**：When that works creates new knowledge, it can go back into the repository.

**[00:16:32] Yuji Sanada（三菱电机）**：So the next type start with more knowledge than before.

**[00:16:38] Yuji Sanada（三菱电机）**：This is the future we are working toward.

**[00:16:42] Yuji Sanada（三菱电机）**：InnerSource groups when this cycle crosses organizational boundaries rather than depending on only a few people. The OSPO helps keep the cycle moving by connecting people and improving the conditions for sharing.

**[00:17:05] Yuji Sanada（三菱电机）**：So, I would like to close with a quote from Edward Deming. A bad system will beat a good person every time.

**[00:17:17] Yuji Sanada（三菱电机）**：This does not mean that our company has a bad system. It means that asking people to try harder is not enough.

**[00:17:27] Yuji Sanada（三菱电机）**：When engineers hesitate to share, we need to look at what is around them, including the rules, decision path, experience, and what feels safer in daily work. If we can make those conditions visible, we can start to change them.

**[00:17:54] Yuji Sanada（三菱电机）**：Our promise is to share what we learn, learn from others, and use that learning to change our organization.

**[00:18:05] Yuji Sanada（三菱电机）**：We cannot do this alone, which is why the InnerSource Commons community is important to us.

**[00:18:14] Yuji Sanada（三菱电机）**：By learning together, we can make knowledge flow.

**[00:18:21] Yuji Sanada（三菱电机）**：So thank you very much for listening. I would be happy to hear about the barriers in your company and what you are doing to change them. So please feel free to contact me on LinkedIn. Thank you very much.
