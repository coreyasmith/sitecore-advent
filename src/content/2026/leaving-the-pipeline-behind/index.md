---
title: "Leaving the Pipeline Behind"
author: "Klaus Petersen"
pubDate: 2026-12-20T00:00:00-05:00
description: "Moving XP pipelines, event handlers, agents, and computed fields to SitecoreAI, the Next.js or .NET way."
authorImage: "@/assets/authors/klaus-petersen.jpg"
authorUrl: "https://www.linkedin.com/in/alphaklp/"
socialImage: "./social.png"
---

![Leaving the Pipeline Behind](./hero.png)

<!-- markdownlint-disable-next-line MD036 -->
*Replacing Sitecore XP customizations in SitecoreAI – the Next.js way or the .NET way*

Coming from years of development on the Sitecore XP/XM platform, we have all praised the ability to customize – Sitecore has always been a development platform just as much as a DXP. The customization strength is what we have all loved, but we need to think about customizations in a different way when we move to SitecoreAI and the SaaS world.

I have spent many years working on other SaaS platforms as well, and have seen a lot of different ways of approaching customizations in a SaaS world. Sitecore has approaches to customizations in the SitecoreAI world as well, not least Sitecore Marketplace, but as architects and developers there are a number of other places where we have thrown in our favorite C# recipe.

This blog will try to help you understand some of the ways you need to think when you move to a SitecoreAI deployment, and how you must approach these customizations.

## Introduction

The most essential and core architectural difference is that Content Delivery servers do not exist as part of the SitecoreAI offering. Content Delivery certainly exists – but this is outside of the scope of the Sitecore delivery of SitecoreAI – it is your responsibility in setting up the headless architecture. You have different options (Next.js deployed serverless, .NET SDK or your favorite Content Delivery SDK based on the available APIs).

### Why "lift and shift" doesn't exist for XP → SitecoreAI

The core of this is that CD servers do not exist – but it is not the only change. SitecoreAI Content Management Server configuration should also change.

Technically, a lot of your CM code can still be deployed. SitecoreAI lets you ship custom code to the content management instance, so a pipeline processor or event handler that only touches authoring will often compile and run.

Whether you should is a different question. Everything you put on the CM is yours to own – and might be an obstacle in the quick-paced SaaS upgrades being shipped on Sitecore's schedule, not yours. Each change to a pipeline you did is something you need to validate – or trust the contracts will not change.

The CD side has no deployment target at all. There is no content delivery server in SitecoreAI, so every processor, resolver and provider that ran on CD has to be redesigned.

### Who this post is for

This post is for XP teams with years of custom code behind them – the architects and lead developers who know exactly which config patch makes the 404 page work, and who now have to explain what happens to it.

To keep things concrete, I use one composite example throughout: a B2B manufacturer selling machines and spare parts in 10 markets. Product data comes from a PIM, prices and stock from the ERP. The XP solution has a custom ItemResolver for /products/{sku}, a redirect module with legacy URLs from the previous platform, a nightly PIM import running as a scheduled agent, and a Solr index with computed fields for category names and price availability. If your solution looks anything like this, every section below applies to you.\
Be warned – some of the code examples might not be complete or compile straight out of the example – it is made simple for the sake of understanding.

### Start with an inventory

Before you discuss frameworks, find out what you have. Open /sitecore/admin/showconfig.aspx and save the output as showconfig.xml. That file is the merged configuration as you probably know – every patch from every module and project.

The script below lists every type outside the Sitecore namespaces, grouped and counted. Run it against both the CM and the CD configuration, because the split tells you a lot: what only exists on CD has to move to the rendering host, and what only exists on CM is a candidate for webhooks or Marketplace extensions. My experience: expect the list to be longer than anyone on the team guesses.

``` powershell
# Every processor, event handler, agent and provider that isn't Sitecore's own
Select-String -Path .\showconfig.xml -Pattern 'type="([^"]+)"' -AllMatches |
  ForEach-Object { $_.Matches } |
  ForEach-Object { $_.Groups[1].Value } |
  Where-Object { $_ -notmatch '^Sitecore\.' } |
  Group-Object |
  Sort-Object Count -Descending |
  Select-Object Count, Name
```

### What this post doesn't cover

This post is about delivery-side and integration logic. Authoring-side customizations – custom field types, Content Editor ribbons, SPEAK dialogs and other editor tooling – belong in Marketplace apps and Pages extensions. They deserve a post of their own – this one will be long enough!

## Repeating: CM Stays, CD Disappears

### What still runs on the SaaS CM, and what doesn't

The content management instance still exists in SitecoreAI, and it still runs Sitecore. Item events fire, workflows run and publishing jobs push content to Experience Edge. You can still deploy code there, which is why some teams try to keep their old event handlers and processors alive.

What disappears is everything that served a visitor. There is no CD role, so httpRequestBegin, item resolvers, link providers, controller renderings, output caching and ContentSearch queries from the website have nowhere to run. Visitors are served by your rendering host, which reads content from Experience Edge over GraphQL.

A simple rule I use when we go through the inventory: if the code runs because a visitor made a request, it must be implemented somewhere in the rendering application. If it runs because an editor or a publish did something, it becomes a webhook. If it only exists to make life easier for editors, it goes to Marketplace.

### Where your CD logic has to move: the rendering host

The rendering host is the application that answers the visitor's request. It is your code on your hosting – Vercel, Netlify, Azure App Service or a container – and it calls Experience Edge for layout and content. Everything your CD did with custom code now happens here: routing, redirects, URL generation, calls to the ERP and caching.

That is good news for your release cadence. A change to the redirect logic is a deploy of the rendering host, not a CM deployment. But it means that you own the runtime as well: hosting costs, cold starts, timeouts and monitoring are now your job.

### Choosing your rendering host: Next.js (Content SDK) vs. ASP.NET Core SDK

Sitecore gives you ~~two~~ three SDKs (well – writing this too soon – the Angular one just shipped). The Content SDK for Next.js is the primary path and the one Sitecore builds new features for. Version 2.0 requires Next.js 16 and follows its rename of middleware to proxy, so middleware.ts is now proxy.ts and the chain is composed with defineProxy. Keep that in mind when you read older JSS blog posts – the concepts are the same, but the names are not.

The ASP.NET Core SDK lets you build the rendering host in C#, with model binding, view components, tag helpers and middleware. It is open source and documented, but it is still a 0.x public alpha release. That doesn't make it unusable, but it changes the conversation about risk and support.

Then Content SDK for Angular – honestly, I have not explored that.

For each extension point below, I show both ways between Next.js and ASP.NET Core SDK, because the right choice depends less on the framework and more on your team and your business logic. I come back to the decision in "Choosing Your Path".

## Request Pipelines, Routing and Links

### httpRequestBegin, item resolvers, redirects and 404s

In our example solution, httpRequestBegin has three custom patches. A ProductItemResolver runs after the standard ItemResolver, matches /products/{sku}, looks up the product item by SKU and sets Context.Item. A redirect processor runs before it and checks the path against approximately 12,000 legacy URLs from the old platform, stored as a JSON asset. A third patch swaps the 404 handling, so a missing product shows a branded page with a search box instead of the default not-found page.

None of this can run in SitecoreAI, but most of it maps cleanly. Wildcard items plus a proxy or middleware replace the item resolver. Redirect maps on the site, or your own redirect store, replace the redirect module. And the rendering host decides what a 404 looks like, because it is the one rendering the not-found page.

### Custom link providers and URL structures

Most XP solutions I have worked on have a LinkProvider somewhere. In our example it is about 200 lines: it strips /home, lowercases everything, adds the market and language prefix, and turns product items into /products/{sku} instead of their tree path.

In SitecoreAI most of that moves into configuration. Site settings handle the host name, start item and language embedding, and the URLs Experience Edge returns already respect them. What is left – the product URL pattern – fits in a small link helper of 10–20 lines in the rendering host. Keep it in one place, because the moment two components build product URLs differently, your canonical tags and sitemap will drift.

### The Next.js way: proxy and routing

In the Content SDK, the request pipeline is the proxy chain in proxy.ts. The SDK ships proxies for locale, multisite, redirects and personalization, and you add your own where you need it. A custom proxy is the closest thing you get to an httpRequestBegin processor: it sees every request before rendering and can rewrite, redirect or decorate it.

The example below replaces the ProductItemResolver. It matches the product URL, rewrites it to a wildcard item in Sitecore and passes the SKU on in a header, so the page can fetch the right product. Order matters, just like processor order in XP, so put it after redirects to make sure legacy URLs are resolved before the product rule runs.

``` ts
// lib/proxy/product-proxy.ts
import { NextRequest, NextResponse } from 'next/server';
import { ProxyBase } from '@sitecore-content-sdk/nextjs/proxy';

export class ProductProxy extends ProxyBase {
  async handle(req: NextRequest, res: NextResponse): Promise<NextResponse> {
    const match = req.nextUrl.pathname.match(/^\/products\/([a-z0-9-]+)$/i);
    if (!match) return res;

    const url = req.nextUrl.clone();
    url.pathname = '/products/,-w-,';               // the Sitecore wildcard item
    const rewrite = NextResponse.rewrite(url, { headers: res.headers });
    rewrite.headers.set('x-product-sku', match[1]); // read in the page/component
    return rewrite;
  }
}
```

Register it in the proxy chain:

``` ts
// proxy.ts
export function proxy(req: NextRequest, ev: NextFetchEvent) {
  return defineProxy(locale, multisite, redirects, new ProductProxy(), personalize).exec(req, ev);
}
```

### The .NET way: ASP.NET Core middleware and routing

If you come from XP, this part will feel familiar. ASP.NET Core middleware is the httpRequestBegin mental model: an ordered chain of components that each get the request, can act on it, and either short-circuit or call the next one.

The redirect check below runs before the Sitecore rendering middleware, so a legacy URL never reaches Experience Edge. The store behind IRedirectStore can be loaded from Edge at startup and refreshed by a publish webhook, which I cover later. Product routing works the same way, with a route or middleware that maps /products/{sku} to the wildcard item.

``` csharp
// Program.cs – register before the Sitecore rendering middleware
app.Use(async (context, next) =>
{
    var redirects = context.RequestServices.GetRequiredService<IRedirectStore>();
    if (redirects.TryGet(context.Request.Path, out var target, out var permanent))
    {
        context.Response.Redirect(target, permanent);
        return;
    }
    await next();
});
```

## Controller Renderings and Server-Side Logic

### From controllers and repositories to GraphQL on Experience Edge

A typical XP controller rendering does two jobs at once. It reads content – the datasource, a few child items, a product's related accessories – and it runs business logic, such as calling the ERP for a customer-specific price or checking stock.

In SitecoreAI those two jobs split. Content logic moves to GraphQL on Experience Edge: the layout response includes the component's datasource, and a GraphQL query fetches whatever else the component needs from the content tree. Business logic moves to the rendering host, where it can call the ERP directly. Repositories that queried Sitecore items are usually rewritten as queries, while services that talk to external systems often survive with few changes.

### The Next.js way: data fetching in components

With the App Router, components can be async server components, so a component fetches its own data on the server without shipping extra JavaScript to the browser. The example below takes the SKU from the Sitecore datasource and the price from the ERP.

Pay attention to caching. If getPrice passes these options on to fetch, the ERP is called at most once every five minutes per SKU, and the price tag lets you purge a single price when the ERP reports a change. Without it, every page view will call the ERP – and performance will probably be bad.

``` tsx
// components/ProductPrice.tsx
import { Text, TextField } from '@sitecore-content-sdk/nextjs';
import { getPrice } from '@/lib/erp';

type Props = { fields: { Sku: TextField; Title: TextField } };

export default async function ProductPrice({ fields }: Props) {
  const price = await getPrice(String(fields.Sku.value), {
    next: { revalidate: 300, tags: [`price:${fields.Sku.value}`] },
  });
  return (
    <div>
      <Text tag="h2" field={fields.Title} />
      <p>{price.formatted}</p>
    </div>
  );
}
```

### The .NET way: view components and reusing C# business logic

This is where the .NET path has its strongest argument. Your repositories and services that talk to the ERP, the PIM or a pricing engine are plain C#, and they can survive the migration. The major change is how it is wired up: controller renderings become view components, and the model is bound from the layout response instead of from Context.Item.

In the sketch below, the Sitecore fields come from the model binder and the price comes from the same IPriceService the XP solution used. One caveat: XP code runs on .NET Framework 4.8 and the SDK targets .NET, so your code might need to be refactored a little bit.

``` csharp
public class ProductPriceModel
{
    [SitecoreComponentField] public TextField? Sku { get; set; }
    [SitecoreComponentField] public TextField? Title { get; set; }
    public PriceInfo? Price { get; set; }
}

public class ProductPriceViewComponent(IPriceService prices, IViewModelBinder binder) : ViewComponent
{
    public async Task<IViewComponentResult> InvokeAsync()
    {
        var model = await binder.Bind<ProductPriceModel>(ViewContext);
        model.Price = await prices.GetAsync(model.Sku?.Value);
        return View(model);
    }
}
```

## Events, Publishing and Background Jobs

### Common XP events

`item:saving`, `item:saved`, `item:created`, `item:deleting`/`item:deleted`, `item:moved`/`item:renamed`, `item:versionAdded`, `publish:begin`/`publish:end`, `publish:itemProcessed`.

In our example solution, an item:saving handler checks that a SKU is unique and cancels the save if it isn't. An item:saved handler pushes product changes back to the PIM, and publish:end clears the HTML cache on the CD servers and triggers a Solr re-index. Handlers like these are often the most business-critical code in an XP solution.

Each of them needs a replacement, depending on whether it has to block the editor, react to a change in the CM, or react to content that is live.

### Webhooks as the new event handlers

SitecoreAI has three kinds of webhooks, and together they cover most of what event handlers did. Webhook event handlers fire on item events such as item:saved, item:created or item:deleted and post the item data to your endpoint. Webhook submit actions run when an item reaches a workflow state or a command runs. Webhook validation actions can stop a workflow command until your endpoint approves it.

The difference from an XP event handler is that your code no longer runs inside Sitecore. It runs in your rendering host or a separate service and receives an HTTP POST, which gives you two things to plan for. First, the endpoint is public, so secure it: configure authorization on the webhook and check the token or shared secret on every request. Second, calls can fail or arrive more than once, so make your handlers idempotent – a second item:saved for the same item version should not create a second update in the PIM.

### Synchronous vs. asynchronous: only validation actions can block

The change that you need to design the most is how to block the pipeline... you don’t! An item:saving handler could cancel a save, but a webhook event handler fires without Sitecore waiting for your answer. The only webhook that can block anything is the validation action, and it only runs on workflow commands.

So the SKU check from our example has to move to the moment an item is submitted or approved. Your endpoint returns IsValid and an optional Message, which the editor sees if the command is rejected. Sitecore waits 3,000 milliseconds by default (configurable up to 10,000), and if the endpoint doesn't answer in time, the command fails. Keep the check fast and cache whatever it looks up.

Watch out for write-back loops. If an item:saved handler updates the same item through the Authoring API – to stamp a sync timestamp, for example – that update fires item:saved again. Check a marker field or compare values before you write.

``` csharp
// Workflow validation action – must answer within the timeout (default 3 s)
app.MapPost("/webhooks/validate-sku", async (ValidationRequest req, ISkuService skus) =>
{
    var sku = req.DataItem.GetField(SkuFieldId);
    var unique = await skus.IsUniqueAsync(sku, req.DataItem.Id);
    return Results.Json(new
    {
        IsValid = unique,
        Message = unique ? "" : $"SKU {sku} is already used by another product."
    });
}).AddEndpointFilter<WebhookAuthFilter>();
```

### Publishing: Experience Edge webhooks instead of publish:end

In XP, publish:end meant the content was in the web database and you could clear caches. I have on purpose not included Experience Edge for Sitecore XM in this discussion. In SitecoreAI the publish:end event on the CM still exists, but it fires when the CM is done, not when Experience Edge has the content. If you revalidate your rendering host on that event, you have a race condition and it can fetch the old version from Edge and cache it again. The result is a page that stays stale until the next revalidation, and a bug that is hard to reproduce.

Experience Edge has its own webhooks for this, with two execution modes. OnEnd fires when the publishing job finishes and sends a static body you define. OnUpdate includes the list of entities that changed – items, layout data, media – so you can revalidate only what was published. For cache invalidation and search indexing, OnUpdate is almost always the one you want.

### Scheduled tasks and agents

The nightly PIM import in our example runs as a Sitecore scheduled agent on the CM. It pulls changed products from the PIM, creates or updates items, and takes 20 minutes on a normal night.

You could keep the agent on the CM, but that is exactly the kind of code you then own through every upgrade. Move the job out of Sitecore and let it write through the Authoring and Management GraphQL API instead. Where it runs depends on how long it takes. A cron-triggered serverless function on Vercel or Netlify works for short jobs, but serverless functions have execution limits that depend on your plan and an import of several thousand products will usually hit them. For long-running work, a .NET BackgroundService, a container job or an Azure Function on a dedicated plan is the safer choice. Whatever you pick, make the import resumable, so a timeout at product 4,000 doesn't mean starting over.

### The Next.js way: API routes and serverless functions

In Next.js, webhook endpoints are route handlers in the app/api folder. They are deployed with the rendering host and run as serverless functions on most hosts, which makes them a good fit for short, reactive work: revalidating cache tags when Edge publishes, forwarding a change to the search index or notifying another system.

The example handles an Edge OnUpdate webhook. It checks a shared secret, loops through the updated entities and revalidates the matching cache tags. It does nothing slow, and anything that takes more than a few seconds should go to a queue or a background job instead of running inside the request.

``` ts
// app/api/edge-webhook/route.ts – Experience Edge webhook (OnUpdate)
import { revalidateTag } from 'next/cache';

export async function POST(req: Request) {
  if (req.headers.get('x-webhook-secret') !== process.env.EDGE_WEBHOOK_SECRET)
    return new Response('Unauthorized', { status: 401 });

  const body = await req.json();
  for (const u of body.updates ?? []) {
    // entity_definition is e.g. "Item" or "LayoutData" – verify payload shape
    revalidateTag(`sc:${u.identifier}`);
  }
  return Response.json({ ok: true });
}
```

### The .NET way: minimal APIs and hosted services

In ASP.NET Core, the same webhook endpoints are minimal API routes, like the validation action shown earlier. The bigger difference is hosted services. Because an ASP.NET Core rendering host is a long-running process rather than a set of functions, a BackgroundService can run the nightly PIM import inside the same application, with the same dependency injection and logging as the rest of the site.

That is convenient, but it comes with a trade-off. If you scale the rendering host to three instances, you get three imports unless you add a distributed lock or move the job to its own worker. For most teams, a separate worker service that shares the same class libraries is a cleaner setup.

``` csharp
// Nightly PIM import as a hosted service
public class PimImportService(IServiceScopeFactory scopes, ILogger<PimImportService> log)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromHours(24));
        do
        {
            try
            {
                using var scope = scopes.CreateScope();
                var importer = scope.ServiceProvider.GetRequiredService<IPimImporter>();
                await importer.RunAsync(ct); // writes via the Authoring GraphQL API
            }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                log.LogError(ex, "PIM import failed");
            }
        } while (await timer.WaitForNextTickAsync(ct));
    }
}

// Program.cs
builder.Services.AddHostedService<PimImportService>();
```

## Search and Indexing

### Computed fields and ContentSearch without a CD

Our example's Solr index has computed fields for category names, price availability from the ERP and a flattened list of compatible machines. On XP, those were calculated when the item was indexed, inside Sitecore's indexing pipeline.

In SitecoreAI there is no ContentSearch API for your website to query and no indexing pipeline to hook into. The computed fields still exist, but they move into your own indexer – the code that builds the search document before it is sent to the index. The logic is often the same, except that it reads from Edge GraphQL and your external systems instead of from Sitecore items.

### Options: Edge GraphQL search, Sitecore Search or an external index fed by webhooks

You have three realistic options. Experience Edge GraphQL supports basic search and filtering, which is enough for a news list or a simple site search but not for faceted product search. Sitecore Search is Sitecore's own search product, with crawlers, AI ranking and a separate license. The third option is an external index – Algolia, Elasticsearch, Azure AI Search or our own Interakt – fed by your code.

If you choose an external index, the same Edge OnUpdate webhook that revalidates your cache can drive it. For each updated item, fetch the full data from Edge, build the search document and push it. Deleted items come through the same payload, so remove them from the index too. The function below is where your computed fields live now.

``` ts
// The "computed field" now lives here
async function toSearchDocument(itemId: string) {
  const item = await edge.request(PRODUCT_QUERY, { id: itemId });
  return {
    id: item.id,
    title: item.title.value,
    url: item.url.path,
    categoryNames: item.categories.targetItems.map((c) => c.name), // was a computed field
    hasPrice: (await erp.getPrice(item.sku.value)) != null,          // was a computed field
  };
}
```

## Choosing Your Path

### The matrix of choices

The matrix below sums up the extension points from this post. Effort is a rough indication for a typical XP solution – and is of course just my indication of complexity.

| Extension point                 | XP usage                                       | Next.js                                               | .NET                                                | Effort      |
|---------------------------------|------------------------------------------------|-------------------------------------------------------|-----------------------------------------------------|-------------|
| httpRequestBegin / ItemResolver | Custom URL resolution, redirects, 404 handling | Custom proxy in proxy.ts + wildcard items             | Middleware before the Sitecore rendering middleware | Medium      |
| LinkProvider                    | URL format, market and language prefixes       | Site settings + link helper                           | Site settings + link helper                         | Low         |
| Controller rendering            | Content queries + ERP calls                    | Async server component + GraphQL                      | View component + existing C# services               | Medium–High |
| item:saving (cancel)            | Validation that blocks a save                  | Webhook validation action (route handler)             | Webhook validation action (minimal API)             | Medium      |
| publish:end                     | Cache clearing, re-indexing                    | Edge OnUpdate webhook + revalidateTag                 | Edge OnUpdate webhook + cache eviction              | Low–Medium  |
| Scheduled agent                 | Imports and sync jobs                          | Cron route for short jobs, external job for long ones | BackgroundService or separate worker                | Medium      |
| Computed index field            | Derived search data                            | Indexer fed by Edge webhook                           | Indexer fed by Edge webhook                         | Medium–High |

### When the .NET rendering host makes sense, and when it doesn't

The .NET rendering host makes sense when the business logic is a core part of your solution and it is already written in C#. Pricing rules, configurators and customer-specific assortments can take time to rewrite, and porting them to .NET is usually much cheaper than rewriting them in TypeScript (well – these times of AI might have changed that – but that's a completely different story...). It also makes sense when the team has no React experience and no plans to build it, and when you have long-running background work that fits poorly in serverless functions.

The arguments against can also be found. The ASP.NET Core SDK is still a 0.x alpha, the community around it is small, and new features – analytics, personalization and search packages, AI coding guides – land in the Content SDK first. Most examples, starter kits and partner integrations assume Next.js. If your custom code is mostly routing, URLs and cache clearing, there is little C# worth keeping, and Next.js is the safer long-term choice.

A hybrid is also possible: a Next.js rendering host for the website, and a .NET worker service for imports, webhooks and integrations that reuses your existing libraries. For a solution like our example, that is often the setup I would recommend and one we often use.

## Conclusion and Key Takeaways

Leaving the pipeline behind doesn't mean leaving your customizations behind. Most of what your XP solution does still has to happen. It happens in a different place, is triggered by a different mechanism and is owned by a different part of your architecture – but it is still yours to define and own. The short version of my advice would be...:

- Start with the inventory. Run the showconfig script on both CM and CD before anyone picks a framework.

- Use the simple split: request-time logic goes to the rendering host, event logic becomes webhooks, and editor tooling goes to Marketplace.

- Move blocking validation into the workflow. Only validation actions can stop anything, and only on workflow commands.

- Use Experience Edge OnUpdate webhooks for cache and search, not publish:end on the CM, because only Edge knows when content is live.

- Choose Next.js by default, and .NET when you have C# business logic worth keeping – or combine the two.

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <p><a href="https://www.linkedin.com/in/alphaklp/" target="_blank">Klaus Petersen</a> is Global CTO at <a href="https://www.alpha-solutions.com/en" target="_blank">Alpha Solutions</a>, a digital commerce and AI consultancy with offices in Copenhagen, Oslo, New Jersey, Dallas and Los Angeles. He has worked with Sitecore since the early days in version 4 and has been a <a href="https://mvp.sitecore.com/en/Directory/Profile?id=36756286c6604f9cc42508dabe1bd32b" target="_blank">Sitecore MVP every year since the program started</a>. He is also the only holder of the <a href="https://www.alpha-solutions.com/en/news-articles/sitecore-mvp-red-jacket" target="_blank">Sitecore MVP Red Jacket</a>. Alongside Sitecore, he has spent many years on SaaS commerce and content platforms, which is where his view on "customize less, integrate more" comes from. Today he helps clients plan their move from XP to SitecoreAI and decide what to rebuild, what to reconfigure and what to leave behind.</p>
  <p><a href="https://www.linkedin.com/in/alphaklp/" target="_blank">Connect with Klaus on LinkedIn</a></p>
</aside>
<!-- markdownlint-enable MD033 -->
