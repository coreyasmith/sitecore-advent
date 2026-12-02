---
title: "All I Want for Christmas Is Statistical Significance"
author: "Isabelle Stephen"
pubDate: 2026-12-01T00:00:00-05:00
description: "Why early A/B test winners often fade, and how to plan, read, and explain tests in SitecoreAI."
authorImage: "@/assets/authors/isabelle-stephen.jpg"
authorUrl: "https://www.linkedin.com/in/issy-stephen-834053197/"
socialImage: "./social.png"
---

![All I Want for Christmas Is Statistical Significance](./hero.jpg)

A test goes live, and a week later one variant is ahead. The pressure to call it starts straight away, especially in December, when everyone wants an answer before the Christmas deadlines. But a lot of early winners aren't real winners. With small samples, big swings are normal, and they often disappear once more data comes in.

## Why tests get called too early

Deadline pressure is the obvious one, with code freezes and peak trading pushing for a quick decision. Peeking is the sneakier problem: checking results every day and stopping when the numbers look good inflates your false positive rate well beyond the 5% you think you're working with. And often there was never an agreed end point, so the test ends whenever someone likes what they see.

## What it costs

A false winner means shipping a change that does nothing, or does harm, and planning future work around it. It wastes development time. Over time it also damages trust in experimentation, because reported wins never show up in the actual numbers.

## Set your goal and sample size before launch

Choose one primary goal that decides the test and ties to a business outcome. Then use your baseline conversion rate and the smallest lift worth acting on to calculate the sample size, typically at 95% significance and 80% power. Turn that into a run time in full weeks so you capture weekday and weekend behaviour. Agree it with stakeholders before the test starts.

## Reading results in SitecoreAI

Check whether the test has reached its planned sample size before looking at the lift. If it hasn't, treat the result as directional. Look at the confidence level alongside the uplift, since a large lift with low confidence isn't a result yet. Watch whether the gap holds steady or is fading, which can point to a novelty effect. Bear in mind that Christmas traffic behaves differently from the rest of the year, so a festive winner may not hold in January. And avoid digging through segments for a significant result. Use them to shape the next hypothesis instead.

## Telling stakeholders "we need to wait"

It's much easier when the end point was agreed before launch, because waiting is then the plan rather than a judgement call. Frame it as risk: calling it early means a real chance of shipping something that doesn't work during the busiest period of the year. Give a specific date for a reliable answer, and share early trends as long as they're clearly labelled as directional. If the deadline can't move, plan the rollout for January or keep a holdout group so measurement continues.

A result you can trust is worth more than one you get before the break. So this year, wait for significance.

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <a href="https://www.linkedin.com/in/issy-stephen-834053197/" target="_blank">Isabelle (Issy) Stephen</a> is an Optimisation Consultant at <a href="https://remarkable.global/" target="_blank">Remarkable</a>, based in Edinburgh. She works with clients across higher education, financial services and global brands, helping them get more out of their digital platforms through smart planning, testing and continuous improvement. Issy is a <a href="https://mvp.sitecore.com/en/Directory/Profile?id=9b7dcc1ea0a44fc1acf108dbd5fce9f8" target="_blank">2x Sitecore Strategy MVP</a> and loves helping teams turn big platform decisions into clear, manageable plans that make sense for the whole business, not just the tech team.
</aside>
<!-- markdownlint-enable MD033 -->
