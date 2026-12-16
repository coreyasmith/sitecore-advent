---
title: "Micro-frontends with SitecoreAI and the Content SDK"
author: "Nick Allen"
pubDate: 2026-12-16T00:00:00-05:00
description: "Three micro-frontend patterns for SitecoreAI: build-time composition, route-level apps, and fragments."
authorImage: "@/assets/authors/nick-allen.jpg"
authorUrl: "https://www.linkedin.com/in/nickallen-thinkfresh/"
socialImage: "./social.png"
---

![Micro-frontends with SitecoreAI and the Content SDK](./hero.jpg)

My interest in micro-frontends started around two years ago, when I worked on a project that introduced me to the concept. At the time, it was a challenge to figure out how the current thinking in micro-frontend architecture could be implemented within the context of a Sitecore build. But we were able to prove on that project that you can achieve some of the core objectives and benefits of a micro-frontend architecture, which are fundamentally autonomy of teams and autonomy of deployments.

Sitecore has come a long way over the years. If you've been working with Sitecore as long as I have, then you'll know that we've gone from .NET MVC to headless, then to SaaS, and now to SitecoreAI. We've seen various incarnations of the headless SDKs, from JSS to the Content SDK, and also the ability to build framework-agnostic frontends.

Despite all of that, a lot of teams are still accustomed to building essentially one frontend application that serves one website. Any change to that requires the redeployment of the entire application, which invariably also requires coordination between the teams that own the various parts of the application.

Whilst all of that was going on, in software development we've seen the evolution of architectures such as microservices, which were about greater team flexibility, how we work with and deploy software, and how things become more composable. So why not extend all of that thinking to the frontend?

On the project I was working on, we divided the website into three core areas: editorial content, search content, and product pages. Each had its own frontend application, which could be deployed independently through its own CI/CD pipelines and could have separate code owners.

In front of those applications was Cloudflare, which accepted traffic and routed it to the necessary application based on rules.

And it worked. It gave us freedom. We could deploy changes to one section of the site without redeploying the others. We could organise development around those areas, and it reminded me of another project that I'd worked on years before, where I started to really think about organising development work horizontally versus vertically. So vertically around a business function rather than horizontally around a set of capabilities. In fact, I touched on this in my Virtual SUGCON 2020 presentation with an awesome Star Wars illustration by [Jimmy Janlen](https://somethingagileleansomething.com/2015/05/04/8-horizontal-vs-vertical-development/).

After that project was launched, I began to think more broadly about micro-frontends, the philosophy behind them, and the different ways that we might be able to implement them today. I also started looking at some of the built-in support for managing monorepos and micro-frontends in the platforms that we deploy websites to today, and how those platforms have evolved to support these types of patterns.

My aim with this article isn't to provide a definitive answer to every micro-frontend challenge, or even to say this is how you should code micro-frontends. It's to show you how to think about different approaches, to explore what's available in the typical frameworks we see in Sitecore and headless development, and how those approaches have evolved.

Essentially, we're going to look at three patterns, starting with what is, in my opinion, always a good place to start: the simplest application of a micro-frontend pattern that you can deploy today.

The second pattern is more focused on the experience I actually had, and the third looks beyond that into some of the other technologies we can leverage to bring these micro-frontend patterns into our development methodology and our SDLC.

## Pattern One: Build-Time Composition

So, without further ado, let's look at Pattern One.

Rather than going straight into how you might implement it, let's first give it a name. I call this pattern **Build-Time Composition**, and let's think about what it actually gets you.

Firstly, as I mentioned in the introduction, this is probably the simplest way to start introducing something that feels like micro-frontends into a SitecoreAI and Content SDK headless application. It doesn't deliver the full gamut of micro-frontend benefits, but it is a step in that direction.

![Pattern 1 architecture diagram](./diagram-pattern-1.webp)

Pattern One focuses on the isolation of functionality and the autonomy of individual teams working on a single application. It allows teams to have their own workflows, their own package management systems, to build separately, develop separately, and potentially also publish independently.

But the core thing to understand about Pattern One is that the end result is still a single Next.js application using the Content SDK. Everything will ultimately be bundled into that application, and any change will still require a full deployment of the entire application.

So what we're really introducing is **development autonomy and code ownership rather than isolation of deployments**.

This could be enough for some organisations. You might have separate development teams, separate squads, or people working in different locations. Again, thinking back to this idea of dividing your work vertically by business function rather than horizontally by capability.

And here's how this can work.

You might have several teams or separate squads, potentially in different geographic locations, with each team owning a set of components. Given the example I mentioned earlier, it could be that one team is responsible for product page components, another team is responsible for editorial components, and another team is responsible for search.

Each team has its own routines, perhaps its own agile ceremonies and team leads, and is responsible for managing its own pipeline of work.

That could mean each team develops its functionality within a package. This could be a separate package inside a monorepo, or those packages could be maintained in completely separate repositories, published to a public or private npm registry, and imported into the central Next.js application itself.

That would come with versioning, and the team responsible for deploying the application could decide when to adopt new package versions and when to release them.

Now, in the Content SDK, we have a single application, and we know that within the Content SDK we have a component map. That component map registers the components available to the Sitecore application.

These are components added through partial designs or directly to pages by content authors, but ultimately, all of that ends up in a server and client component map.

[Within the Sitecore CLI configuration](https://doc.sitecore.com/sai/en/developers/content-sdk/20/register-a-component-in-the-component-map.html), we have mechanisms for discovering components, such as including certain folders, excluding certain paths, or importing from packages. I'd encourage you to look into the Sitecore CLI configuration to understand exactly how that works.

But ultimately, as I say, it's just **one application, one production deployment, and one production boundary**.

However, we have multiple teams, different code owners, and build-time composition, as the pattern name suggests, and this means that we're drawing components and packages from multiple places into this single application.

This does mean that you would have one team centrally responsible for the deployment and release of the main application, but they can draw on functionality from different places.

This may seem like a step in the right direction, but it also means that each team not only owns its components but also has to own the data contract and domain model. That includes things like Sitecore templates, fields, and rendering items.

All of those serialised items need to be packaged up and bundled, so everything required to deliver that component in a specific form has to be managed by each individual team.

The principle here is to establish the ability for application ownership to extend into cross-functional capabilities rather than simply maintaining a directory of components.

I keep coming back to this idea of vertical slices of business functionality, and I think that's quite central to what we're discussing here.

As soon as you start slicing horizontally across capabilities, you can end up with all sorts of dependency issues, which can take away from what you're actually trying to achieve with team autonomy.

Now, a design system is an obvious example of something that can be shared. Even though we might slice vertically through business functionality, you may identify the need for a team responsible for the central management of a design system.

That design system could itself be a package imported by all the different teams building components.

This is part of your job as a team: to figure out which are the global, central elements that need to be owned centrally, who owns them, and which are the parts that can be carved out and federated.

We've mentioned the component map, and those are Sitecore components, but it's also true that not all components are Sitecore components. Some components are dependencies.

For example, you may have a Sitecore component representing something like a hero banner. But that hero banner, in turn, imports other components from a design system, and those components don't necessarily have to have a direct connection to Sitecore. They're simply dependencies.

However, they still require proper ownership, and this folds into the idea of the design system.

There isn't one single answer as to whether you would do this in a monorepo or in separate repositories. I think a lot of that comes down to the preferences of your individual teams and how they're used to working.

One thing to bear in mind is that if you start separating things into different repositories, sharing data or contracts between them becomes slightly more complicated, and a bit more coordination is needed around the data model.

But ultimately, I think this decision, eight times out of ten, is more about development culture and tooling preferences rather than either approach necessarily being better than the other.

You could even go slightly further and say that each team could have its own Storybook environment, as long as they're importing a centralised design language. Think of design tokens exported from Figma. There's no reason why those can't be exported into multiple Storybook instances or environments.

However, that then raises questions about where you put things like accessibility testing.

Do you repeat that in multiple places, or do you have one centralised unit that runs accessibility tests against the composed solution?

I tend to be a proponent of failing fast and failing early. If it were up to me, I'd rather each individual team were responsible for its own accessibility testing, so issues could be picked up quickly, before anybody even considers importing their components into the centralised application.

And so let's bring it back to the fundamental principles.

Even if you do all of this work in Pattern One, we still come back to the limitation that deployments go through one channel.

That doesn't necessarily mean you can't release quickly, but it does mean you're going to require a lot of coordination between teams to understand what a release is, when a release happens, and what's included in a release.

I don't think the absence of deployment autonomy makes Pattern One pointless. I think it has benefits, and I think there are reasons to do it.

But I also think the limitations are quite obvious, given the original definition of the benefits of micro-frontends.

So let's not spend any more time on Pattern One. Let's move on and talk about how we can close the gap by discussing Pattern Two.

## Pattern Two: Route-Level Micro-Frontends

Pattern Two I'm calling **Route-Level Micro-Frontends**.

This is the pattern that's based on my own project experience, the Sitecore-specific architecture around it, what that looks like in Vercel, and where there are still some trade-offs.

But before I talk about Pattern Two, it's probably important to say that everything I've already mentioned in Pattern One applies to Pattern Two in terms of code ownership, packaging, and the management of modules within an application.

Pattern Two extends that beyond code ownership into the ability to deploy independently and have runtime independence.

![Pattern 2 architecture diagram](./diagram-pattern-2.webp)

### Architecture and routing

To focus on a specific technology, let's talk about Next.js applications.

In my project, we had multiple Next.js applications that owned distinct sections of a single public website, as I've already mentioned: editorial, product, and search, which are natural examples.

It's a very clear and simple way of thinking about an application in terms of distinct vertical business functionality.

Rather than composing the application at build time, this pattern is about composition at the routing layer instead.

Effectively, a router sits in front of your Next.js applications and decides which independently deployed application will receive each request that comes into the website.

To decide whether a pattern like this would be useful for your use case, think about whether the business domain you're working in has sufficient independence to justify its own application.

### SitecoreAI architecture

If we extend this thinking into SitecoreAI or SXA architecture, you can imagine a single site collection in SitecoreAI that has multiple sites within that collection. They all share templates, renderings, etc.

Depending on how your business domain is organised by brands, you could have separate site collections per brand. That's entirely possible.

But the main thing is that you have a single site collection containing multiple sites, and each site aligns with an individual Next.js application.

As I'm sure you all know, in Sitecore, you can associate each site within a site collection with a specific rendering host, which is to say, associate it with a specific and independently deployable Next.js application.

The applications share a public domain. They share a common Sitecore authoring and content model, and they can also share content configuration from [a shared site within a site collection](https://doc.sitecore.com/sai/en/developers/sitecoreai/content-modeling-and-presentation/sitecoreai-for-developers/content-editor-items/sharing-content/share-data-sources-and-presentation-between-sites.html).

You may have independent site sections, but they all have the same header, the same footer, and perhaps some global components that they all make use of.

Those sorts of definitions can sit within a shared site, which has partial designs for headers and footers, etc.

So I think the structure is clear.

Each section of the site that has sufficient independence to justify its existence has its own Next.js application. Each Next.js application is linked to a specific site in SitecoreAI, which belongs to a site collection and has access to shared elements.

### Code ownership and dependencies

You can also organise these Next.js applications within a single monorepo containing multiple Next.js applications and shared workspace packages.

Thinking back to Pattern One, we talked about design system components and utility functions. Perhaps we have multiple teams working on multiple packages, which is why I say everything from Pattern One applies to Pattern Two.

It becomes a decision about where you're getting the most benefit from splitting your development effort into separate areas.

That will, to some extent, depend on team shape and team orientation.

You may want to have division in terms of code ownership, which then extends into the division of individual sites.

It may be that your priority requirement leans more towards the ability to deploy sections of the site independently of the others, and that you don't have a huge team, so the code ownership piece isn't as important to you.

Some of these decisions will be affected by your circumstances.

But now that we've got separate Next.js applications, there's the question of managing dependencies.

Do we need centralised control over the version of the Content SDK that we're using? Do we need a package management system such as pnpm workspaces or Yarn workspaces?

Again, I stress the point that Pattern One sits inside Pattern Two, so each independently deployed application can still be composed of shared packages.

Deployment independence doesn't necessarily mean independence of dependencies, although some applications may have dependencies because of functionality that sits inside them that the other sites don't need.

So clearly, you can have separate dependencies for separate sites or business functions, which makes it easier to address a CVE in isolation, right?

### Editing hosts and deployments

Because each site has its own rendering host, it means it can have [its own editing host](https://doc.sitecore.com/sai/en/developers/sitecoreai/environment-editing-hosts-and-rendering-hosts/the-different-types-of-editing-hosts-in-sitecoreai.html), and that can all be configured through `xmcloud.build.json`.

When you're deploying to Sitecore, you're deploying multiple sites at once. Now, because SitecoreAI supports decoupled deployments, it's much simpler to deploy just the editing host for an individual application.

If you've made one change to the frontend of, let's say, the search application, you can deploy that single decoupled editing host into Sitecore without deploying anything else, including the content management environment.

As we mentioned, a shared site can hold concepts like headers and footers, partial designs, and shared dictionary labels.

But be careful about sharing.

Sharing can be a good thing, but at the same time, if we think back to architectures like Helix, it was taking us in a direction where we were encouraged to have modular architectures to reduce dependencies and coupling between modules.

The goal here is autonomy of code ownership within teams and autonomy of deployment processes.

Think carefully before reusing too many things that may mean you suddenly find yourself in a situation where you've got more coupling than you'd like, and now you have to coordinate multiple deployments because you've changed something in the central space.

Careful thinking about shared elements is required.

### Shared domain responsibilities

Because we have multiple applications serving a single website under a single domain, one of those applications should be deemed the global application, responsible for serving content such as your `sitemap.xml`, `robots.txt`, and `llms.txt`.

Although we're routing between multiple sites behind the scenes, for your end users, bots, and everybody else out there, it's one site under one domain.

The default website would also be responsible for things like serving 404 or 500 error pages.

### Path-based routing

It's also important to understand that path-based routing is simply sending requests to different applications based on URL ownership.

That can all be done and managed in something like Cloudflare, which I'm using as the example here because that's what we worked with.

It does mean that you need something uniquely identifiable in each application to provide that routing.

If you can route based on URL, you'd route the request to the corresponding application. If you can't, you'd fall back to the default application.

But again, it depends on how your content is organised.

### Vercel and multi-zone support

This next part is based on technologies and solutions I've discovered since working on that project, which I haven't put to the test but which look promising.

Vercel specifically supports micro-frontends and multi-zones.

If you have multiple Next.js applications serving distinct paths using rewrites, reverse proxies, as in the case of Cloudflare, or edge routing, one of the downsides to this approach is that you get full document navigation.

Next.js client-side navigation for example, doesn't work as it would in a single application.

But Vercel provides some tooling around this.

For example, you can introduce [`microfrontends.json`](https://vercel.com/docs/microfrontends/configuration), which allows you to identify route ownership, integrate the applications, and handle things like local development scenarios.

To some extent, it also handles the cross-application navigation problem.

It doesn't give you full client-side navigation between applications, but it does give you [prefetching and prerendering](https://vercel.com/docs/microfrontends/managing-microfrontends) when it identifies that a request is moving between one application and another.

None of these things affect your Sitecore architecture, but they're useful additions that Vercel has provided to support this type of pattern.

If you're running multiple applications locally, you'll also need to run each one on an individual port.

You can do that by modifying each application's `package.json` file, but Vercel's tooling can simplify all of that, identify the routing rules, and set up the different ports for the different applications.

### Performance considerations

Because we cannot do true client-side navigation with this pattern, we do need to consider performance.

To some degree, this can be mitigated by making sure you're implementing best practices for caching and revalidation behaviour, or other shared persistence mechanisms.

It's just one of those things to be aware of when you're jumping between applications.

### Operations and governance

I've already talked about things that might be delegated to a central default application, like `robots.txt`, etc.

But if you've got multiple applications, it also means that each application can own its own security headers as an example.

Some applications have different Content Security Policy (CSP) requirements from others.

Rather than having one single CSP header rule that's got everything in it, this allows you to separate those CSP rules so they're targeted to the needs of each individual application.

From a governance and compliance perspective, ideally you'd want to run under a common domain, because that can simplify things like cookie scope, consent, and analytics tracking.

### Comparing Pattern One and Pattern Two

So, in short, before moving on to the final pattern, let's compare where we are.

| Consideration | Pattern One | Pattern Two |
| --- | --- | --- |
| Applications | One application | Multiple applications |
| Code ownership | Separate teams and code owners | The same code ownership principles apply |
| Deployment | Deploy the whole application | Deploy individual applications |
| Component map | Application-level component map | Application-specific component maps |
| Navigation | Navigation within one application | Potential for hard navigations between applications |
| Build and dependencies | One build with shared dependencies | Separate builds, potentially with shared dependencies |
| Release independence | Limited | High |
| Operational complexity | Lower | Higher |

I think you can see that we're getting closer now to where we want to be.

But it depends on your definition of *micro* when you're talking about micro-frontends.

Some might say that an entire application serving a search experience isn't micro enough.

And that's where Pattern Three comes in.

So let's discuss what Pattern Three can add to the mix.

## Pattern Three: In-Page Fragments

We've talked about Pattern One, which gives us autonomy of code ownership, and Pattern Two, which adds autonomy of deployments.

But as we mentioned with Pattern Two, how micro is micro?

For Pattern Three, we're effectively taking the concept of micro and going more granular, along with some of the architectural considerations that come with that.

I don't want to go so far as to call the techniques experimental, but they go beyond patterns I've implemented in production.

![Pattern 3 architecture diagram](./diagram-pattern-3.webp)

### The central idea

The idea here is that rather than treating each section of the website as its own independently deployable and owned boundary, we begin to look at individual components or pieces of a page as independently owned, deployable units.

A Sitecore author can place and configure a fragment on a page. That fragment effectively acts as a wrapper, is registered in the Content SDK component map, and knows how to load a piece of functionality that is owned and deployed by a separate team.

The fragment wrapper itself may have configuration and potentially some versioning input. However, the functionality that appears on the page has its own SDLC.

You can think of some obvious examples of where you might implement something like this.

Think of a calculator of some form, or embedding forms. Potentially, it could be something like a Salesforce Marketing Cloud form or a HubSpot form that you're embedding into the page. It could also be something like a car configurator or another specialist capability.

But that doesn't necessarily mean we can only apply this pattern to functionality of that nature.

If we take it up a level, the fragment itself can do a number of things. It can simply return HTML, it can run its own JavaScript, or it can run as an entirely embedded application.

One of the key points here is that this application can still share the same globally managed design system, so its appearance is consistent and, to the end user, it looks like a natural part of the page.

### Sitecore authoring and fragment configuration

Sitecore authors already add components to pages, and those components have data sources. Typically, we associate that data source with some content.

But when we're talking about fragments, that data source could be purely configuration. It could be configuration plus content, like labels, or ways to control the behaviour of the fragment. In other words, parameters that we can pass into the fragment.

What we end up with in the component map is simply a fragment loader for a resource.

For example, if we take something like a finance calculator, the fragment configuration could name the fragment, and the fragment key could be something like `finance-calculator`. It could equally identify some other fragment that we're loading.

That could come from a list of predetermined options.

We can pass in the idea of variants, and we can also pass in configuration.

If we're talking about a multi-market, multi-region application, which currency are we loading the calculator for, and how should this fragment behave?

Sitecore has Sitecore Forms, which is a very similar concept. We have a single form component available in the page builder, but the forms themselves are built separately. They're deployed separately, they sit on their own CDN, and the form component itself is effectively a wrapper.

So we're taking concepts that already exist in Sitecore, but perhaps making them more flexible.

There is also some similar functionality to the idea of loading fragments in Frontend as a Service or [Bring Your Own Components](https://doc.sitecore.com/sai/en/developers/sitecoreai/bring-your-own-components/bring-your-own-components.html), which is essentially a component integration pattern that already exists within the Sitecore ecosystem.

However, that doesn't mean we automatically get independently deployable component definitions.

So if we look beyond that, what might some of our integration options be?

### Option One: Iframes

Let's talk about an old technique. It's been around for a long time. We've all heard of them, and we've probably all used them in our careers: an iframe.

An iframe, whilst it has its problems, is an example of an independently hosted application that's embedded into a page as a fragment.

We've probably all built iframe components in Sitecore as well, where the data source has a form ID or a URL and embeds an external document.

There are known issues with iframes, of course.

An iframe has its own DOM and its own JavaScript environment. The browser enforces origin boundaries, and things like styling and responsiveness also require consideration and work.

So it provides simple isolation, but weaker integration.

Some of the issues, like cross-origin communication, are manageable, and there will be cases where this might be the simplest way to go.

### Option Two: Server-Side HTML Composition

Secondly, let's look at the concept of server-side HTML composition.

The fragment itself requests HTML from an independently managed endpoint.

That endpoint can accept parameters, which could be stored on the Sitecore data source.

What we get back from the endpoint isn't a complete document with its own DOM, but essentially a chunk of HTML that we can insert into the document on the server.

Again, as with everything, there are trade-offs and things we need to consider with this approach.

Interactivity could be a concern here. Loading scripts or styles, or handling events, could be challenging with this approach.

There's also the question of trust and sanitisation of the HTML that's coming back.

Conceptually, it works quite well with the idea of fragments, a fragment wrapper, and the ability to load something into the page.

We don't have the same complete document isolation that we get with iframes, but it's important to understand the trade-offs I've already mentioned.

### Option Three: Module Federation

Then we have the option of Module Federation.

Module Federation effectively means remotely loaded JavaScript modules.

This allows us to load executable modules from another independently built application, which means we get the ability to embed HTML but also to have interactivity, transferring an executable module rather than finished markup.

As you can imagine, this requires some coordination in terms of dependencies and version compatibility with the host.

This is an established pattern. However, [the Next.js integration for Module Federation (`nextjs-mf`)](https://github.com/module-federation/core/issues/3153) is in maintenance mode, with support being wound down.

Conceptually, this could be a pattern to look at, but if you're looking for officially supported Next.js integration, be aware that the Module Federation maintainers are moving away from supporting `nextjs-mf`.

The Vercel blog has an interesting article on how they approached integrating micro-frontends into their own development processes:

[How Vercel Adopted Microfrontends](https://vercel.com/blog/how-vercel-adopted-microfrontends)

### Option Four: Web Fragments

Finally, we can't discuss this pattern without discussing Web Fragments.

On [webfragments.dev](https://webfragments.dev), the project is described as a radically new architecture for micro-frontends or, in their words, a truly encapsulated, independently deployable and fate-sharing-free approach.

[The Web Fragments project](https://github.com/web-fragments/web-fragments) uses separately served HTML and related assets, along with a runtime gateway approach to integrating independent fragments.

A host, in our case the Next.js application, can identify a fragment through a custom element, and the gateway then routes requests for that fragment to an independent origin.

The idea behind this is to isolate JavaScript execution while allowing the UI to be part of a shared document rather than sitting inside an isolated iframe.

Whether there's compatibility between this approach and Sitecore or Next.js, which is really the focus of this article, is beyond its scope and would probably be an article in itself.

But if we're going to talk about a fragment-based approach, it's important that we mention the Web Fragments project, for obvious reasons.

### Choosing an integration approach

If we wrap up Pattern Three, we're essentially looking at four different integration approaches, each with its own pros and cons:

1. Iframes
2. Server-side HTML composition
3. Module Federation
4. Web Fragments

I've explained the pros and cons of these approaches, but if you're going down this particular route, I think all of them should be options on the table. You need to look at the trade-offs between them.

Whichever technique you use, there's also a question about where the content comes from.

For most of these approaches, you don't have to query back to Experience Edge to fetch content. It can be passed down into the component as parameters managed in Sitecore.

But there's always the option of making API calls back to Edge to fetch any additional information you might need.

### Sitecore authoring, personalisation and testing

From a Sitecore authoring perspective, you control the placement of the component or fragment, including which placeholder it goes into.

So we still have Sitecore page composition.

As a content author, you own the configuration: which fragment am I loading, and what parameters am I passing into it?

The editing experience can also be fully supported.

Personalisation, as long as the fragment configuration is data source-driven, can also be implemented, as well as A/B testing. Sitecore Personalize aside.

I think it's certainly a credible approach, but one that needs to be approached carefully.

## Conclusion

We've covered three patterns, so let's take it all the way back to the beginning and the purpose of micro-frontends, which is effectively to gain autonomy and independence within development and deployment teams, borrowing from some of the best practices we see in architectures like microservices.

This comes in different shapes and forms, so let's look at what each of the patterns actually gets you in reality.

Fundamentally, it comes down to **where composition happens**.

With Pattern One, composition happens at build time. We have the host application and the component map, which gives developers code contracts and ownership.

For Pattern Two, the composition point is the URL and the routing layer. This gives us greater deployment independence but also brings in additional teams, requiring consultation and coordination with platform and delivery teams.

Then there's Pattern Three, where the composition point is a page placeholder, giving us the independence of fragments that can be developed and deployed by individual teams.

In all three patterns, it's important to say that the content authoring process doesn't really change. We're still dealing with ordinary Sitecore components, whether they're added to partial designs or directly to pages by content authors.

Nothing fundamentally changes at the page layout or Edge delivery boundary.

### Choosing the right pattern

So when should we consider each of these options?

Firstly, I think we have to ask ourselves a set of questions.

**1. Is a separate team per vertical business function or domain boundary worth the effort?**

Considering our team shape, team size, and the business problems we're solving, is that level of separation justified?

If it's not, then perhaps starting with one conventional application is enough for your team. Within that application, you may still introduce elements of Pattern One for individual code ownership.

**2. Do our teams really need separate deployments?**

That's a decision you can only make based on the domain you're working in.

If separate deployments aren't necessary, or there's little benefit to them, then perhaps Pattern One, Build-Time Composition, is all you need.

**3. Can we define application boundaries using predictable and consistent URL patterns?**

If so, then perhaps it's worth considering Pattern Two and dividing your single website into zones of behaviour, somewhat similar to the terminology used in Vercel's multi-zone solutions.

**4. Is there a benefit to having individual pieces of a page independently owned and managed, with separate roadmaps and deployment pathways?**

If so, then perhaps web fragments are a pattern worth looking at, rather than breaking up the application into even smaller, granular pieces.

### Team culture and delivery

Either way, do what's within the capabilities of your team.

It's important that the move towards micro-frontend architecture is communicated in terms of what it means for cultural change, code ownership, CI/CD and DevOps, but also what it means from a release and deployment perspective.

It will inherently require additional coordination around some of the shared elements, such as design systems or package dependencies that require consistency.

If you're using separate packages published to a registry, for example, you need to consider when those packages have new versions, how they're tested, when they're tested, and when the central application updates its package version numbers.

The more you can automate around these considerations, the better.

Moving towards autonomous teams, autonomous deployments, and perhaps even web fragments gives us independence, but that doesn't mean we should stop having visibility and transparency over the system as a whole.

There's clearly a developer experience (DevX) element to this, and there's a DevOps element to it. Effectively, all elements of the software development lifecycle need to be managed.

But figure out what's right for you, and figure out where you can start.

### The value of independence

If you're able to deploy these types of micro-frontend architectures, I can tell you from my own experience that it can be very freeing to know that you can isolate work and deploy independently.

Fundamentally, that's what this is all about.

We live in a world where there's a general cultural shift towards shipping faster. Those who can ship faster make gains in whatever competitive environment they're operating in.

Because that's what all of this really comes down to. Whatever digital products you're working on, you're operating in a competitive environment.

Being able to react quickly to immediate changes or specific performance issues that are showing up in discrete parts of an application is valuable.

If you can put boundaries around your application to achieve that level of isolation, then as a team you can move so much faster.

You can respond faster and ship faster, without the feeling that every single release has to be a hugely coordinated, gargantuan effort.

As a side effect, deployment times can also come down.

### Final thoughts

I wouldn't look at the term *micro-frontends* and instantly assume that it has to mean tiny elements of a page.

**Micro can be whatever you define it to be.**

And it doesn't have to be difficult to implement.

As with many things in software development, find a starting point.

I hope you've enjoyed reading this article. I've had fun applying some of the knowledge and experience I've already gained from implementing some of these patterns, but also doing some research and going deeper into the options that are out there.

Seeing that Vercel is building support for micro-frontends is at least one indication that this is a pattern that's been around for a while but hasn't gone anywhere yet.

Sometimes, the longevity of an architectural pattern can indicate its usefulness.

And I'll leave you with that. Merry Christmas!

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <p><a href="https://www.linkedin.com/in/nickallen-thinkfresh/" target="_blank">Nick</a> discovered the web in 1998, sparking a lasting interest in design, code and user experience.</p>
  <p>He is the founder and Technical Director of <a href="https://www.thinkfresh.digital/" target="_blank">Think Fresh Digital</a>, specialising in digital architecture, engineering and strategy. A <a href="https://mvp.sitecore.com/en/Directory/Profile?id=de03851100d0498d24a608de0a416d1d" target="_blank">nine-time Sitecore MVP</a>, Nick has over 25 years of experience building web solutions.</p>
</aside>
<!-- markdownlint-enable MD033 -->
