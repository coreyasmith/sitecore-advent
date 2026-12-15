---
title: "How Close Can You Actually Get to Sovereignty with SitecoreAI? A Field Guide for International Enterprises"
author: "Andreas Kölle"
pubDate: 2026-12-15T00:00:00-05:00
description: "A field guide to how much regional control you can keep on SitecoreAI, and where you must give it up."
authorImage: "@/assets/authors/andreas-koelle.jpg"
authorUrl: "https://www.linkedin.com/in/andreas-koelle/"
socialImage: "./social.png"
---

![How Close Can You Actually Get to Sovereignty with SitecoreAI?](./hero.png)

A while back, I sat down with the CTO of a large international enterprise with operations in Europe, Canada, and Latin America. The question on the table was whether SitecoreAI could serve as the platform for a global content and personalization program. Behind the question was something harder. The organization had committed, in writing and across markets, to a digital sovereignty posture that excluded U.S.-controlled platforms for certain regulated workloads. She wanted a straight answer, not a sales pitch.

The temptation in that situation is to find a reason the question does not apply. Azure region selection, the EU Data Boundary, the product roadmap: all real, none of them an answer to what was actually asked.

The structural fact comes first. SitecoreAI as pure SaaS on Azure, powered by Azure OpenAI, operated by a U.S. vendor, cannot deliver full sovereignty. That is a description of the ownership structure of every component in the stack, not a product criticism.

The question worth spending this article on is a different one. How close can smart design decisions actually get? For some teams, closer than expected. For others, not close enough. For most, the answer sits in a space that requires real design work.

## What Sovereignty Actually Means

Sovereignty is a spectrum. Most of the confusion in enterprise discussions comes from treating it as binary.

Three dimensions matter.

**Data sovereignty** concerns where data lives and which legal jurisdictions can compel access to it. Most organizations reduce it to hosting region selection. Jurisdiction follows ownership, not just storage. The U.S. CLOUD Act of 2018 (Clarifying Lawful Overseas Use of Data Act) demonstrated that U.S. providers can be compelled to disclose data regardless of where their servers sit.

**Operational sovereignty** concerns who controls the system day to day: who approves updates, who has access to production, who decides maintenance windows, who holds the cryptographic keys. A platform you cannot operate without the vendor has limited operational sovereignty by definition. Procurement reads the SLA, architects read the operational model, and they end up with different answers.

**Platform sovereignty** concerns the freedom to leave: how much of what you built is tied to proprietary vendor structures, how much could be migrated if you had to, how much institutional knowledge sits with the vendor versus with your team. In the long run this dimension matters most, and it is the one most consistently underestimated at procurement time.

Any organization that chooses SaaS is accepting trade-offs across these three dimensions. The design question is which.

## The Structural Limits of SitecoreAI

SitecoreAI operates within structural conditions no configuration will remove. Naming them openly is the only sound basis for what follows.

Sitecore was founded in 2001 in Denmark, spun off from the systems integration company Pentia A/S that the founders had launched in 1998 ([company history](https://sitecore.com/company/sitecore-story)). The holding entity remains Danish, Sitecore A/S. The operational center and executive leadership moved to San Francisco years ago, and the company is subject to U.S. law in its day-to-day operations. In sovereignty discussions, operational reality matters more than legal heritage.

SitecoreAI runs on Microsoft Azure. Microsoft is a U.S. corporation. The AI capabilities within SitecoreAI are powered by Azure OpenAI. OpenAI is a U.S. company. Whether the model endpoint responds from Europe or North America does not change ownership.

Why does this matter in practice? Anton Carniaux, Director of Public and Legal Affairs at Microsoft France, was asked under oath before a French Senate inquiry on June 10, 2025, whether he could guarantee that data of French citizens held in the EU cloud would never be transferred to U.S. authorities without France's explicit permission. His answer: "Non, je ne peux pas le garantir." No, I cannot guarantee that.

This creates tension with GDPR Article 48, which states that third-country court orders or administrative decisions requiring data transfers are only recognized or enforceable under EU law when based on an international agreement, such as a mutual legal assistance treaty. A CLOUD Act warrant served on a U.S. vendor does not qualify. European enterprises using U.S.-controlled platforms can face situations where complying with U.S. law would conflict with EU law. There is no clean path through that conflict.

What this means in practice: full data sovereignty is not available with SitecoreAI. Full operational sovereignty is not available either. Platform sovereignty is partially achievable through composable architecture.

The context has sharpened over the past year. Salesforce acquired Informatica. Contentful pushed into agentic infrastructure. The broader MarTech stack consolidated further around U.S. hyperscalers. In June 2026, Anthropic complied with a U.S. Commerce Department export control directive that required suspending access to Claude Fable 5 and Mythos 5 for any foreign national, inside or outside the United States. Because Anthropic could not segment access by nationality operationally, the company disabled both models for all customers for nineteen days before access was restored ([Anthropic's statement](https://www.anthropic.com/news/fable-mythos-access)). For teams that had built workflows on these models, the lesson was concrete: geopolitical events can cut off AI services your organization depends on with hours of notice.

## The Levers That Still Have an Impact

Within these limits, there is more design space than most teams assume. Six decisions matter most.

### Azure region selection under data boundary frameworks

Microsoft operates the EU Data Boundary, committing that services and customer data for European customers stay within EU and EFTA regions. For other jurisdictions, equivalent protections come through different mechanisms: SCCs with contractual data residency commitments, national cloud certifications like SecNumCloud in France, or sovereign cloud offerings negotiated per market.

For SitecoreAI, region selection anchors deployments in jurisdictions aligned with the primary market. The trade-off is maturity. Not every Azure region supports every SitecoreAI feature at the same level, and some newer AI capabilities roll out first in U.S. regions. You trade feature currency for jurisdictional alignment.

### Frontend decoupling as a sovereignty lever

Composable architecture reduces the sovereignty footprint on content delivery. The headless rendering layer can run outside Azure, on European CDN providers, sovereign cloud offerings, or self-hosted edge infrastructure. The content and personalization logic still originates from SitecoreAI, but the delivery layer that touches the end user can be placed under full enterprise control.

What decoupling does not move is the central platform services. Identity is the clearest example. In a conversation I had with a Sitecore product manager on this topic, she confirmed what architects I work with have been describing: the authoring identity graph, the admin access layer, and the API tokens that connect the frontend to Sitecore all resolve against vendor-controlled infrastructure. This is not something you configure your way out of.

Identity is one example of a category. Other central modules that any SitecoreAI deployment calls into (content APIs, personalization decisioning, agent orchestration, telemetry pipelines) sit in the same structural position, though the exact scope varies by feature and release. For a design review, the useful move is to list the central services your use case actually depends on, mark which of them run in vendor-controlled infrastructure, and treat that list as the boundary of what decoupling can achieve. Decoupling reduces your sovereignty footprint at the edge. It does not touch the core.

### Reducing external data exposure within SitecoreAI features

Not every AI feature requires the same data exposure. Some operate on metadata only, some on content excerpts, some on the full content tree. Feature by feature, you can decide which to enable based on content sensitivity. Most implementations treat this too coarsely.

A related point of discipline: once you commit to SitecoreAI as your active AI platform, meaningful analytics on AI-mediated interactions cannot sensibly stay outside the vendor ecosystem. The data flows that feed personalization, agent decisions, and content optimization are too intertwined with the platform to be fully externalized. Teams that want AI-powered experiences and fully external analytics are asking for two incompatible things.

### Bring your own LLM through custom implementation

Sitecore has announced "bring your own LLM" as a planned capability, with no release date yet. Teams that need AI independence today can build it themselves.

Instead of consuming AI through Sitecore's built-in Azure OpenAI integration, you build the integration against a model and provider of your choice. For European enterprises, Mistral is often the first candidate: hosted in the EU under French jurisdiction, with enterprise-focused models that perform well in independent benchmarks.

The picture as of mid-2026 is more complicated. Microsoft and Mistral announced an expanded strategic partnership on July 21, 2026, with Mistral's models now available through Microsoft Foundry, Copilot Studio, and Azure Local, including fully disconnected deployments ([Microsoft announcement coverage](https://www.cio.com/article/4199721/microsoft-doubles-down-on-sovereign-ai-with-expanded-mistral-partnership.html)). The deployment flexibility is real. So is the critique. Jean-Luc Mélenchon publicly called the partnership "the exact opposite of what should be done in terms of sovereign AI," and the term "sovereignty washing" has entered the French discussion around the deal ([Cybernews coverage](https://cybernews.com/ai-news/microsoft-mistral-partnership/)).

My own read: for an architect designing a sovereignty posture, Mistral through Microsoft Foundry is not the same profile as Mistral self-hosted on sovereign cloud. If European sovereignty is a hard requirement, the Foundry route reduces convenience without removing the U.S. dependency. Cleaner alternatives include open-weight models like Mixtral or Meta's Llama deployed on sovereign cloud or self-hosted infrastructure. Content stays in Sitecore, AI capabilities run through your middleware, data flow stays under your control.

This architectural choice can be the deciding factor in whether SitecoreAI gets adopted at all. For many organizations, taking on development and maintenance is a reasonable price for converting a structural U.S. dependency into a controllable architectural choice.

### Content ownership through structural redundancy

Content that only exists inside the vendor system is content you do not fully own. The concrete pattern that works: Git-based versioning for structured items, scheduled JSON exports of the content tree to enterprise-controlled storage, and a documented export schema portable to at least one other DXP in the shortlist. One client I worked with ran a quarterly "exit drill" where the team restored a representative content subset into a staging environment on a different platform, just to prove the export was actually usable. Nothing about this prevents using SitecoreAI as the primary editing environment. It changes the exit position without changing the daily workflow.

### Contractual reinforcement

Technical measures work best alongside contractual commitments. The clauses that actually move your sovereignty position: a Data Processing Addendum with named sub-processors and a notification period before changes, audit rights with reasonable notice, breach notification timelines measured in hours and not business days, and transition assistance clauses that commit the vendor to a specific scope and timeline of exit support. Standard enterprise agreements are a starting point. Teams that treat the contract as part of the sovereignty architecture consistently get stronger positions.

## International Perspective

These levers do not have equal weight in every jurisdiction. Four regions make the point concrete.

**France** has one of the most developed sovereign cloud doctrines in Europe, formalized through SecNumCloud and reinforced by the national cloud strategy. Public sector and critical-infrastructure organizations face explicit guidance to avoid U.S.-controlled platforms for sensitive workloads. The Carniaux testimony cited earlier was part of this policy environment. For French deployments, the question is often which workloads qualify, not whether to use SitecoreAI at all.

**Canada** has moved sovereignty from policy to procurement reality. Quebec's Law 25, fully in force since September 22, 2024, introduced strict consent, breach notification, and cross-border transfer rules beyond PIPEDA. Most consequential for AI deployments: Law 25 requires a documented Privacy Impact Assessment before personal information is communicated outside Quebec. Deploying a U.S.-hosted AI service for Quebec customers triggers this assessment as a matter of course. The bring-your-own-LLM lever and Azure region selection in Canadian regions move from optional to structurally central.

**Brazil** and the wider Latin American region sit under the LGPD (Lei Geral de Proteção de Dados), in force since 2020 and modeled closely on GDPR. International transfers require either an adequacy decision, SCCs, or explicit consent, and Brazil has no adequacy decision for the U.S. SitecoreAI does not currently offer hosting in Brazilian Azure regions ([Sitecore KB on supported regions](https://support.sitecore.com/kb?id=kb_article_view&sysparm_article=KB0206155)), which means the Azure-region lever is not available here. For enterprises serving Brazilian customers, the sovereignty posture has to be built around the other levers: bring-your-own-LLM running on a provider with Brazilian presence, documented export routines for content ownership, and SCCs with contractually anchored data handling commitments. This is the clearest example of a region where SitecoreAI can be used but the design work falls more heavily on the architect.

**The United States** is no longer a sovereignty-free zone for its own organizations. State-level regulations like California's CCPA and CPRA, Virginia's CDPA, and Colorado's CPA create a patchwork even U.S. teams must navigate. The emerging debate around U.S. vendor concentration, particularly in AI, means U.S. customers now ask sovereignty questions about their own stacks.

The common thread: single-region thinking does not work for multi-regional organizations. Intelligent sovereignty architecture requires mapping the levers against the actual operational geography.

## The Decision Framework

Four questions help teams navigate the design space.

**Which sovereignty dimension is non-negotiable?** A B2C marketing site has different requirements than a healthcare patient portal. Naming the non-negotiable dimension early determines which levers move to the top and which trade-offs are even on the table.

**Which SitecoreAI features are indispensable?** Mapping indispensable features against their sovereignty profile tells you quickly whether the use case fits as scoped, or whether it needs scoping differently.

**Where are you willing to make trade-offs?** Operational speed for data sovereignty. Feature breadth for platform independence. Cost for contractual position. Making these visible at design time prevents them from becoming surprises at operational time.

**What exit options do you need?** Platform sovereignty includes the ability to leave. Teams that treat exit as theoretical rarely build the architectural redundancy that makes exit practical.

The answers produce a sovereignty posture specific to your organization. The purpose is to make the answer visible, defensible, and reviewable as circumstances change.

## Closing

The answer to the CTO was a mapping. For Latin American operations, where no Azure region is available for SitecoreAI, the design centered on a bring-your-own-LLM setup running on a provider with Brazilian hosting, combined with contractual LGPD alignment and documented export routines, producing a sovereignty posture her legal team could sign off on. For Canadian regulated workloads, Azure region selection in Canada Central combined with a bring-your-own-LLM path on sovereign cloud deployment handled the Law 25 cross-border transfer question. For European marketing content, EU Data Boundary alignment and frontend decoupling delivered what she needed.

The platform question stopped being binary. It became a design problem to be solved per workload and per region.

That is the field guide this article tries to be: a set of levers, a short map of regions, and a framework that lets enterprise architects translate sovereignty requirements into platform decisions.

Sovereignty with SitecoreAI is a design problem your team solves, or declines to solve, depending on what your organization actually needs. A good decision today is one that stays defensible as the strategic situation evolves.

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <a href="https://www.linkedin.com/in/andreas-koelle/" target="_blank">Andreas</a> is Managing Director of <a href="https://www.diagema.de/" target="_blank">Diagema</a>, a boutique consultancy for CMS, Digital Experience Platforms, E-commerce and AI-Topics based in Germany. He is a <a href="https://mvp.sitecore.com/en/Directory/Profile?id=e7e4df6ca5ee4a9ccc9808dd5b1ac4f6" target="_blank">3x Sitecore MVP (2024, 2025, 2026)</a> and a board member of <a href="https://www.sitecore-usergroup.de/" target="_blank">SUGDE, the Sitecore Usergroup Germany</a>, where he helps organize meetups for the German-speaking Sitecore community. Based near Stuttgart, Germany.
</aside>
<!-- markdownlint-enable MD033 -->
