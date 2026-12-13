---
title: "Building a Sitecore Center of Excellence Without Building a Bureaucracy"
author: "Ken Lorence"
pubDate: 2026-12-13T00:00:00-05:00
description: "How to stand up a Sitecore Center of Excellence that enables your teams instead of slowing them down."
authorImage: "@/assets/authors/ken-lorence.jpg"
authorUrl: "https://www.linkedin.com/in/kennethlorence/"
socialImage: "./social.png"
---

![Building a Sitecore Center of Excellence Without Building a Bureaucracy](./hero.jpg)

I have been in enough Sitecore kickoff meetings to recognize the moment. Someone—usually from governance or IT leadership—says "we should set up a Center of Excellence," and the room splits into two camps. Half the people nod gravely, as if something important has just been decided. The other half shift in their seats, thinking: *great, another committee that will slow me down*.

Both reactions are reasonable. The problem is that "Center of Excellence" has become one of those phrases that means everything and nothing—right up there with "synergy" and "digital transformation" in the corporate buzzword hall of fame. But underneath the buzzword is a real problem that I have watched play out across organizations of every size: when five different teams are using Sitecore five different ways, with five different definitions of what "done" means, you do not have a platform strategy. You have a platform liability.

This article draws from my experience standing up—and occasionally rescuing—Sitecore CoE functions across mid-size and enterprise-level organizations. The goal is not to give you a committee charter template. It is to share what a CoE should actually own, what it should deliberately *not* own, and the minimum viable structure that works without becoming a bottleneck disguised as governance.

## What a CoE Actually Is (and What It Is Not)

Let me start by dispelling the most common misconception. A Center of Excellence is not a steering committee. It is not a weekly status meeting. It is not a group of people who "own" Sitecore in the sense that they get to approve every decision before anyone else can touch the platform.

A CoE is a shared operating model. It is the set of agreements, standards, and enablement practices that let multiple teams use the same platform effectively without stepping on each other—or without each team reinventing the wheel from scratch. Think of it less as a governing body and more as the shared language that makes collaboration possible.

The distinction matters because it changes what you build. If you think a CoE is a committee, you spend your time writing charters and scheduling meetings. If you think it is an operating model, you spend your time creating templates, documenting decisions, establishing guardrails, and making it easier for teams to do the right thing than to do the wrong thing.

I will take the second option every time.

## What a CoE Should Own

![What a Sitecore CoE Should Own vs. Deliberately Not Own](./chart-ownership.png)

Here is where I have seen organizations get this right—and where I have watched them get it spectacularly wrong. The key is ownership of the *right* things, not ownership of *everything*.

**Architecture and Standards.** The CoE should own the reference architecture: how environments are structured, how code is deployed, how integrations are patterned, how content models are approached. This does not mean the CoE builds every integration or models every site. It means the CoE defines the patterns that teams follow—and those patterns exist so that when someone leaves and someone new joins, the next person is not reverse-engineering decisions from the codebase.

**Onboarding and Enablement.** When a new team or agency partner starts working on your Sitecore instance, how long does it take them to be productive? If the answer is "a few months of trial and error," you do not have a CoE—you have institutional knowledge trapped in people's heads. A functioning CoE produces onboarding materials, documentation, and training that compress that ramp-up time from months to weeks.

**Platform Roadmap and Upgrade Strategy.** Someone needs to own the question of where the platform is heading. Not just "when do we upgrade" but "what capabilities are we not using that we should be, and what capabilities are we using that we should be using differently?" This is a strategic function, not an operational one, and it is one of the highest-value things a CoE can do.

**Shared Components and Accelerators.** If three teams are each building their own Sitecore Search implementation, something has gone wrong. The CoE should identify patterns that repeat across teams and build shared solutions—reusable renderings, integration templates, personalization patterns—that teams can adopt instead of rebuilding.

## What a CoE Should Deliberately Not Own

This is the part that most CoE efforts get wrong, and it is the part that turns enablement into bureaucracy.

**Do not own the content.** The CoE should not be in the business of approving content, reviewing every page before publish, or serving as a content bottleneck. Content is the domain of the teams who own their digital experiences. The CoE provides the tools and standards; the teams provide the content.

**Do not own every technical decision.** If the CoE has to approve every configuration change, every new template, every integration approach, you have created a bottleneck—and the bottleneck will be resented. The CoE sets the guardrails. Within those guardrails, teams should be empowered to move. Guardrails are not gates; they are the boundaries within which autonomy lives.

**Do not own the relationship with external partners.** I have seen CoEs try to serve as the single point of contact between the organization and its implementation partners. In theory, this creates consistency. In practice, it creates a phone game where requirements get filtered, context gets lost, and delivery slows down. Teams should work with their partners directly. The CoE ensures the partners understand the standards—it does not insert itself into every conversation.

**Do not become the help desk.** There is a difference between enablement and support. Enablement is teaching someone to fish. Support is fishing for them. If the CoE becomes the default escalation point for every Sitecore question, the team will be overwhelmed and the organization will become dependent on them rather than enabled by them.

## The Minimum Viable CoE

![The Minimum Viable CoE](./chart-minimum-viable-coe.png)

You do not need a large team to start. In fact, I would argue that starting small is better—because the temptation to over-structure is inversely proportional to how much you actually have to govern.

Here is the minimum viable structure I have seen work:

- **One person who owns the vision.** This is usually a platform architect or a digital strategy lead. Their job is not to do everything—it is to make sure the operating model exists, the standards are documented, and the roadmap is maintained. This can be a part-time role; it does not need to be a full-time position, especially in the early stages.
- **A working group that meets monthly.** Not a steering committee—a working group. This is representatives from each team using Sitecore, plus key partners. The meeting is not for status updates. It is for sharing what is working, surfacing what is not, and making decisions about shared standards. If the meeting does not produce decisions, it is not a working group—it is a book club.
- **A living documentation repository.** This is the single most undervalued CoE asset. Not a wiki that someone updates once and forgets. A living set of documents—architecture decisions, content modeling standards, integration patterns, deployment processes—that the working group maintains collectively. The documentation is the CoE's product. If it is not maintained, the CoE does not exist in any meaningful sense.
- **A set of reusable assets.** Templates, starter projects, shared components, configuration patterns. These are what make the CoE real to the teams it serves. If a team can start a new Sitecore project by pulling a starter template instead of copying an old site and hoping for the best, the CoE has earned its keep.

## Signs Your CoE Has Become a Bureaucracy

![Warning Signs: Has Your CoE Become a Bureaucracy?](./chart-warning-signs.png)

I want to share a few warning signs I have learned to watch for—because the slide from enablement to bureaucracy is gradual, and by the time it is obvious, it is hard to undo.

- **Teams are routing around you.** If teams are finding ways to get things done without engaging the CoE, that is not a sign of maverick behavior—it is a sign that the CoE has become an obstacle. The right response is not to tighten enforcement. It is to ask why teams feel they need to work around you.
- **Your meeting is the bottleneck.** If work is waiting on the next CoE meeting for decisions, the cadence is too slow or the scope is too broad. Decisions should be made asynchronously whenever possible. The monthly meeting should be for decisions that genuinely need discussion—not for rubber-stamping.
- **You are documenting instead of enabling.** Documentation is a means, not an end. If the CoE's primary output is documents that no one reads, the CoE has lost the plot. The test is simple: can a new team member or partner get productive faster because of what the CoE has produced? If the answer is no, the documentation is theater.
- **People cannot explain what you do.** Ask someone outside the CoE what the CoE does. If they give you a vague answer about "governance" or "standards" but cannot name a single specific thing the CoE has produced or enabled, the CoE has a perception problem that is probably also a reality problem.

## The One Thing I Would Tell Anyone Starting a CoE

If I could distill everything I have learned into a single piece of advice, it is this: **optimize for being useful, not for being in charge.**

The most effective CoEs I have been part of were the ones that teams *wanted* to engage with—because engagement made their lives easier, not harder. The least effective were the ones that teams engaged with only because they had to—and those teams spent their energy finding ways around the CoE instead of benefiting from it.

A CoE earns its position by making teams faster, not by making itself necessary. If you get that right, everything else follows. If you get it wrong, you will eventually find yourself sitting in a meeting room wondering why no one seems to value the governance framework you spent six months building.

I have been in that meeting room. It is not fun. But it is avoidable—if you start by asking the right question: not "what should we control?" but "what would make our teams more effective?"

Answer that, and you are on your way.

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <p>As supervisor of digital marketing, <a href="https://www.linkedin.com/in/kennethlorence/" target="_blank">Ken</a> leads the web production team in driving digital strategy across NMDP's web properties (<a href="https://www.nmdp.org/" target="_blank">NMDP.org</a>, Network, and RITN) and implementing Sitecore's products, including SitecoreAI, across the organization. He also advises on marketing technology evaluation and adoption, serves on the web committee, and is the marketing platform owner for Asana.</p>
  <p>Ken is a <a href="https://mvp.sitecore.com/en/Directory/Profile?id=8367bc03d8b7452b547508dd09b424a1" target="_blank">3x Sitecore Strategy MVP</a> and certified project manager. When he is not working with Sitecore, he enjoys reading; the Philadelphia Eagles; and spending time with his family in the Philadelphia area.</p>
</aside>
<!-- markdownlint-enable MD033 -->
