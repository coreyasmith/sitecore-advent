---
title: "Sitecore - Unboxing Sites"
author: "Sebastian Winslow"
pubDate: 2026-12-22T00:00:00-05:00
description: "Why asmblii splits SitecoreAI solutions into Shared, Reference, and Environment sites, each with a clear owner."
authorImage: "@/assets/authors/sebastian-winslow.jpg"
authorUrl: "https://www.linkedin.com/in/sebastianwinslow/"
socialImage: "./social.png"
---

![Sitecore - Unboxing Sites](./hero.jpg)

There is something about December. A month where so many people become just a tad bit more happy, more overbearing, forgiving, kind and a lot of other equally positive adjectives. It is also a month that in many ways makes a lot seem deceptively simple.

You have presents that are meant for everyone. A few carefully chosen examples sitting on display, showing what good looks like and so forth. However, there is also the box somewhere behind the scenes, containing all the "things you need to make sure actually work" before Christmas Eve, so that the displays can appear so flawless.

Put everything into one big pile and you will probably still have Christmas. But finding the right thing at the right time becomes considerably harder - this is where the deceptively simple is called out. Where people rush in and out between each other unorganized, chaotic, trying to make sure they don't lose track of their box - their planning.

There is a surprisingly similar problem hiding inside a SitecoreAI solution. A problem that in principle scales when going from single site to multisite. How to organize a solution to maintain the simplicity, while catering for all the different boxes like documentation, test, editorial ease, reuse etc.

At asmblii, we have approached this problem, by working with three different types of site categories across our environments: **Shared sites, Reference sites and Environment sites**.

The names are less important, than the actual responsibilities behind them. One gives genuinely shared things a deliberate home. One provides working examples of how the solution is intended to be used. And one gives us somewhere to exercise and test the solution in an actual environment.

The model has given us some useful benefits. It has also come with a few pitfalls, some of which (for the time being) require people to understand the conventions and some of which we already have our build and deployment pipelines catch for us.

So, for this Sitecore Community Christmas calendar blog, let us open the three boxes one at a time.

## The first box: Shared

Most multi-site solutions eventually encounter the same apparently innocent question:

> Where should we put something that several sites need?

There has through time been a multitude of different implementation approaches to this question - and most likely still are. One simple approach often seen has been a folder named `Shared`, even though it, by itself, is not a particularly useful architectural decision.

The important part is not that something *can* be shared. It is deciding that something **is owned as a shared concern**.

As part of the Sitecore Experience Accelerator (SXA) - there is an entire concept around Shared Sites - the implementation and feature set it provides is both sound and rich. We have embraced this approach as the foundation of working with shared sites.

When multiple sites consume the same items or structures, those things have a different lifecycle from content belonging entirely to one site. A change can have consequences outside the site in which somebody happens to be working. A rename, removal or structural change may affect several sites, visitors or even functionality in features.

That is why our Shared sites are useful to us. They make that dependency explicit.

The intention is not to create a large attic where we store everything that somebody might conceivably reuse next Christmas. Quite the opposite. Putting something into Shared should be deliberate because it says something about ownership and dependency.

And that distinction becomes even more important when we move between environments, but also potentially between site groupings.

Some structures need to travel consistently through the solution. Other things genuinely belong to a particular environment, some of this still being shared and some not. If the difference exists only in somebody's head, it is remarkably easy to get wrong.

Which brings us to the second box.

## The second box: Reference

Every Christmas tree seems to have at least one ornament that somehow establishes what the whole thing is supposed to look like.

Our Reference sites play a somewhat more technical version of that role.

Documentation is useful. Screenshots are useful. A page in a wiki describing how a component should be configured is useful. However, it is also far too common that the written documentation, the provided screenshots, the wiki pages slowly digress from the solution, is not kept in sync - or just too quickly becomes the gift that got unwrapped, put on a shelf and not being part of the everyday actions slowly becomes forgotten.

Moreover, there is something especially useful about being able to say:

> This is the component. This is a known example. Go and look at it running.

And even say, without concern, to the editor, marketer, designer, developer, tester or content creator:

> By the way you can just go ahead and experiment and alter the configurations to see what happens.

That is what we want from a Reference site.

It gives us a place for hands-on, live examples of the solution. Instead of describing everything outside Sitecore, we can demonstrate relevant parts of the implementation in the same kind of context in which they are actually used.

A reference implementation can show the difference between configurations, layouts or content scenarios far more concretely than another, potentially outdated, paragraph in a document. It can give developers something to inspect, editors something tangible to understand, testers a known example against which a change can be considered, and so forth.

![Reference Site](./reference-site.png)

There is a catch, though.

The moment a Reference site becomes everyone's convenient sandbox, its value starts disappearing.

A reference is useful because we trust what it represents. If half the pages are deliberate examples and the other half are temporary experiments that somebody created three months ago and forgot about, nobody quite knows whether an unexpected result is documentation, a test or simply leftovers.

So Reference needs ownership too.

The Christmas version would be putting a beautifully wrapped display present under the tree and then gradually stuffing spare batteries, receipts and wrapping-paper scraps into the same box. Eventually the label no longer tells you very much about what is inside.

Some of that can be prevented technically - ultimately by simply resetting the site. Some of it, however, requires people to understand why the Reference site exists, to benefit even more from it.

## The third box: Environment

Then we have the things that should actually be tested before Christmas Eve.

That is where the Environment site comes in.

There is an important difference between demonstrating how something is **intended** to work and verifying how something **actually behaves in a particular environment**.

That is also the distinction we try to maintain between Reference and Environment sites.

The Reference site gives us known, understandable examples. The Environment site gives us a controlled place in which we can exercise the solution in the environment where it has been deployed with the purpose of that environment.

Not every useful verification belongs on an actual customer-facing site. And not every useful check can be performed without having a real site running in the environment.

Having a site specifically for that responsibility means we do not have to quietly turn one of the real sites into a test bench.

Depending on the solution, that can provide a home for representative test scenarios, environment-dependent behaviour, integration verification or post-deployment checks.

More importantly, it makes the purpose visible.

That last point is really what connects all three site types.

## Three sites, but really three responsibilities

Shared, Reference and Environment are easy to describe as three places in a Sitecore structure. However, that is not the part I find most interesting.

Their real value is that they give different responsibilities different names. If somebody suggests placing something in a Shared site, we can ask:

> Is this genuinely something several sites and/or environments should depend on?

If somebody changes the Reference site, we can ask:

> Are we changing the example of how this feature is intended to be used?

And if something appears in the Environment site, we can ask:

> What environmental behaviour are we trying to exercise or verify here?

Those are much better questions than simply asking which folder an item should live under. They are questions about ownership and lifecycle. And once you start looking at the model that way, the Christmas (content) tree is only half the story.

At asmblii by default we work with at least three environments; Development, Test and Production - even if they might differ in naming across clients. Adding the three categories of sites a setup at environment site level could for instance be like this:

### Development

![Development Sites](./development-sites.png)

### Test

![Test Sites](./test-sites.png)

### Production

![Production Sites](./production-sites.png)

## Let the pipeline do the boring bits

Anyone who has assembled toys late on Christmas Eve will know the danger of instructions that depend on somebody remembering or even understanding step 14.

Our Sitecore solutions have a similar property.

A convention that exists only in documentation works very well, if it is clearly understandable, right up until somebody does not know about it, forgets it, or reasonably assumes that a particular situation is different.

Some of the pitfalls in our three-site approach fall into exactly that category.

A developer needs to understand when something really belongs in Shared and especially, whether it is shared across environments or only between sites in an environment. A Reference site only keeps its value if the people working with it understand that it is not simply an unrestricted playground. The team still needs to recognise when something is environment-specific rather than part of the solution that should move predictably between environments.

Those are questions about intent. Training, reviews, governance and awareness matter.

Other rules are less philosophical.

If we can describe a rule precisely enough that the same answer should be reached every time, we can start asking why a person should be responsible for remembering it at all.

That is where our pipelines become part of the architecture.

When an item appears somewhere it should not, when something intended to be controlled by the solution crosses the wrong boundary, or when an environment-specific concern risks travelling further than intended, those are the kinds of problems where an automated check can often provide a much better safety net than another bullet point in a guideline.

Not everything should be automated simply because it can be. The useful distinction for us is between **intent**, which people still need to understand, and **repeatable rules**, which are usually excellent candidates for automation.

## Build is not deployment, and deployment is not verification

This also influences how we think about our build and deployment pipelines. It is tempting for "the pipeline" to become one large process that somehow gets a change from Git into an environment.

But several different concerns are hiding inside that sentence.

We need to know whether the solution can be built. We may want to validate whether its Sitecore structures obey the conventions we have established. We need to decide which artefacts belong in a particular deployment. We need to handle the things that intentionally differ by environment. And after deployment, there may be things we want to verify in the running solution.

Those concerns do not all belong in the same box either.

Separating them makes it easier for Shared, Reference and Environment sites to follow different rules without turning the delivery process into a collection of special cases. It also gives us opportunities to move knowledge out of people's heads and into repeatable checks. And, like most attempts at tidying things up, this does not mean the model is without its own mess.

## Where the tinsel gets tangled

There are obvious failure modes.

Something begins as site-specific content and later turns out to have another consumer, pushing it towards better being shared. Something that genuinely belongs in a Shared site becomes difficult to change because more sites depend on it than expected - or what originally was thought to be a developer maintained thing, is requested to be managed at an editorial level. A very useful Reference page slowly turns into a test fixture. Someone creates an environment-specific value in a place assumed to be consistent across deployments.

Or a probably quite familiar one: a developer or editor discovers an existing item that does almost exactly what is needed and references / uses it without realising that doing so also creates an architectural dependency.

Some of those problems are exactly why the model is useful. They force us to have the conversation. Others have led us towards more automation.

A rule that causes problems repeatedly and can be tested objectively probably deserves to become a pipeline check. A rule whose answer depends on understanding *why* somebody is doing something probably still needs a human being involved.

A question to ask, which among other things can help as a guidance in respect to this is:

> Who has the responsibility of maintaining this?

In the context of Shared sites we typically divide these into two categories. The ones that are shared across environments, default name we use is `Shared Config` and the ones that are shared between sites within an environment, default name we use is `Shared Content`. Whenever the responsibility of maintenance shifts from the development team to the editorial team, we move things out of the Shared Config site - either to Shared Content, if it is to be shared between sites, or to the Site/Sites it is to be used in a non-shared way.

The reason for this is that the Shared Config site is serialized to our repositories and moved (i.e. potentially and most likely overwritten in each environment). The downside, which needs to be understood and remembered is that moving things out of Shared Config decouples that part from the source repositories and pipelines, requiring an extra effort when relevant changes are to be implemented.

Knowing which is which is part of the architecture too.

Another example worth addressing, which can easily be automated, is ensuring that relevant elements do not get pushed through the pipelines in wrong workflow states, risking deploying for instance partial designs or shared datasource components in non-publishable states causing unexpected behavior. This can be addressed in the pipelines. At asmblii we often use Azure DevOps, which would make the pipeline look for instance something like this if introducing this validation:

![Draft Workflow State](./check-draft.png)

Other challenges could be:

- How are Final Renderings being used - is it allowed to have partial designs in Shared Config that are not solely based on shared layouts?
- Are there requirements to which language versions must exist when promoting through environments
- Are there naming conventions (company branding) that should be adhered to (which the development team potentially have less attention to or are unaware of)
- etc.

## A little more structure for Christmas

I would not claim that every Sitecore solution needs exactly these three types of sites. This is an approach we use at asmblii because the distinction helps us manage concerns that otherwise have an unfortunate tendency to blend together.

- It gives shared items an intentional home instead of making sharing an accidental property of the content tree.

- It gives us live, hands-on reference material instead of relying exclusively on documentation that exists outside the implementation.

- And it gives environment testing a deliberate home rather than borrowing whichever real site happens to be nearby.

Perhaps most importantly, the distinction follows the solution beyond the Sitecore tree. It influences how we think about ownership, source control, validation, build and deployment.

There is no magic in having three categories of sites.

The useful part is having three words for three different responsibilities: **Shared**, **Reference** and **Environment**.

Once we can name those responsibilities, we can decide which belong to people, which belong to our pipelines, and where the boundary between the two should be.

And if a little separation of concerns means fewer surprises when something is finally deployed, that seems like an appropriate thing to wish for at Christmas.

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <a href="https://www.linkedin.com/in/sebastianwinslow/" target="_blank">Sebastian Winslow</a> is a Sitecoraficionado through more than two decades, having been <a href="https://mvp.sitecore.com/en/Directory/Profile?id=bdcd306217a94d8c36e908dd7db39e79" target="_blank">Sitecore MVP since 2009</a>, living in Denmark/Copenhagen a father of three and co-founder of <a href="https://asmblii.com/" target="_blank">asmblii</a>. Having worked with Sitecore clients globally for more than 23 years across sectors and industries has provided countless "stories from the trenches".
</aside>
<!-- markdownlint-enable MD033 -->
