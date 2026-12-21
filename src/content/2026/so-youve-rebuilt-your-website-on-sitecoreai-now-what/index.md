---
title: "So You've Rebuilt Your Website on SitecoreAI. Now What?"
author: "Mark Gibbons"
pubDate: 2026-12-21T00:00:00-05:00
description: "What to do after launching on SitecoreAI: SEO for AI discovery, agent fixes over MCP, and personalisation."
authorImage: "@/assets/authors/mark-gibbons.jpg"
authorUrl: "https://www.linkedin.com/in/markgibbons25/"
socialImage: "./social.png"
---

![So You've Rebuilt Your Website on SitecoreAI. Now What?](./hero.png)

Whether you've just done a lift and shift replatform or a total net new website, you've no doubt put in the hard yards to get this far. While that might unlock a lot of doors, you might be looking for some direction to move in next.

## SEO fundamentals are key

[AI agents are now the majority of internet traffic](https://blog.cloudflare.com/agentic-web/), but that doesn't mean that SEO is not a thing anymore. In fact, it matters more than ever. If you want your content to be referenced and used by AI it will help immensely to make sure that content is optimised for AI discoverability and consumption.

SEO fundamentals get you most of the way there, but now the key is that you don't need to spend as much time fixing SEO issues by hand.

The only hard part left is getting back-links – other sites to link back to your content. This has always been and for now still is the key way that search engines and agents alike will rank your content.

Sitecore is busy building out their own automations for this, including the acquisition of Scrunch, and they're busy integrating this with SitecoreAI.

But while we wait for that (and I hope this post doesn't age poorly), you can use your own agent. You don't need to be a developer to do these steps, and your agent can certainly help you troubleshoot anything technical.

1. **Connect your agent to SitecoreAI with an MCP server.** You can either use the [Sitecore Marketer MCP](https://doc.sitecore.com/sai/en/users/sitecoreai/sitecore-marketer-mcp-server.html) or the [Sitecore Community MCP](https://github.com/Antonytm/mcp-sitecore-server). The Sitecore Marketer MCP is slightly faster to set up, but not as powerful as the [Sitecore Community MCP](https://markgibbons.dev/blog/2026/announcing-sitecore-community-mcp-v2/).
2. **Ask your agent to audit and fix your SEO.** Once you have an agent connected, use this prompt:

   ```text
   You are connected to my SitecoreAI instance through an MCP server. I want you to audit my website for SEO issues and fix them with me, safely.

   SITE
   - Site name: <your site name>
   - Language(s): <e.g. en>
   - Public URL: <https://www.example.com>

   STEP 1 – CHECK YOUR ACCESS
   Confirm you can read and write items through the MCP server. Tell me which server you're using and list the sites you can see. Make no changes yet.

   STEP 2 – LEARN HOW MY SITE STORES SEO DATA
   Don't assume field names. Open a few typical pages (the home page, a content page, an article) and look at their templates. Tell me which fields hold:
   - the page/meta title and the meta description
   - the Open Graph title, description and image
   - the canonical URL and robots/noindex settings
   - the "include in sitemap" setting
   - the page heading (H1) and the main body or rich-text content
   If a field I'd expect isn't there, say so. Don't invent one.

   STEP 3 – AUDIT EVERY PAGE (READ-ONLY)
   Go through every page under the site's home item. Use batched or search queries rather than one call per item where you can. For each page, flag:
   1. Meta title missing, or the same as the item name (a common migration leftover), longer than about 60 characters, or duplicated on another page.
   2. Meta description missing, duplicated, shorter than about 70 characters or longer than about 160.
   3. No H1, more than one H1, or an H1 that doesn't match what the page is about.
   4. Images missing alt text, or with alt text that is just a file name.
   5. Broken internal links: links to items that don't exist, or hard-coded URLs that should be internal links.
   6. Pages set to noindex or left out of the sitemap that look like they should be public, and the reverse (test pages, duplicates or "copy of" pages that are indexable).
   7. Thin pages (under about 150 words of body content) and pages with nothing but a heading.
   8. Open Graph fields missing, which affects how links look when shared and how AI tools summarise the page.
   9. Headings that skip levels (H2 straight to H4) or are used only for styling.

   STEP 4 – REPORT BEFORE YOU CHANGE ANYTHING
   Give me:
   - a summary: how many pages you checked, and the count for each issue type
   - a table with one row per issue: page path, issue, current value, your proposed fix
   - a list of the issues you can't fix in the CMS (for example, problems in the website code or templates), so I can pass it to my developer
   Save the table as a CSV file if you can.

   STEP 5 – FIX IN SMALL BATCHES, WITH MY APPROVAL
   - Before each batch, show me the exact field changes and wait for me to say yes.
   - Start with the highest-impact issues: titles, descriptions, H1s, then alt text.
   - Write titles and descriptions from the page's actual content. Write for people first. Make each one unique and specific, and don't stuff keywords.
   - Change only the fields you listed. Never delete, move, rename or retemplate items.
   - Never publish. Leave every change in draft or workflow so I can review it in the Page Builder and publish it myself.
   - If an item is locked, in a workflow state you can't edit, or the update fails, skip it and tell me. Don't work around it.

   STEP 6 – CHECK YOUR WORK
   After each batch, re-read the items you changed and confirm the new values saved. Finish with a list of everything you changed, so I can review it and publish.
   ```

   The above is an example, you might want to customise it especially around your standard content workflow / versioning. You can even specify to create new page / datasource versions for the change if that is your usual workflow.

3. **Hand over to a developer.** Once you have those fundamentals, time to hand over to a developer to check your actual code and system are up to scratch with [Is Agentic](https://is-agentic.com/).

   `Is Agentic` is a (free at time of writing) service that gives you a CLI and prompt for your agent to scan your site and optimise it for agent consumption. From my experience a small amount of work gets your score above 50% and if you let Claude iterate on it for an hour or so you can get up into the 90's.

### JSON-LD

In the past JSON-LD schema representations of your content were more of a "nice to have" to really sharpen your SEO. But with AI, they absolutely love structured data and so the value of JSON-LD has suddenly increased overnight, as well as being easier than ever to actually generate from your content.

The SitecoreAI team are busy rolling out [first-class JSON-LD generation](https://doc.sitecore.com/sai/en/developers/sitecoreai/content-modeling-and-presentation/search-engine-optimization--seo-/configure-json-ld-schemas.html) in response to this. The first release is slightly rough around the edges, but I expect it to get polished up within the next few months.

### Measuring your progress

I would recommend using a paid tool like Ahrefs to track your SEO issues and rankings before and after. This is also valuable data for your agent so they have concrete items to improve on.

## Content Personalisation

Your company is paying an enormous amount of money for an enterprise-grade DXP, so let's use some of its features. Sitecore have been shipping HARD in the last few months around native personalisation and content optimisation features in SitecoreAI. The old separate Sitecore Personalize and Sitecore CDP dashboards have been rebuilt and greatly enhanced:

[Conversion Optimization](https://doc.sitecore.com/sai/en/users/sitecoreai/conversion-optimization.html) brings together personalisation, A/B testing, and analytics into one space so that you can create page variants and component variants to try and improve user experience and goals.

My favourite, quick win, is the new [Affinities](https://doc.sitecore.com/sai/en/users/sitecoreai/affinities.html) feature:

- You tag pages with an affinity, for example if you provide various services on your site, tag with the service type.
- SitecoreAI then scores each visitor's interests and keeps the scores for 30 days.
- A Top Affinity condition then picks the home page variant.

Prompt your agent to help scan for and set up the tags and personalisation rules. You definitely shouldn't be tagging content by hand in 2026!!

Once again, measure the outcome, ask your agent what tool you can use, SitecoreAI do provide dashboards and analytics for this, but it is important to verify.

## Wrapping it up

I hope this festive season sees you in good health and good spirits. There's a lot of exciting things happening in the MarTech space, and if you're reading and taking on these posts in my good friend sitecorey's Sitecore Community Advent Calendar, you are most likely on the cutting edge of it all so I applaud you!

AI is one of the most powerful tools since the invention of the washing machine so I for one am really excited for it and the future.

Happy holidays!

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <p><a href="https://www.linkedin.com/in/markgibbons25/" target="_blank">Mark Gibbons</a> is a Technical Architect at <a href="https://www.aceik.com.au/" target="_blank">Aceik</a> and a <a href="https://mvp.sitecore.com/en/Directory/Profile?id=2eb765e5228243e0392c08dbcddbd8ac" target="_blank">Sitecore Technology MVP</a>. Mark builds and looks after Sitecore platforms, these days mostly SitecoreAI, led the v2 release of the <a href="https://github.com/Antonytm/mcp-sitecore-server" target="_blank">Sitecore Community MCP</a> so that agents can do the heavy lifting in the CMS, and built <a href="https://github.com/markgibbons25/tern" target="_blank">Tern</a>, the Sitecore Community CLI.</p>
  <p>Find Mark on <a href="https://sitecore.chat/" target="_blank">Sitecore Slack</a> and writing at <a href="https://markgibbons.dev/" target="_blank">markgibbons.dev</a>.</p>
</aside>
<!-- markdownlint-enable MD033 -->
