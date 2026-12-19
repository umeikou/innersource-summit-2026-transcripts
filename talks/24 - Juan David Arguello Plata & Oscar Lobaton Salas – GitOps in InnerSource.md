# 24 · Juan David Arguello Plata & Oscar Lobaton Salas – GitOps in InnerSource

**全片位置**：08:57:03–09:19:45（全片时间轴）　|　**本段时长**：00:22:42　|　**说话人**：2 人

> 文内时间戳为**本段内相对时间**；全程时间戳见[全程逐字稿](../full-transcript/innersource-summit-2026-full-transcript.md)。

## 说话人

| 标签 | 名称 | 段数 | 发言时长 | 占比 |
|---|---|---|---|---|
| SPEAKER_1 | Juan David Arguello Plata | 165 | 10.8 分 | 56.3% |
| SPEAKER_0 | Oscar Lobaton Salas | 159 | 8.4 分 | 43.7% |

> 说话人为声纹聚类结果，标签顺序不代表出场顺序。

---

## 正文

**[00:00:06] Oscar Lobaton Salas**：OK, let's go. Good morning, afternoon, or good evening, depending wherever you are joining us from. Thank you for being here. Thanks for the presentation. We want to explore only one question in this talk. What happens when we take InnerSource beyond individual components and apply it to a whole platform foundation? I will start to explore the talk with the context and the problem of this talk, and then Juan will show how the architecture and the GitOps can collapse to address this problem. That's it. Juan, would you help me with the next slide, please?

**[00:00:52] Oscar Lobaton Salas**：Great. Let's start with a familiar ground, and it's a little basic, but it's necessary. With InnerSource, teams bring open source ways of working into their organizations. They make all libraries and documentations available for other teams to discover and use. Another team can adopt that word instead of building everything again, and they... also gain access to examples, conventions, and the most important decisions behind it. When something is missing, they can propose an improvement through a review, a pull request, the maintainer review, the change, and the project can evolve with contributions from outside of the original team. This is the core of InnerSource,

**[00:01:34] Oscar Lobaton Salas**：and that gives us a simple cycle. that is published, consumed, and contributed back. Keep that cycle in mind. Throughout this talk, we will keep the collaboration model and change the size of what we share. The next one, please, Juan.

**[00:01:56] Oscar Lobaton Salas**：The benefit goes beyond avoiding duplicate code. A shared project creates familiar ground, people start recognizing the same interfaces, examples, and ways of doing things. Imagine an engineer helping another team or moving from one team to another. They still need to learn the business because the local business will be different, but they already recognize part of the technical environment. because In most of the cases, the technical environment is very similar. They can spend less time rediscovering decisions and more time contributing. That is the very or the most important objective around the InnerSource in this kind of case scenarios.

**[00:02:40] Oscar Lobaton Salas**：We want to preserve that advantage as the things we share become a larger and more traditionally important. Continue on please.

**[00:02:51] Oscar Lobaton Salas**：Now, let's increase the scale. Imagine a group of companies. Each company has its own priorities, customers, themes, and operating content. Yet the familiar request arrives in every company. We need to build around a service behind that requests are many of the same needs, for example, identity networking, delivery, security,

**[00:03:16] Oscar Lobaton Salas**：maybe observability, each company needs autonomy. Obviously, it's necessary. The question is, how much of this foundation needs to be designed independently? Where does a work out decision create value? And where are we spending time solving the common problem again? These companies illustrate the situation. We want to discuss. Or, in this case, let's look at what happens when they all start assembling their platforms independently. Continue on, please.

**[00:03:54] Oscar Lobaton Salas**：Sharing components allows that it can leave significant or significant part of the work on the ocean. One company takes the shared modules, libraries, and documentation. It still connects the pieces, configured interfaces, and decides how the whole thing should operate. Another company uses many of the same pieces but makes different integration decisions. And a sure company could repeat the process over time, versions, integrations, and controls can diverge. an improvement made in one place. It may require additional work before another company can use it. So here is the gap.

**[00:04:38] Oscar Lobaton Salas**：We want to explore how this gap impacts and we share the pieces, but we still repeat the assembly. The assembly is a problem because we are repeating all things again in each company because our. or the companies harass, deparate, or insulate places. That assembly contains valuable engineering decisions. Could our decision become part of the reusable artifact to continue humblest?

**[00:05:10] Oscar Lobaton Salas**：That brings us to the central idea of this talk. What if we share how these capabilities fit together? as a starting foundation platform, that another team or company could adopt. We are not talking about only a code, a library, or a documentation. We are talking about a starting foundation. It's a bigger conception of the component. The contribution model. would still be familiar because it's published a version consuming and proposed improvements back. It is similar but the artifact would now include the composition.

**[00:05:53] Oscar Lobaton Salas**：In which is the composition, the relationships, conventions, and the integrations points that make the capabilities work together. We keep the collaboration and increase the scale. Continue, Pam, please.

**[00:06:08] Oscar Lobaton Salas**：We call that starting point an InnerSource landing zone. Disclaimer, this is a framing for the proposal rather than a name of the visual InnerSource pattern. But at the bottom, we have foundational capabilities such as identity networking and infrastructure that we talked before. About that, we add more... Capabilities, for example, delivery, observability, security controls, and the PADS teams used to build or request a service. The reusable article includes how these layers fit together, supported by a documentation, versions, and maintainers.

**[00:06:50] Oscar Lobaton Salas**：Each company can adopt a version and room instance because Obviously, we are trying to maintain the autonomous or the autonomous way the correlation between companies. And when a company develops an improvement that could help other adopters, it can contribute that company improvement back. Again, it's the same that way. We can come soon. We can adopt customized And obviously, we can contribute that improvement back. The foundation becomes something companies can evolve together while keeping their own operating or operational code.

**[00:07:36] Oscar Lobaton Salas**：Continue on, please.

**[00:07:39] Oscar Lobaton Salas**：Another question at this point.

**[00:07:43] Oscar Lobaton Salas**：Which one? What do you, what I mean? Does this mean every company has to work in exactly the same way? Obviously, the answer is no. Each company needs different things because each company has different needs. Companies can consume the same version of the shared foundation. Then each company adds its own configuration and extensions that could be... domains, infrastructure identifiers, local services, and other contextual requirements. Some changes belong locally, others are useful enough to propose upstream. Making that boundary explicit is one of the hardest parts of the design.

**[00:08:26] Oscar Lobaton Salas**：The previous talk, talking about the difficulty complex of the sharing... full solutions or solutions that have the biggest impact in the company. Without customization, it can probably become a collection of disconnected copies. It's probably a great problem related with this model. We also need to agree on ownership, support, and upgrades. Each company needs a clear way to adopt improvements. and its own piece.

**[00:09:02] Oscar Lobaton Salas**：Continue, please.

**[00:09:04] Oscar Lobaton Salas**：Okay, lastly.

**[00:09:08] Oscar Lobaton Salas**：This also creates interesting connections. To context engineering, a charity foundation captures stable knowledge, approved templates, conventions, and operational guidance. Engineer or AI agent also needs information about the task and the system right now. For example, which company are we working with? Which environment? Which template applies? Now, at the current observation, the deployment is still progressing. The appropriate next actions may be to wait.

**[00:09:42] Oscar Lobaton Salas**：Fresh evidence shows that the deforming is healthy. The next action can change to verify the health. In this way, this model improves the way that we can explore or use the context from the different instance, in this case, components. That is the connection. Reusable model, select for a specific task and combine with fresh evidence. Continue, one, please.

**[00:10:11] Juan David Arguello Plata**：Okay, Oscar, thank you very much for the introduction. I think that I will take it from here, right?

**[00:10:19] Juan David Arguello Plata**：Okay, guys, well. As Oscar has introduced us about some concepts regarding the contribution and the philosophy on behalf of the InnerSource Commons that we have worked with, from the technical perspective we can see that InnerSource can work also as an internal registry. something similar that we have seen from the perspective of PyP, Maven, and NPM, where we basically share the same libraries, templates, services, and that are basically consumed by different teams or even different companies that, as Oscar has told us, they can't

**[00:10:57] Juan David Arguello Plata**：contribute back whenever a feature request is seen or even a vulnerability appears to be patched.

**[00:11:07] Juan David Arguello Plata**：There are also different maturity levels that each company is trying to keep up. On the bottom, we have DevOps and Dora, which can be seen as the foundation of everything, where every team can basically create their own automations and measure their performance. and from the business perspective the gains that our platforms and products are gaining in terms of productivity. Then we can see the InnerSource level where we basically provide

**[00:11:42] Juan David Arguello Plata**：abstractions and centralization points where every of our products and internal components and libraries can be shared together. Then... And next level can be seen as GitOps, where we basically provide different releases, operations like Blueprint and Canary, which also makes the foundation of platforms. As I've said, as I've mentioned before, every company has their own maturity levels, right? They're basically trying to keep its space up and repeating the same mistakes in the process over and over again. And so this was like the foundation of this talk, like how can we make it like a blueprint

**[00:12:27] Juan David Arguello Plata**：where every company can work together to provide the same foundation. achieve an unexpected maturity level.

**[00:12:36] Juan David Arguello Plata**：And from that perspective, we can understand or start by understanding the different modules that from the infrastructure perspective are trying to be governed. For instance, let's start with Terraform or OpenSOFU, which... You know that from an infrastructure perspective, it can be separated into different layers. For instance, networking, identity, virtual machines, Kubernetes cluster and DNS. Or even seen from another perspective, a product can be seen as a building. Where every floor of the building is basically a layer, a terraform layer, where every floor has their own. their own components like main.tf, outputs.tf, and that kind of stuff.

**[00:13:22] Juan David Arguello Plata**：And looking from the business perspective, every product from our company and every internal platform can be seen as a specific building, which basically creates that a broader perspective from these. this view. If we take one specific building and see the perspective from the penthouse,

**[00:13:45] Juan David Arguello Plata**：we may have access to the Kubernetes cluster. I know that most of you are familiar and see that Kubernetes is like an orchestration layer for containers or pods, but Kubernetes can also be extended through different plugins, through Helm charts, that can basically... model our platform or our products through different extensions like crossplane for platform engineering or open cost to understand the internal cost of our infrastructure, section for our DevOps strategies, or even open telemetry and Prometheus to name a few regarding our super viability of our products. Every Helm chart can be also.

**[00:14:28] Juan David Arguello Plata**：an InnerSource asset that can extend the functionality of our products.

**[00:14:33] Juan David Arguello Plata**：And from this side, we have basically from our registry terraform models and Helm charts as individual pieces that together may create that specific product. However, these pieces by themselves are not enough to create or manage or even govern of all products. or even a whole strategy, like a DevOps strategy or a platform strategy that is repeated inside of each company. And here is where KEDOPS stands out as a possible solution for this problem. KEDOPS is basically, as Oscar has told you, from

**[00:15:10] Juan David Arguello Plata**：from the theory perspective, it is made from two different perspectives. The desired state and the actual state. The actual state is basically the current resources and configurations that we have for our product itself. And the desired state is everything that we want to include to update the state of the product in order to fulfill a new goal for our customers or for our users. And everything is governed through a pull request. For instance, we may have an internal developer platform in case for platform engineering where

**[00:15:49] Juan David Arguello Plata**：we basically can change the desired state by basically fulfilling a form to basically tell the desired state that we want, for instance, a new resource like a database or a virtual machine or something like that. Once we create that specific form within our platform engineering strategy, it will be translated into a pull request that once it is accepted, then the desired state will change and tools like ArboCD of logs will take this desired state and start a conciliation process to basically update the actual state. It can be done through a portal or even a CLI where our developers basically ask for the new infrastructure with comments in the terminal

**[00:16:30] Juan David Arguello Plata**：or even through a YAML request where we basically, through a specific YAML file, define the specific instructions of what we want to update or even coding edges where we basically take codex and other harnesses So basically. in natural language instruct what needs to be provisioned for our new desired state. translated into a pull request that once approved, it will basically update the actual state.

**[00:16:59] Juan David Arguello Plata**：GitOps is also pretty useful to enforce compliance rules. We may have a repository where our cybersecurity teams, infrastructure teams, architecture teams, may be able to basically version the specific compliance rules and that they then will be enforced into every specific project of each of our companies. If we make Suunto a specific product, for instance, We may have the definitions of the different tools and configurations that are needed in in order to enforce both observability and security practices and it is enforced and it can be a force to govern every application of every company that we have from the same repository perspective.

**[00:17:40] Juan David Arguello Plata**：It can even be useful to basically govern our agentic marketplaces and our agentic strategies. We can make products that basically are based on agents, skills, and MCP servers, already versioned. If we want to For instance, provision a new agent into our ecosystem. We basically update it into the specific repository, and then by approving a specific pull request, Argo CD will enforce it in the form, for instance, of kagen, kmscp, or agent gateway, and then provision new agents, new skills, or even update it through that specific version. In summary, GitOps can be seen and perceived as the heart of our platform.

**[00:18:23] Juan David Arguello Plata**：It also enforces compliance everywhere and it can be the heart of our AI strategy. However, as a high overview, we can see that it can be configured for a specific product or a specific use case. So how can we customize the platform's experience? we basically need to change the product perspective and to create a blueprint on a specific framework that every company or every team can use and configure based on their needs, right? So we can see it as the next kind of experience. We can basically have one repository. containing the blueprint that we have the specific configuration and packages.

**[00:19:09] Juan David Arguello Plata**：And another repository using Q-Stomize, which is a cloud-native tool from the cloud-native ecosystem to basically configure and change a Q-Stomized experience that we need to replicate the product with our specific needs from our teams and companies.

**[00:19:27] Juan David Arguello Plata**：So, from the framework perspective, we are basically proposing a different change, right? And we are also, while we're talking about a holding group with different people and different teams and companies, we are also classifying each person. into a maintainer group, Trusted Committer group, and contributor. Everyone has their specific responsibility, either per product or per framework. The maintainer has the main responsibility from the framework perspective, while the Trusted Committer is mainly responsible. for the product. So when an incident occurs, for instance, the Trusted Committer is the first

**[00:20:09] Juan David Arguello Plata**：person that should be called because he or she is the main face of the specific implementation. And the maintainer and the contributor are basically

**[00:20:21] Juan David Arguello Plata**：be there for help, but are not the main responsible of that specific use cases. That is a suggestion based on our experience.

**[00:20:34] Juan David Arguello Plata**：And regarding the specific metrics and to measure if the strategies would be successful or not, there are different groups of metrics that we can, that we're proposing. for instance which companies are implementing the solution. You know that the InnerSource strategy success is based on the coverage of every solution and every library and template and every artifact that we're basically releasing on our InnerSource strategy. So we need to understand the coverage per company and per team. Also, So, we need to measure the health status of each product, how much contributions are made

**[00:21:15] Juan David Arguello Plata**：over time and by whom, how many maintainers from every other company through our shared resource have been doing, how many trusted commuters we have in this ecosystem, how many contributors. and from the business perspective, what are the gains regarding, for instance, in lead time, in the mean time to remediation, in case, for instance, for example, in incidents. How much time does our team need regarding solving a specific issue? And another group of metrics that are very important are the feedback loop that every assets it requires, for instance, how many open issues are there, how much time

**[00:21:58] Juan David Arguello Plata**：those are teams and maintainers are taking to respond to a specific issue and to address a specific challenge. In summary, there's a lot of things that need to be measured, but this is a little overview of all of them. And well, thank you all for your time, and thank you for joining us for this session. And it was a pleasure to be with you today.
