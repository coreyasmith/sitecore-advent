---
title: "Tips and tricks for improving search speed across your Sitecore XM/XP SXA site"
author: "Harald Greve"
pubDate: 2026-12-06T00:00:00-05:00
description: "Spruced up for speed: Sitecore search performance tips for the holidays"
authorImage: "@/assets/authors/harald-greve.jpg"
authorUrl: "https://www.linkedin.com/in/haraldgreve/"
socialImage: "./social.png"
---

![Sitecore search speed](./hero.jpg)

At Macmillan Cancer Support, we have been working on a number of changes to improve site speed, both in terms of optimising data retrieval from Solr indexes and improving Core Web Vitals across our site. In this article, I'll focus on search.

## Background

We are currently running a Sitecore XP scaled topology with a multi-site environment. We use SXA and rely on [SXA search](https://doc.sitecore.com/xp/en/developers/sxa/104/sitecore-experience-accelerator/sxa-search.html) endpoints for the various bits of search functionality across our website.

## Improving retrieval of data from indexes and index rebuild times

- We were seeing slow retrieval of indexed data through our SXA search endpoints. The single most impactful change we made to improve the speed of retrieval was to change the 'defaultSearchSecurityOption' and 'enableReadAccessIndexing' settings within the site-specific index configurations. We have now set them to the following values:

  ```xml
  <defaultSearchSecurityOption>DisableSecurityCheck</defaultSearchSecurityOption>
  <enableReadAccessIndexing>false</enableReadAccessIndexing>
  ```

  For public-facing search, we did not need to have the 'defaultSearchSecurityOption' set to 'EnableSecurityCheck' because we are not returning different search results to users with different permissions.

  We did not need the 'enableReadAccessIndexing' setting to be set to 'true' because we don't need to store permissions within the index. Setting it to 'false' slims down the size of the Solr indexes. You can find more details on security options for your indexes here: [Use permissions for search | Sitecore Documentation](https://doc.sitecore.com/xp/en/developers/105/sitecore-experience-manager/use-permissions-for-search.html).

- Another change we made recently was to change the default Solr index configurations from an exclude list to an include list. In other words, we now only index the template fields that we use to serve data back to end users. While we had an exclude, all content from across the site added to template fields that were not in the exclude list would be indexed. This caused indexes to swell over time as new templates were created, and the list of fields to exclude was not maintained. Changing the index configuration to an include list (to include only the fields needing to be indexed) resulted in a significant improvement in search performance on our website, and had an even greater impact on the amount of time it takes to rebuild indexes from Sitecore CM. A full index rebuild of all of our content now runs 6 times faster than it used to.

  Use something like:

  ```xml
  <documentOptions>
      <indexAllFields>false</indexAllFields>
      <include hint="list:AddIncludedField">
        PUT YOUR FIELDS TO INCLUDE HERE
      </include>
  </documentOptions>
  ```

- For a Sitecore XP multi-site setup, Sitecore recommend splitting indexes per site to optimise performance. Whilst we saw only a small improvement from making this change in terms of the amount of time it takes to return data from our Solr indexes, the change was still valuable for the following reasons:
  - Having small index sizes means there are smaller index rebuilds. If search results are not appearing in the [cancer A-Z](https://www.macmillan.org.uk/cancer-information-and-support/cancer-types), across [Fundraising event pages](https://www.macmillan.org.uk/fundraise/find-an-event), [Mighty Hikes pages](https://www.macmillan.org.uk/mighty-hikes/choose-a-hike) or [Coffee Morning events](https://www.macmillan.org.uk/coffee-morning/events-near-you?pcode=London#g=51.5072178|-0.1275862&o=Distance%2CAscending&a=London), we now only need to rebuild much smaller indexes. This is much quicker than having to wait for a full index rebuild to complete. We get:
    - Faster rebuild times
    - Less Solr CPU usage during rebuilds
    - Reduced risk when rebuilding the indexes for an individual site (which sometimes also could mean reduced deployment times, depending on what is in the release)
  - We have moved towards Sitecore's recommended indexing architecture in line with their recommendation to create separate master and web indexes per SXA site to reduce size and increase performance of indexes while only crawling the relevant parts of the content tree.  See: [Configure SXA indexing | Sitecore Documentation](https://doc.sitecore.com/xp/en/developers/sxa/104/sitecore-experience-accelerator/configure-sxa-indexing.html) for more details.

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <p>Engineering Manager at <a href="https://www.macmillan.org.uk/" target="_blank">Macmillan Cancer Support</a>. Building digital experiences that help people when they need it most. <a href="https://www.linkedin.com/in/haraldgreve/" target="_blank">Harald</a> is a <a href="https://mvp.sitecore.com/en/Directory/Profile?id=6273813c5cf44d0efccb08dabc3db20f" target="_blank">Sitecore Technology MVP</a>. He is a certified developer for SitecoreAI and Sitecore XP.</p>
  <p>Away from the desk, he loves to be outdoors, enjoying activities such as tennis, running, hiking, or cross-country skiing. Lives in London. Loves travelling to his native Norway, particularly in winter, and to India, where his wife is from, to visit family and for the amazing food.</p>
</aside>
<!-- markdownlint-enable MD033 -->
