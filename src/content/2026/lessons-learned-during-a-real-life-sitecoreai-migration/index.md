---
title: "Lessons Learned During a Real-Life SitecoreAI Migration"
author: "Scott Stocker"
pubDate: 2026-12-14T00:00:00-05:00
description: "Lessons from moving Sitecore 9.2 and Commerce to SitecoreAI, OrderCloud, Search, and Personalize."
authorImage: "@/assets/authors/scott-stocker.jpg"
authorUrl: "https://www.linkedin.com/in/scottstocker/"
socialImage: "./social.png"
---

![Lessons Learned During a Real-Life SitecoreAI Migration](./hero.jpg)

The holiday season is a great time to look back on the past year and reflect on what went well and what challenges you had to overcome. This past year, I joined Cracker Barrel to help lead the development team. Cracker Barrel was in the middle of a migration from a Sitecore 9.2 environment to SitecoreAI and it proved to be very challenging. The move to SitecoreAI is especially difficult for many organizations because of the shift from servers to SaaS, a different development paradigm (.NET to Next.js) and the learning curve associated with new platforms (SitecoreAI itself, Sitecore Search, Personalize, Vercel, etc.). As the project continued, I began to realize there were many challenges that needed to be addressed for the project to be successful, many of them not strictly related to architecture or code. The lessons that follow are based on my experience with helping to lead Cracker Barrel’s rewrite to SitecoreAI and other past projects I worked on while a consultant.

## Your Biggest Challenge Will Likely Not Be Technical

Most teams spend the first few months of a project debating technical architecture, setting up environments and DevOps, and laying the foundation for what will become the technical solution. Sometimes, the real delays come from things architects and developers might initially neglect.

**Content Ownership** - Sometimes questions like “who is responsible for the initial setup of content in production” aren’t discussed until things like error messages, dynamic wildcard pages or migrated content start to be completed by developers. The capability is there for content authors to start managing the content but expectations need to be clear on who and how this content is set up in production.

**Approval Workflows** - Most teams cannot go live on SitecoreAI without workflows being present. The reality of Experience Edge and how content is stored there means that full site publishes will happen often. In the Sitecore XP days, removing a link from the footer often meant publishing just the footer. A similar change in SitecoreAI effectively means that all of the pages need to be republished. Without workflow, content may unintentionally go live.

**Business and Marketing Decisions** - While technical architecture is usually discussed at length at the beginning of the project, sometimes marketing decisions may affect technical parts of the project. For example, a change in the information architecture may affect content migration. Involve marketing as soon as possible so that decisions can be discussed and made with enough time to effectively plan.

**Stakeholder Alignment** - Key stakeholders need to be involved early in the project. Do not wait until UAT at the end of a project to involve leadership and other key stakeholders! Key activities for stakeholders might include attending demos, approving UX and requirements, participating in UAT and actively reviewing the new site as it is being built.

**Scope Creep** - Because migration to SitecoreAI often means a total rewrite, new feature requests often become part of the project. New components. New capabilities. New integrations. Once the project has started though, new scope should be kept to the absolute minimum - otherwise completing the project will end up being a moving target.

## Don't Migrate Everything

An important decision will be whether to start fresh or migrate an existing content tree. I’ve seen both approaches used successfully - but migrating an existing tree does cause complications and may make some changes more difficult to make. Starting fresh has its own challenges though - especially around how existing content can be migrated without too much content author involvement. If you don’t need all of the content to come over to the new site, it’s best to start fresh and only migrate what is absolutely needed. Starting fresh allows the team to decide what content deserves to survive.

## Component Reuse > Component Quantity

Use SXA correctly, set up variants, and think about maintainable, reusable content components. Every net-new component creates more maintenance for the technical team and another component that authors need to understand how to use. I’ve been involved in projects where initially 80 components were scoped for the Next.js build. That’s far too many! Used correctly, SXA variants allow a smaller number of components with the flexibility that content authors need.

## Content Modeling Decisions

Your content models are much more difficult to change than code. Naming conventions, taxonomy, reusable content, and your content's structure will likely last for years. Involve content authors early and often when making these decisions. Technically, ensure the content models meet the needs for your Next.js components but also keep in mind that the content models affect authoring, migration, search, personalization and content reuse.

## Headless Doesn't Necessarily Mean Faster

Even with Next.js and Vercel, you still need to make focused decisions to achieve good performance. I’ve seen Sitecore headless sites achieve Lighthouse scores above 90 - but I’ve also seen some closer to 50. Next.js and Vercel make it easier to achieve incredible performance but it isn’t free. Technical decisions need to be made early - do not wait until the site is “done” to worry about performance! I recommend that performance testing be integrated into your DevOps processes alongside integration testing.

## Author Experience Is a First-Class Requirement

There may be many technical concerns competing for the team's attention, but time and focus must also be spent on the content-authoring experience and the day-to-day experience of the authoring team. Robust support for Pages Editor is not a nice to have - it’s a requirement! We should not be asking content authors to edit content in the Content Editor anymore! Developers need to focus as much on authoring as they do for the other parts of the technical implementation.

## Integrations Take Longer Than Expected

Integrations are usually a big part of a Sitecore project. Examples include:

- SSO
- Content Hub
- Personalize
- OrderCloud
- Enterprise Services

These integrations are going to take longer than expected! This is especially true for integrations with new Sitecore services that the team may need to ramp up on. For example, if Content Hub is going to be used, there is more to consider than just integration of media assets into the website - there is the administration of Content Hub, asset workflows, renditions, etc.

## The Front-End Team Needs More Ownership Than Ever

Sitecore headless means your entire codebase is JavaScript! The lines between front-end and back-end are blurring. There is still (likely) a need for traditional back-end and front-end development but all team members need to get comfortable with Next.js. This is not a trivial change for many traditional Sitecore developers who are more comfortable using .NET and C#.

## Launch Is Not the Finish Line

This may be obvious, but your development and DevOps processes need to align with the continuous delivery of new features. Just as cloud does not automatically mean better performance, it also does not mean your broken release and deployment processes will be fixed. Launch is really just the start for what hopefully will be ongoing delivery of new features that your users want. I recommend aligning DevOps and release processes early in the project in a way that will support the development team and overall process for both phases - pre and post launch.

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  Senior Manager of Digital Development at <a href="https://www.crackerbarrel.com/" target="_blank">Cracker Barrel</a>. <a href="https://www.linkedin.com/in/scottstocker/" target="_blank">Scott</a> has been working in the Sitecore ecosystem for over a decade and believes that SitecoreAI provides a strong future for both Sitecore development teams and marketing teams. Away from work, he enjoys spending time with family, playing video games and reading. Located in Northwest Ohio. Still. For some reason. He likes the snow though.
</aside>
<!-- markdownlint-enable MD033 -->
