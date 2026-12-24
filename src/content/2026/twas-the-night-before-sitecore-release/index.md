---
title: "’Twas the Night Before Sitecore Release"
author: "Kelly Rusk"
pubDate: 2026-12-24T00:00:00-05:00
description: "A go-live planning poem: soft launches, contact lists, load tests, rollback plans, and on-call rotations."
authorImage: "@/assets/authors/kelly-rusk.jpg"
authorUrl: "https://www.linkedin.com/in/kellyrusk/"
socialImage: "./social.png"
---

![’Twas the Night Before Sitecore Release](./hero.png)

<!-- markdownlint-disable MD033 -->

## ’Twas the Night Before…

<div class="text-center">

’Twas the night before Sitecore Release, when all through the org\
All business units were stirring, no one was bored;\
The code was deployed to the repo with care\
But no one had checked it, sure it was there;

</div>

Sam, CDE (Chief Deployment Elf), was sweating… sure the code had deployed… but it was deployed to production just now moments before going live without checking if it loaded properly. If only he had listened to the advice of Three Wise Men Consulting who said:

<div class="text-center">

*“We have traveled from afar to grant this very advice, soft launch your site, and have a good night” –* [*Successful Sitecore Go Live Planning – thebitsthatbyte.com*](https://thebitsthatbyte.com/successful-sitecore-go-live-planning/)

</div>

A “Soft Launch” methodology is when you deploy code, content, and configurations to the Production environment but do not switch DNS traffic to the new Production environment until the site has been reviewed, tested, and given the all-clear to receive traffic.

This is paired up with a code and content freeze to allow adequate time for testing before swap over.

## Stakeholders Lost or Found…

<div class="text-center">

The stakeholders were nestled all snug in their beds,\
While visions of release parties danced in their heads;\
And the PM on her smartphone, and I in all CAP,\
We’re trying to find help, tap tap tap tap

</div>

Samantha the lead PMM (Project Magic Maker) knew a communication gap for the project existed… but didn’t realize how large of a gap until the midnight launch when she couldn’t get a hold of those who owned critical parts of the application. Sure enough, she recalled the session with Three Wise Men Consulting from a few months back when they said:

<div class="text-center">

*“Come rain or shine, look beyond with who you dine, and bring all to the table” –* [*Successful Sitecore Go Live Planning – thebitsthatbyte.com*](https://thebitsthatbyte.com/successful-sitecore-go-live-planning/)

</div>

Keeping an up-to-date list of roles and contact information for the Go Live Team is critical for Go Live Success. To that end, ensure that all roles required for go live have a contact person; there may be instances where a single individual could hold multiple roles (ex. Networking and Security).

## In the “Nick” of Time…

<div class="text-center">

When on all the servers there arose such a clatter,\
I sprang from the service desk to see what was the matter.\
Away to the datacenter I flew like a flash,\
Tore open the racks and opened up the dash.

The report on the APM had lots of oh no’s\
Gave the lustre of missing objects galore,\
When, what to my crying eyes should appear,\
But a red mini cooper, and eight agentic reindeer,

With a cool looking driver, so lively and quick,\
I knew in a moment it must be consultant Nick.\
More rapid than eagles his cursor they came,\
And he prompted, and contexted, and gave agents a name:

“Now, Dasher! now, Dancer! now, Prancer and Vixen!\
On, Comet! on, Cupid! on, Donder and Blitzen!\
To each of the servers! look at the calls!\
Now analyze away! analyze away! analyze away all!”

</div>

Roger the SDE (Service Desk Elf) knew something was wrong the second the alerts came in with missing objects. The DevElfs team had assured him that all the code passed the tests in QA, when the consultant Nick pointed out the agentic reindeer’s finding… sure enough, they had forgotten to communicate with the content team that they must port their content prior to midnight… if only the DevElfs had listened to the Three Wise Men Consulting guidance when they said:

<div class="text-center">

*“You may have a stage gate, but you must communicate, lest you seal your fate” –* [*Successful Sitecore Go Live Planning – thebitsthatbyte.com*](https://thebitsthatbyte.com/successful-sitecore-go-live-planning/)

</div>

A clear communications plan is critical for a successful launch. Key stakeholders across the customer and supporting organizations need to be kept informed of the progress of the deployment, and any actions they may need to take.

## Ready or Not…

<div class="text-center">

As dry eyes that before the wild Monday arrive,\
When they meet with an obstacle, business did not drive;\
So up to the laptops all IT flew,\
With the box full of emails, and consultant Nicholas too.

And then, in a twinkling, I heard on the zoom\
The grumbling and sighing sounding like doom.\
As I cried in my head, and was turning around,\
Down the hallway Nicholas came with a bound.

He was covered in Post-it notes, from his head to his foot,\
Running along with valuable input;\
A bundle of demos he had flung on his tablet,\
And he looked like a vibe coder running the planet.

</div>

The business was missing and didn’t know what to do, exclaimed the CEO (Chief Elf Officer) Bob. Sure enough, IT had been so focused on developing and deploying the website that they forgot the timing and training their business partners required to use the new site. The team just then recalled the Three Wise Men Consulting lesson on business readiness planning:

<div class="text-center">

*“You can be ready, and plan plan plan, but you must include those who don’t understand” –* [*Successful Sitecore Go Live Planning – thebitsthatbyte.com*](https://thebitsthatbyte.com/successful-sitecore-go-live-planning/)

</div>

Beyond technical users, the business supporting or impacted by the site launch needs to be prepared for this change, as this may change existing business processes. Following good change management principles alongside strong communication… demonstrations, training sessions, guides, companywide documentation, etc. should be the target of the “Business Readiness Plan”. In essence, you should aim to capture all activities required for managing the change within the organization.

## What Load Test…

<div class="text-center">

His eyes–how they wrinkled! head in his hands!\
The code ran so perfect, he didn’t understand!\
Users hitting the site were causing such a blow,\
And he started to wonder why the team gave the all go;

The stump of a server as he ground on his teeth,\
And the smoke it encircled his head like a wreath;\
It had a broad fire and became very smelly,\
That shook as it melted, and turned into jelly.

</div>

The CIE (Chief Infrastructure Elf) Dan kept pumping as much power as he could into the environment as it was starved for resources, but sure enough where one bottleneck was resolved another came up with several hung processes. The user experience was suffering as was the brand. Had this even been load tested? In that moment, he recalled sage advice from Three Wise Men Consulting:

<div class="text-center">

*“Sites will run perfect, and all will look good, until users hit it as hard as they could” –* [*Successful Sitecore Go Live Planning – thebitsthatbyte.com*](https://thebitsthatbyte.com/successful-sitecore-go-live-planning/)

</div>

The Pre-Launch Activities of Deployment Planning, Site Testing Planning, Load Testing Planning, and Go Live Review & Sign-Off (Go/No-Go) are the four legs of your launch table. Specifically:

**Deployment Plan:** The deployment plan should be your established step-by-step plan of how you stage gate and deploy code, content and configuration to each environment with Production being the last environment in the chain. Validations should be executed at each stage gate to ensure everything deployed and is reachable.

**Site Testing Plan:** Once the site has been deployed into the new Production environment, site testing should be performed to validate functionality and any missing components. This should be a mix of automation and manual testing. Historically, Smoke Testing is the most appropriate testing approach as it goes wide vs. deep on the functionality and will surface issues that are Production environment specific. It is expected that deeper testing, such as unit, interface, regression, and user acceptance testing has taken place in the lower environments prior to deploying to Production.

**Load Test Plan:** The goal of load testing is to test deployed code on the infrastructure to ensure the site is responding as expected or if there are any infrastructure adjustments required (ex. Scaling or networking items). The load test may also uncover configuration items such as cache tuning, session state tuning, or third-party integration latency issues. In the case that a code issue related to performance is identified, the code should be remediated in development and brought through each stage gate (ex. QA, UAT, Staging, Production) along with appropriate testing, such as regression and unit, prior to re-running the load test in Production.

**Go Live Review & Sign-Off (Go/No-Go):** Once load testing and all other aspects, such as the business readiness plan, have been completed, a Go Live Review and Sign Off (Go/No-Go) should be conducted with the Go Live Team. The outcome should be recorded, noting that launch dates are finite and no changes can be made to the environment to ensure that no last minute changes creep in as this will invalidate all the testing and introduce risk.

## Launch Day…

<div class="text-center">

He was nervous and sweating, kept to himself,\
All wondered would this release be back on the shelf;\
A twitch of his eye and a twist of his head,\
Soon gave me to know a look of pure dread;

He spoke not a word, but went straight to his work,\
And checked all the networks; then turned with a jerk,\
And laying his finger firmly on his mouse,\
The site would not load, except for in house;

</div>

Phil, the NE (Network Elf), had sworn the site DNS would update soon, as it was pointed straight to the load balancers, but no one could open the site except for those inside the corporate network. Where was it he wondered, as he went over the steps in his head… only to hear the booming voice of the Three Wise Men Consulting as they said:

<div class="text-center">

*“Plan for the worst and hope for the best, and for goodness sakes write down what’s in your head” –* [*Successful Sitecore Go Live Planning – thebitsthatbyte.com*](https://thebitsthatbyte.com/successful-sitecore-go-live-planning/)

</div>

Using a “Soft Launch Methodology” the actual launch day cutover is greatly reduced in steps and risk with an emphasis on DNS cutover to point to the deployed, tested, and approved Production environment. List including any security or networking components, testing/validation, and final communications… especially as it relates to proxy servers and caching.

Even with detailed planning, a network issue or something else could cause an unsuccessful launch. To that end, it’s critical to establish a Rollback Plan. Rollback timing is greatly reduced in steps, complexity, and risk using a “Soft Launch Methodology” as it will be heavily focused on DNS cutback and any supporting edge device networking to repoint to the older Production environment. If a rollback occurs, determine the source and remediate before conducting a fresh Go Live Review and Sign Off Meeting (Go/No-Go).

## Post Launch and Happily Ever After?

<div class="text-center">

He sprang from his desk to his team gave a whistle,\
And away they all flew down the hall like a missile.\
But I heard him exclaim, ere he drove out of sight,\
“I believe we have launched let’s call it a night.”

</div>

The elves had finally taken the first deep breath in what seemed like the longest day, believing they had survived another release by the skin of their teeth… after all, isn’t this how releases always go? They all went to bed, and woke up at 3am stating, “Well, what happens next?” As they fell back into an exhausted slumber, the voices of Three Wise Men Consulting rang in their heads:

<div class="text-center">

*“Follow a plan, better now than later, and don’t forget the On-Call rotation” –* [*Successful Sitecore Go Live Planning – thebitsthatbyte.com*](https://thebitsthatbyte.com/successful-sitecore-go-live-planning/)

</div>

Post launch, there could be additional communications, outreach (ex. Press Release), training, or short-term site maintenance/monitoring that needs to occur. It’s recommended to use an Application Performance Monitoring (APM) tool with Synthetic Ping Checks (ex. Pingdom) from a monitoring perspective with heightened awareness in the first two weeks of the new launch to ensure any issues that could occur are quickly caught and remediated. It’s not uncommon to keep the previous environment operational to switch back to until operational stability is observed.

If it is not already present as part of Site governance, establish a clear on call rotation and escalation path for continual management of the new environment. Typically, issues that occur off hours are related to networking, patching, infrastructure, bot traffic, or other integrations as code is not deployed off hours/change is not introduced to the environment via code.

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <p><a href="https://www.linkedin.com/in/kellyrusk/" target="_blank">Kelly Rusk</a> is an Enterprise Architect | Sitecore Architect and <a href="https://mvp.sitecore.com/en/Directory/Profile?id=c08e6ba4779d404ffed008dbe44ab523" target="_blank">MVP</a> at <a href="https://www.glotech.net/" target="_blank">GLOTECH</a>. With over 30 years’ experience in the technology space, he has architected and implemented enterprise content management and custom web solutions for Fortune 500, government, and non-profit organizations while building and leading dynamic high performing teams and practice areas from the ground up.</p>
  <p>Follow Kelly on X at <a href="https://x.com/kellyjjrusk" target="_blank">@kellyjjrusk</a> and read his blog at <a href="https://thebitsthatbyte.com" target="_blank">https://thebitsthatbyte.com</a>.</p>
</aside>
<!-- markdownlint-enable MD033 -->
