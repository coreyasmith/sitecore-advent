---
title: "Sitecore Agentic Studio: From Prompt to Personalization"
author: "Freddy Rueda"
pubDate: 2026-12-02T00:00:00-05:00
description: "Build an Agentic Studio agent that creates personalization variants, then call it from a workflow agent."
authorImage: "@/assets/authors/freddy-rueda.jpg"
authorUrl: "https://www.linkedin.com/in/freddyruedabarros/"
socialImage: "./social.png"
---

![Sitecore Agentic Studio: From Prompt to Personalization](./hero.jpg)

Sitecore has been working over the years to bring to the technology and marketing world an innovative and strong ecosystem, and since Symposium 2025, it has shown the world a bunch of incredible tools and platforms with embedded AI to transform the way marketing teams work and produce stunning content.

Sitecore Agentic Studio is the place where users can create and run agents and make a difference using AI as a teammate. Sitecore has evolved tremendously this year and has given us the capability to use OOTB agents and also create standard or workflow agents to create content, do deep research, connect to third-party services, and manipulate Sitecore items in any cloud site.

In this blog, I will go through a simple way to create personalization variants in Sitecore using agents in Agentic Studio.

## Creating a Standard Agent

Agentic Studio has two ways to create agents: Standard and Workflow agents, and Sitecore has done an incredible job with standard agents, giving us the tools to do many things, among them personalization.

To create a standard agent in Agentic Studio, go to **Create → Agent** and configure it, giving it a meaningful name, description, and instructions.

![Creating a Standard Agent](./blog1.png)

![Agent configuration](./blog2.png)

**Tools:** Select the proper tools to manage Sitecore data and context. It is important to select the right context to give the agent the information it needs to do the job.

![Tools configuration](./blog3.png)

**Sitecore Page Tools:** Here we have to decide what our agent will be able to do. In this case, select the relevant items, and most importantly, **Personalization**, which lets us create variants with this agent.

![Sitecore Page Tools](./blog4.png)

Leave the rest of the configurations as-is and click **Create Agent**. You will see your agent on Agentic Studio's main page.

![Created agent](./blog5.png)

## Testing the Agent

To test the agent, you need to know which Sitecore site and environment you want to use, as well as the page you want to personalize. Share that information with the agent to guide it.

![Testing the agent](./blog6.png)

The agent starts running and doing the job.

![Agent running](./blog7.png)

![Agent execution](./blog8.png)

In the current implementation, Personalization in agents just creates the variants, and after that we can set the proper actions for those variants. The interesting thing here is letting the agent guide us in creating the right audiences. In this case, I created two variants: one based on geolocation and another based on counting visitor interactions.

![Personalization variants](./blog9.png)

## How do we call our personalization agent from workflow agents?

The second part of this post shows how to call our agent from a workflow agent. But why should we call it from another agent? What's the purpose? The answer is that there are many use cases that will need personalization or variant creation as part of a larger process.

Imagine we have a workflow for a campaign that starts by conducting in-depth research about how to introduce a new product to the global market. The result of that research is the identification of the right audiences in Europe, North America, and Asia. Based on those findings, our agent will create the right personalization variants to target each of these markets.

In the workflow agent, you have to select the **Invoke Agent** action and choose our Personalization Agent in the step you decide is best. In this example, I will use it after the deep research and structuring of the audiences.

![Invoke Personalization Agent from a workflow](./blog10.png)

With this example, I illustrate the idea: personalization doesn't always have to be a standalone task. It can be one of the steps in a larger workflow, where multiple agents collaborate to achieve a broader marketing goal.

## Wrapping up

We can see that creating variants with Agentic Studio is pretty straightforward, but the real power comes when we mix all the functionality and tools to create and handle more difficult scenarios.

We can go through creating content that comes from deep research, then transform it with our brand kit to tailor it to our needs and interact with third-party services to bring data that will improve our content for our site visitors.

Sitecore has given us some really interesting tools to play with, and I think we are just starting to see what we can do with them. There is still a lot to explore, so let's start experimenting, connecting agents, and finding new ways to bring AI into our everyday marketing work.

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <a href="https://www.linkedin.com/in/freddyruedabarros/" target="_blank">Freddy Rueda</a> is a software engineer and Sitecore architect with over 20 years of experience building enterprise solutions and digital platforms. He is a <a href="https://mvp.sitecore.com/en/Directory/Profile?id=6e0f3ee5e90c4be0fccc08dbe727c814" target="_blank">three-time Sitecore Technology MVP</a>, where he actively contributes to the Sitecore community. His work focuses on Sitecore, composable digital experiences, enterprise integrations, and .NET technologies. He enjoys exploring new tools and sharing practical insights to help developers and teams get the most out of technology.
</aside>
<!-- markdownlint-enable MD033 -->
