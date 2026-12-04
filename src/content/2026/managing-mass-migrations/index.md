---
title: "Managing Mass Migrations: Tips for Project and Program Managers"
author: "Katie Kelly"
pubDate: 2026-12-04T00:00:00-05:00
description: "Lessons from migrating 73 sites to SitecoreAI: confirm owners, clarify scope, and communicate often."
authorImage: "@/assets/authors/katie-kelly.jpg"
authorUrl: "https://www.linkedin.com/in/kkellymsu/"
socialImage: "./social.png"
---

![Managing Mass Migrations: Tips for Project and Program Managers](./hero.png)

Facing a CMS mass migration – whether moving from Sitecore XM or XP to SitecoreAI or migrating websites from another CMS into a Sitecore platform – can be an overwhelming effort. There are many tasks associated with implementing the new platform and establishing the foundations needed to build websites. And that is just the start; you may then have dozens of websites to rebuild!

When Michigan State University [migrated from Sitecore XP](https://www.sitecore.com/solutions/customers/michigan-state-university/digital-engagement-transformation) to what was then known as XM Cloud, we implemented several systems, migrated 73 existing websites, added 38 new websites and trained over 350 users [over the course of 19 months](https://dxstudio.msu.edu/news-events/news/2025/10/migration-complete). This project could not have succeeded without intense coordination between the in-house technical teams, our agency partners, and the dozens of units across campus who owned the websites.

Throughout this project, it became clear that our mass website migrations required more than technical expertise and development work. Communications, change management, and in-house “client” relationship management practices were also important to ensuring project success. As the digital experience program manager, I was primarily focused on these areas during the engagement while my colleagues focused on the technical aspects of the work. Below are some tips for fellow marketers or business managers in organizations contemplating a mass migration.

## Confirm Site Contacts

Website “owners” change over time. People leave or take on new roles. Before embarking on a mass migration effort, it is important to ensure that you have proper contact information for the owner, or decision maker, of all websites in the existing CMS.

Some businesses may have clean processes for ensuring this contact log remains updated, but it can be a challenge to properly maintain owner records in large, decentralized organizations. The decision maker for a website likely is not one of the people making day-to-day updates. They may not even have a login to the CMS, so teams can’t rely on the list of system users to determine site ownership.

<!-- markdownlint-disable-next-line MD024 MD026 -->
### How to do this:

- Obtain a list of all websites in the CMS and any lists of recent known contacts for each site.
- Identify potential contacts for any website missing a recent known contact. Department leads and communications teams are a good place to start.
- Send an email with a survey link to all contacts. The survey should ask them to confirm the owner’s name and contact information for each site. If they’re no longer the correct contact, ask them to send you the new name, if known, so you can follow up. I recommend noting the site(s) you have listed as their responsibility in the email so they can address each one.
- Provide a deadline and allocate extra time to chase down answers.
- Bonus tip: Do an annual audit to confirm owners and contacts for your websites.

## Communicate Early

Once the list of website owners is finalized, and the technical approach to migration has been established by the implementation team, it is necessary to communicate to website contacts. The initial announcement should come from an expected and trusted source, such as an executive sponsor. Explain the migration initiative, including reasons driving the decision and the high-level timeline. Clarify expectations for next steps and include any information available regarding the involvement expected from CMS users and site owners.

<!-- markdownlint-disable-next-line MD024 MD026 -->
### How to do this:

- Send an initial announcement via email to all confirmed site owners as well as all existing CMS users.
- Post the announcement on your intranet or a website. Include an FAQ page that can be updated throughout the course of the project. Link to both from the announcement email.
- Take advantage of any organization channels or meetings to further disseminate the announcement, including a link to the announcement and FAQ pages for more information.
- Include information on next steps, including that project staff will be confirming which websites need to migrate and website owners can expect a follow-up communication from the team.
- Include contact information for those who would like to follow up with questions or concerns.

## Clarify Migration Scope

Over time, website sprawl can occur in a CMS. Some project-, initiative- or campaign-specific websites may no longer be needed. There may be website files from deactivated websites that are needed for archival purposes. The migration may pose an opportunity to condense websites. Before the technical migration team can finalize their plans and sprint schedule, a confirmed list of sites in scope for migration is needed.

<!-- markdownlint-disable-next-line MD024 MD026 -->
### How to do this:

- Send a website migration status confirmation survey to all website owners. Include a deadline in the survey email and plan to send a reminder.
- Owners should confirm the future of the site based on options defined in the survey.
- For example, migration status options could include:
  - The website should be migrated to the new CMS by the migration project team. These migrations will occur as-is without major changes. Owners will have time to review and approve before the new version launches.
  - The website will be migrated to another CMS. If website owners are allowed to consider migration to another platform, clarify what migration resources, if any, are available to support that effort and what the deadline is to be off the original CMS.
  - The website will be restarted in the new CMS. This is a good option for sites that have not been completed or launched. The project team may opt to establish a threshold for whether “in development” sites are eligible for migration, or a deadline by which they must launch in the existing CMS to be considered for the migration.
  - The website should be sunset. Clarify with the website owner if any asset file archives or redirect links are needed in this case and confirm the date the website files will be deleted.
- The result will be a final list of all websites that need to be migrated. The technical migration team can then use this list to plan their approach, prioritize migration order, etc.
- Bonus tip: Create a means of tracking site status connected to associated contacts and their roles. This can be simple, such as an Excel workbook, or a more complicated database or CRM. The goal is to have an easy way to pull lists of site contacts based on user role and site project status for future communications.

## Define Site Stages

Work with the technical migration team to identify the stages of site migration and the communication points that will be needed. The technical team will determine what process they’ll follow, but it may include stages such as: Migration Prep (standing up the Sitecore container and preparing scripts), Automated Migration (running scripts), Manual Migration (copying and placing content that can’t be automated), Migration QA (reviewing pages for issues and formatting errors), Site Owner Training and QA, Launch Prep and Launch. Identify a project manager and process for tracking site progression through these stages and note when communication with website owners will occur.

<!-- markdownlint-disable-next-line MD024 MD026 -->
### How to do this:

- Create a website tracking Kanban for the migration project. Each column represents a stage in the migration process.
- Create a card for each individual website. Note pertinent details, like site size, special features, contacts or key dates, on the card for quick reference.
- This Kanban can be separate from the technical migration preparation board where tasks like script development are tracked.

## Communicate Often

Website owners will need to be updated on the overall migration project process as well as their specific website migration timeline. Send periodic updates on the overall project to all website owners and CMS users. Post these on the project webpage or intranet. Send site-specific updates to website contacts, referencing the status board.

<!-- markdownlint-disable-next-line MD024 MD026 -->
### How to do this:

- Develop message templates so each website owner receives all necessary information in a consistent manner.
- Determine communication points and timing. For example, messages could include:
  - early notice that a website is approaching its migration start date (i.e., next in queue, scheduled to start in the next sprint);
  - confirmation that migration is starting and users should begin tracking any changes made in the live site so they can be replicated in the new CMS;
  - notice that migration is nearing completion and an invitation to schedule users for training in preparation for their site review;
  - confirmation of planned launch date; and
  - confirmation of a successful launch and notice that all website updates should now only occur in the new CMS.
- Add communication touchpoints to the project management checklist for each site. This ensures nothing slips through the cracks.
- Bonus tip: Develop a plan for regular check-ins with the technical team on site migration status to ensure the Kanban status board remains accurate and can be referenced quickly if site owners ask about the timing of their site’s migration.

## Track Progress and Report Momentum

Mass migrations take a lot of effort and can cause a lot of stress. Be sure to take advantage of opportunities to demonstrate progress. Each new site launch is a step towards the project’s completion.

<!-- markdownlint-disable-next-line MD024 MD026 -->
### How to do this:

- Kanban boards, burndown charts, and progress dashboards indicating the number of websites launched and remaining to migrate can help teams visualize progress made towards the ultimate project completion.
- Visualize other data points, when possible, such as the growth in trained users adopting the new system. Quantifying the work helps colleagues and leaders who are not involved in day-to-day tasks better understand the volume of effort required.
- Celebrate wins along the way. Major site launches and milestone moments are noteworthy.

I believe these steps served our team well during our initial migration initiative. We are currently working on a second mass migration effort as we retire another CMS and move additional sites into SitecoreAI. In doing so, we are adjusting the tool stack we use for tracking the work and are using AI and other new approaches to the technical migration. However, we’re still able to rely on these previous lessons learned regarding project scoping, communication and coordination. I believe these steps can be beneficial to any mass website migration effort.

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <a href="https://k-squaredcreative.com/" target="_blank">Katie Kelly</a> (<a href="https://www.threads.net/@kkellymsu" target="_blank">@kkellymsu</a>) is a senior communications manager and digital experience program manager with six years’ experience in Sitecore and nearly 20 years’ experience in higher education marketing. She guides units to strategic solutions using enterprise technology, developing effective and efficient digital marketing experiences for strategic audiences. She is a first-time <a href="https://mvp.sitecore.com/en/Directory/Profile?id=b36c3f4eefec4066845008de28555c32" target="_blank">Sitecore MVP</a>.
</aside>
<!-- markdownlint-enable MD033 -->
