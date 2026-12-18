---
title: "We built a Blazor rendering SDK for SitecoreAI. Here’s how we did it, and why."
author: "Richard Hauer"
pubDate: 2026-12-18T00:00:00-05:00
description: "How PING Works built a Blazor rendering SDK for SitecoreAI, and what to plan for if you build your own."
authorImage: "@/assets/authors/richard-hauer.jpg"
authorUrl: "https://www.linkedin.com/in/richardhauer/"
socialImage: "./social.png"
---

![We built a Blazor rendering SDK for SitecoreAI. Here’s how we did it, and why.](./hero.png)

This post is a walkthrough of how, and why, I built the Blazor SDK for SitecoreAI, designed as a thought guide for anyone who is looking to build out their own SDK. It covers the core parts you'll need to tackle and talks through how I dealt with some of the problems you're likely to face.

Supporting links for this post:

- [SitecoreAI Blazor SDK project documentation &amp; guides](https://github.com/PINGWorks-AU/SitecoreAI.BlazorSDK)
- [Sitecore API NuGet packages](https://www.nuget.org/packages?q=pingworks)
- [Sitecore API NuGet package documentation &amp; guides](https://github.com/PINGWorks-AU/sitecoreapi-dotnet-sdks)
- [Blazor BlokUI catalogue](https://blok-blazor-catalogue.ping-works.com.au/)

<!-- markdownlint-disable MD026 -->

## The motivation.

I like .NET and I'm not ashamed to say it. It's why we got into Sitecore in the first place more than 15 years ago. I've been working with it since late 2001 (yes, pre-v1, I'm very old) so I'm really used to it now ... like an old shoe or something.

When we first started working with Sitecore on ASP.NET WebForms it was really cutting edge. A comprehensive Dependency Injection system before it was cool. Pipelines for extensibility before it was cool. In-page WYSIWYG editing before it was cool. Partial page reloads before it was cool. Sitecore was a cutting edge product built on a cutting edge platform. As a .NET developer it was love at first site.

Then a lot of time went by, and the web technology landscape changed... quite a lot actually. MVC. SXA. JSS. XMC. The tech for building web sites has drifted away from its roots towards JavaScript based approaches. I learned JS and TypeScript and built a few projects, but I couldn't get away from the feeling that Angular/React/Vue etc were all designed for single-page applications and not really for the marketing sites we were building with Sitecore. It worked, but it had a smell about it I never really got over.

When I found out that Sitecore was building an ASP.NET rendering SDK for XM Cloud, as it was known at the time, I got excited. A chance to build with Sitecore on modern .NET again! But alas, the momentum of the market had moved on and I learned that efforts into the initiative would not continue due to lack of developer interest. Devastating stuff.

## The platform.

<!-- markdownlint-disable-next-line MD033 -->
[Blazor](https://dotnet.microsoft.com/en-us/apps/aspnet/web-apps/blazor) feels like modern ASP to me. I've been following the progress of Blazor since it was first released on ASP.NET Core 3. We did a few WASM builds and a few SignalR Server builds... they were good. Easy to build, easy to work with, but Blazor didn't really hit its stride until the .NET v8 release in late 2023, with Blazor hybrid modes and SSR pre-rendering in particular. By this time the .NET and Kestrel teams' focus on performance had been returning top-5 results on the [TechEmpower Benchmarks](https://www.techempower.com/benchmarks/#section=data-r23) for a few years with absolutely ludicrous results like 7 million text responses per second in October of 2023, and 28 million text responses per second in February of 2025. Read that again - that's **27,770,995 Responses <u>Per Second</u> from a .NET website**. Now, the most heavily trafficked Sitecore site I've been able to find according to some estimates is [Xfinity.com (Comcast)](https://www.xfinity.com/), generously serving around 500 million pages a month. That's not even 1 minute of effort. Now I appreciate these are not equivalent tests, but consider that the benchmark system here is 500,000x faster than needed and I think it's pretty hard to make any argument that .NET isn't fast enough for an enterprise website. **It's in the top 5, people.**

Most criticisms of Blazor were levelled at the large initial downloads of the WASM delivery, in early years often exceeding 10MB, or the challenges of scaling hot websockets with SignalR. Valid concerns, for sure. By 2023 these are all but distant memories. Even WASM deliveries are down to about 4MB now - roughly the size of that video in your banner. But with SSR and dynamic transitioning of connection types per-component we now only need a server hot for active forms - a tiny fraction of the users on the site. And while Blazor certainly doesn't have the UI Kit support that many JS frameworks do, it has millions of NuGet packages ready rolled and agency-designed websites all use bespoke UIs anyway.

It seemed like the time was right to re-assert ASP.NET's place in the Sitecore ecosystem and I couldn't resist the challenge.

## The plan.

Last Christmas my kids got me a t-shirt - it's something of a motto I live by:

![We thought it would be easy](./easy-peasy.jpg)

Back in 2019 I was lucky enough to catch Corey Smith (aka @sitecorey) and Gary Wenneker presenting 'Build JSS websites with Blazor' at SitecoreSYM. I remembered the presentation and went hunting for the repo. Seemed like a good enough place to start my journey - [the repo is still available 7 years on](https://github.com/jss-blazor/jss-blazor). With Corey's repo and Sitecore's own ASP.NET SDK in hand, I started to work out the layers. There are many platform primitives available these days for parts that Corey was forced to hand-roll, so I decided to start with a blank Blazor Web Application template and use only the latest tools and approaches available for a thoroughly modern result.

The approach for every headless CMS SDK build is roughly the same:

- create a routing engine
- gather the sitemap
- determine the page
- determine the components
- bind the data
- render
- plug in the accessories

I really wanted to be able to use Blazor for the entire project stack, so I also ended up making a Blazor Marketplace SDK and even a [Blazor port of the BlokUI component library](https://blok-blazor-catalogue.ping-works.com.au/) which is open source and available through NuGet.

There's nothing quite like a worked example, so I decided to rebuild the PING Works website on Blazor and build out the SDK and any supporting APIs at the same time. Side-by-side I also worked on a [Blazor starter kit project](https://github.com/PINGWorks-AU/sitecoreai-starter-blazor), like Sitecore's own [ASP.NET Starter Kit](https://github.com/Sitecore/xmcloud-starter-dotnet), taking the generic parts of the process and siphoning them off so that new projects would be easier in the future. If you're planning to release your own SDK this is a great approach. Firstly, it forces you to document everything so that other people can follow, which can be really hard after the fact. Secondly, it greatly increases the discipline you apply to the build; you'll be far less likely to cut corners if you have to document it and hang it out for everyone to see.

## The APIs.

I went to Sitecore's API catalogue and built .NET wrappers for almost everything. I wasn't sure what I needed, but wrapping APIs in strongly-typed injectable services seemed like a reasonable place to start and it's always good to get a bit of momentum up. AI tooling helped a lot with this part, which is largely mechanical work over well documented API surfaces.

I've made these available through NuGet and are completely free to use for anyone that wants them. Documentation for the libraries is on the [PING GitHub Repo - SitecoreAPI-DotNet-SDKs](https://github.com/PINGWorks-AU/sitecoreapi-dotnet-sdks). The source isn't available yet, but probably will be in the not too distant future. Today we have:

- SitecoreAI Pages
- SitecoreAI Sites
- Sitecore CDP Guest
- Sitecore EE Admin
- Sitecore EE Agent
- Sitecore EE Content
- Sitecore EE Events
- Sitecore EE Publishing
- Sitecore Search Discover
- Sitecore Search Experience

These roughly map to the [Sitecore API Catalogue](https://api-docs.sitecore.com/), though not every API is represented. I ended up using almost all of them in my build by the end.

## The project setup.

I decided to start with a basic Blazor Web App template on .NET 10 LTS. This sets up Blazor in SSR mode by default, with interactivity disabled unless explicitly requested, so there's no C# callback unless you, the developer, explicitly enable it through the `@rendermode` component directive. In modern Blazor interactivity is controlled on a component-by-component basis. You _can_ enable InteractiveServerMode or InteractiveWebAssembly for the whole site but since the vast majority of a Sitecore site is just content and not interactivity, we won't need that in most cases - per-component activation is actually ideal.

## The routing engine.

Indulge me for a little preamble rant here...

&lt;rant&gt;\
Blazor is a view-first architecture, not far away from the WebFormsMVP (not C) approach we used to use with Sitecore an eon ago that let us introduce TDD into ASP.NET WebForms. Many of you will be very familiar with Model-View-Controller (not P) already. This is a great pattern for an SPA style web application because it puts a code decision between the URL requested and rendered output. The Controller class determines which view to return. That's actually precisely the job of the CMS ... receive a URL request, work out what to render, bind some data, generate an HTML response. But if we already have Sitecore as the MVC, why does the View (our page components) also need their own MVC? Actually they don't, and in the vast majority of cases building an MVC website inside an MVC CMS is just a mountain of unnecessary boilerplate. It's just not the right pattern, even though it was very popular. I was never particularly fond of ASP.NET MVC for a Sitecore site as it has the exact same smell that Angular/React/Vue has today: an SPA approach to a non-SPA site.

![ASP.NET MVC was meh](./puffin.jpg)

The way I see it, a marketing site is best driven from the View. A visitor requesting a URL by way of site navigation knows what they want _to see_, that is, they are requesting a specific View. This is different from knowing what they want _to do_. It might seem like a petty distinction, but in MVC your routes represent actions ... paths map to methods where you hand off the View decision to the Controller. In our case we already know the View, we just need it built. Stay with me on this for a moment... that's EXACTLY the Blazor model. You have markup `.razor` views that are decorated with an `@page` directive which says to the engine: this HTML belongs to this URL. **Gold**. You inject services, and can bind models, but it's all driven from the View.\
&lt;/rant&gt;

Funny thing is, all that is moot now because our routing engine is actually the MVC pattern all over again. You just can't win, sometimes. 🙄 Moving on.

For our SDK, we wanted to retain all of the features that are built into Blazor already, so any `@page` definitions should supersede Sitecore-owned routes. This allows us to augment Sitecore content with native Blazor content for a side-by-side implementation of a Customer Portal or minimal APIs or custom security middleware or streamed media or anything else really. Whatever's left will then get sent to the Sitecore Layout Service.

Turns out that's actually super simple:

<!-- markdownlint-disable-next-line MD036 -->
**SitecorePage.razor**

```razor
@page "/{*RequestPath}"

<ErrorBoundary>
  <CascadingValue Value="Context">
    <DynamicComponent Type="@TemplateType" />
  </CascadingValue>
</ErrorBoundary>

@ code {
  [Parameter] public string? RequestPath { get; set; }

  private LayoutResponseContent? Context;
  private Type? TemplateType;
}
```

That's a fallback route being captured into a property at runtime, so anything that isn't an explicit page route or Minimal API route lands on `SitecorePage.razor`. So far, so good.

The next thing we need is the context from Sitecore - the JSON from the Layout Service that will tell us what we need to render. For this we reach out to the Sitecore EE Content SDK, which publishes `ISitecoreGraphQLSdk::GetLayout()` and returns us:

```csharp
public class LayoutResponseContent
{
  public SitecoreData? Sitecore { get; set; }

  public class SitecoreData
  {
    public RouteContext? Context { get; set; }
    public Route? Route { get; set; }
    public List<Device> Devices { get; set; } = [];
  }
}
```

The parsing of the `Route` that comes back from the Sitecore Layout Service is actually also pretty tricky since the `Fields` property it returns is a discriminated union. In this case that means that it can have either an Object or an Array value. While that's easily expressible in JavaScript, as a strongly-typed language C# doesn't like that too much. Luckily the custom deserialisation mechanics are handled by the `PINGWorks.SitecoreExperienceEdge.ContentSDK` package for us, so we don't need to think about it. If you're looking to build an SDK from scratch, parsing out the response from the Layout Service is one of the many complicated aspects of the build.

Once we have the results back from the Sitecore Layout Service we can cache it and store it in the `Context` field. We add an `<ErrorBoundary />` to trap any exceptions and set up a CascadingValue to allow all components in the hierarchy to gain easy access to their Context, then we grab the `Context.Route.TemplateName` which is the Sitecore template for the Page and use some attribute-based mappings to decide on the `TemplateType`.

## The page layout.

As your project gets more complicated you might like to map different Sitecore Page item templates to different layouts - the bottom-most rendered thing in our rendering stack. For starters we're just mapping everything to a simple layout called `Page` which looks like this:

<!-- markdownlint-disable-next-line MD036 -->
**Page.razor**

```razor
@inherits SitecoreTemplate<Page.ViewModel>
@inject NavigationManager NavMgr

<PageTitle> @Model.Title </PageTitle>

<HeadContent>
  <meta name="description" content="@Model.MetaDescription" />
  <meta name="keywords" content="@Model.MetaKeywords" />
  <link rel="canonical" href="@NavMgr.Uri">
</HeadContent>

<header>
  <ScPlaceholder Name="headless-header" />
</header>

<main>
  <ScPlaceholder Name="headless-main" />
</main>

<footer>
  <ScPlaceholder Name="headless-footer" />
</footer>

@code {
  public class ViewModel
  {
    public string? PageTitle { get; set; }
    public string? MetaDescription { get; set; }
    public string? MetaKeywords { get; set; }
  }
}
```

By convention we name the Razor component the same as the Sitecore Page item template and put it in a folder called `Templates`. At its simplest, we can just mimic Sitecore's XMC Next.js Page Router Layout.tsx sample. If you have a keen eye you will have grabbed a sneak peek at some of the component primitives and the binding model too.

A goal of the project was to remove as much boilerplate code as possible while maintaining maximum cohesion in the code. That is, things that work together live together. To that end I've chosen to use a `ViewModel` defined as a child class (Razor views are actually classes, that's why you can define methods and properties and fields on them). You don't have to do this, but I think it makes it much easier to read since there's only one file to look at when you need to see what's going on. More on this later.

## The field types.

For Routes (pages) and Components the Layout Service returns a collection of `Fields`. PING's ContentSDK parses these into strong types that align with the Sitecore fields you'll find in Content Editor's Template Builder. You don't actually need _every_ field as it happens, most of these are just thin veneers over a primitive that we only added so developers don't need to overthink it (and AIs can map directly and get it right). Primitives are organised by the Type of the Value they carry.

This is the class hierarchy:

![ContentSDK Fields Classmap](./fields-classmap.jpg)

In many cases the classes are just names that add no actual value to the base, but in aid of the goal of maximum readability and minimum effort, having the ViewModel types line up with the actual Sitecore Template Field types seems like it communicates intent more clearly.

```csharp
// The PasswordField is just a new name over the StringField
public class PasswordField( string? value ) : StringField( value ) { }

// The DropTreeField is just a new name over the ItemLinkField
public class DropTreeField() : ItemLinkField() { }

// The TreelistExField is just a new name over the ItemLinksField
// which itself is just a List<ItemLinkField>
public class TreelistExField( IEnumerable<ItemLinkField> collection ) : ItemLinksField( collection ) { }
```

## The component primitives.

Sitecore actually requires surprisingly few component primitives - this is what the Blazor SDK provides:

| Component Type | Description |
| --- | --- |
| ScEditingChrome | Emits the metadata needed for Pages editing |
| ScPlaceholder | Resets the cascading value SitecoreContext and renders child components |
| ScDate | Renders a Pages-editable field value based on a `DateTimeField` |
| ScFile | Renders a Pages-editable field value as an anchor (`<a />`) based on a `FileField` |
| ScImage | Renders a Pages-editable field value as an image (`<img />`) based on an `ImageField`. `srcset` capable. |
| ScLink | Renders a Pages-editable field value as an anchor (`<a />`) based on a `HyperlinkField` |
| ScNumber | Renders a Pages-editable numeric field value as raw text based on either a `DecimalField` or `IntegerField` |
| ScText | Renders a Pages-editable string field value based on an `EditableFieldValue<string>`. Encodes new-line as `<br />` by default. |
| ScRichText | Wrapper for `ScText`, but new-line encoding is disabled. |

These components are sufficient to handle the editing experience for any field kind that we've come across so far. In your custom components, use these components to enable the Pages editing experience. If you're building an SDK these are the targets to hit first.

### Special mention: ScPlaceholder

The entire component hierarchy is wrapped in a cascading value that makes the SitecoreContext available to every component in the tree. The context is itself a hierarchy and we don't want to make every component have to search for itself in the hierarchy, so we use ScPlaceholder to replace the cascading value with a new SitecoreContext that is re-homed at the level of the placeholder, with parents and siblings omitted. In this way each component's view of the context is localised to itself without any extra effort. From the component's perspective, Context means "me", not the whole page.

### Special mention: ScEditingChrome

I made an early decision to only support metadata editing for this version. I'm not sure we'll ever support Experience Editor, tbh. Either way, ScEditingChrome is tasked with emitting the necessary additional content to support editing. It supports overrides for View and Edit mode in case you don't want a default Sitecore editing experience, for example if you want to re-create edit frame buttons, at least conceptually.

Editing in Sitecore Pages is a two-part deal:

1. When editing, the Layout Service returns some content that needs to be rendered into script tags:

   ```razor
   @foreach ( var script in ClientScripts )
   {
     <script type="text/javascript" src="@script"></script>
   }
   <script id="hrz-canvas-state" type="application/json">
     {
       "itemId":"@CanvasState?.ItemId",     "itemVersion":@CanvasState?.ItemVersion,
       "siteName":"@CanvasState?.SiteName", "language":"@CanvasState?.Language",
       "deviceId":"@CanvasState?.DeviceId", "pageMode":"@CanvasState?.PageMode",
       "variant":"@CanvasState?.Variant"
     }
   </script>
   <script id="hrz-canvas-verification-token" type="application/json">
     @EnsureQuoted( CanvasVerificationToken )
   </script>

   @code {
     [CascadingParameter] public SitecoreContext Context { get; set; }

     private IReadOnlyList<string> ClientScripts => Context.Page.EditingContext?.ClientScripts ?? [];
     private CanvasState? CanvasState => Context.Page.EditingContext?.ClientData?.CanvasState;
     private string? CanvasVerificationToken => Context.Page.EditingContext?.ClientData?.CanvasVerificationToken;
   }
   ```

   This injects the Pages editor's dependency scripts, creates a JSON object that Pages can read to determine what it's supposed to be editing, and adds a verification (auth) token to allow the scripts to update Sitecore items from inside the iFrame that our system is rendered into. `EnsureQuoted()` just makes sure the output is a string with its enclosing quotes irrespective of whether Sitecore includes the quotes or not.

   We emit this through a `<SectionContent SectionName="SitecoreEditingScripts" />` element which needs a matching `<SectionOutlet SectionName="SitecoreEditingScripts" />` that should go into the `<head />` of your `App.razor`.

2. Placeholders and Fields within a component get wrapped in specially crafted `<code />` elements that Pages use to enable the authoring experience. For Fields, the opening `<code>` also contains JSON content identifying the element it wraps. Respectively they look like this:

   **Placeholder**

   ```razor
   <code type="text/sitecore" kind="open" class="scpm" chrometype="placeholder" id="@($"{PlaceholderKey}_{Guid.Empty}")" data-selectable="true"></code>
     <!-- placeholder components get rendered here -->
   <code type="text/sitecore" kind="close" id="scEnclosingTag_" class="scpm" chrometype="placeholder"></code>
   ```

   **Each Component Field**

   ```razor
   <code type="text/sitecore" kind="open" class="scpm" chrometype="rendering" id="@($"{PlaceholderKey}_{Component.Id}")" data-selectable="true">
     @FixFieldMetadata( Field?.MetaData )
   </code>
     <!-- field gets rendered here -->
   <code type="text/sitecore" kind="close" id="scEnclosingTag_r_" class="scpm" chrometype="rendering"></code>
   ```

   When I was working with the MetaData I found that the STJ serialiser I was using didn't emit the JSON precisely the way that Sitecore wanted it, and I never did figure out exactly what the issue was, so I just wrapped it up and got on with other things. If that happens to you, this is the structure I emitted to get Sitecore to play nice:

   ```csharp
   private RenderFragment? FixFieldMetadata( FieldMetaData? metaData )
   {
     if ( metaData is null )
       return @<text></text>;

      var openingChromeContent = new {
        datasource = new {
          id = metaData?.DataSource?.Id,
          language = metaData?.DataSource?.Language,
          revision = metaData?.DataSource?.Revision,
          version = metaData?.DataSource?.Version
        },
        title = metaData?.Title,
        fieldId = metaData?.FieldId,
        fieldType = metaData?.FieldType,
        rawValue = metaData?.RawValue
      };

      var str = new MarkupString( System.Text.Json.JsonSerializer.Serialize( openingChromeContent ) );
      return @<text>@str</text>;
   }
   ```

   That's pretty irritating but it does the job and there's bigger fish to fry. I'm about 95% sure the issue was just the capital "S" in `DataSource` looking at it now.

## The data binder.

Data binding is where I put the most effort. I really wanted a zero-boilerplate experience for developers and I got really close ... though not exactly zero.

Components you create can have a model... or not. If you do, the binder will create you a model of your chosen type and will try really, really hard to locate and populate the properties for you. This is a simple component example:

```razor
@inherits SitecoreComponent<PageTitle.ViewModel>

<h1> @Model.PageTitle </h1>

@code {
  public sealed class ViewModel {
    public string? PageTitle { get; set; }
  }
}
```

You have to admit, that's low ceremony.

If your string is rich text you can avoid the auto-escaping by using a MarkupString in your model, which Blazor emits verbatim:

```csharp
public sealed class ViewModel {
  public string? PageTitle { get; set; }
  public MarkupString? LeaderText { get; set; }
}
```

If you want to allow content authors to edit the value in Pages, switch the type of the property to a Field and render with an Sc\* Sitecore Component primitive:

```razor
@inherits SitecoreComponent<PageTitle.ViewModel>

<h1> <ScText Field="Model.PageTitle" /> </h1>

@code {
  public sealed class ViewModel {
    public StringField? PageTitle { get; set; }
  }
}
```

That's it. That's all there is to it. I honestly can't make it any simpler than that.

Properties are matched to Sitecore fields by name. For all the edge cases you can decorate properties with a series of attributes that give you extra control over binding, but for the most part you shouldn't really need them.

Model binders build lazily on first use and are cached by Type for the life of the application, since a Type definition can't change at runtime. I've considered build-time and design-time code generation but unless you have 10,000 components in your website the cost of the single reflection pass is only a few milliseconds in the lifetime of your app, so it's not worth the effort. The reflection pass results in the creation of Expressions that are compiled into Delegates on the fly, so there's no reflection used in the actual population of models at runtime. And, oh my god does it run fast.

There's also support for route fields, datasources, link fields, GraphQL, nested item lists... you name it.

The binding process itself is quite complicated and too much for this post, but if you'd like to learn about it hit me up and I'd be happy to share.

## The extras.

Covering page rendering is an important step, but it's only the first step. There are a lot of tendrils to building out a fully functional stack. Here's some of the things I tackled that you'll want to consider if you're taking on this challenge:

1. **Data providers** - it's just not practical to have every content element embedded into your Layout Service JSON. Lots of areas of your site are more or less static: navigation, footers, that sort of thing. For those you want to be able to connect up GraphQL-sourced content and you don't want to have to make those calls for every page, so on to...
2. **Caching** - we cache content from the Layout Service and from GraphQL transparently to the application, but that also requires sophisticated...
3. **Cache eviction** - the SDK automatically connects to your Sitecore publishing webhooks to listen for changes and dumps cache selectively for content when it's changed within a few seconds in most cases
4. **Component variants** - making an intuitive authoring experience means utilising component variants and style attributes to give authors options rather than making everything a standalone component. We made a convention for handling variants including component naming rules and namespace rules
5. **Analytics** - integrating Sitecore analytics is necessary to enable many of the more advanced features like personalisation and A/B/n testing. The Blazor SDK handles this automatically, but you can also manually trigger events by injecting `ISitecoreTracking`.
6. **Personalisation** - there's presently 3 layers of personalisation to think about: embedded personalisation that flows through the Layout Service, Sitecore Personalize and Sitecore CDP. The latter two are more complex and might require significant additional tooling.
7. **Search** - Solr is gone, but there's still several search options available. We added 2 NuGet packages to address the 2 search API surfaces: Sitecore (Discover) Search, the standalone product, and Experience Search which was recently added into the SitecoreAI portal and provides the ability to search across items of a single Template. Maybe neither of these fit your use-case perfectly and you'll need something extra.
8. **Forms** - SitecoreAI forms tool allows authors to design form flows and add them to pages. The APIs that support this return JS and HTML, not JSON, so they are designed to be injected directly into the page browser-side. For Blazor this means some JS-interop, but the Sitecore team have made a few assumptions about the page this code is being hosted in which made Forms-support difficult. We did get there but it was no fun. On the up side, we can easily add some Minimal APIs to act as the webhooks for Sitecore's Forms-data sender, so all the processing is handled in the rendering host without needing extra infra.
9. **Design Library** - this reads your component code when you build your authoring environment and allows content authors to use AI to iterate on the design. The system assumes that your components are Next.js and will only emit Next.js code from the process. We solved this with a build-time code generator that walks the render tree of your Blazor component and creates a dummy React component with the same basic markup structure and supporting model, allowing the AI to see a facsimile of the Blazor component and iterate on it. Authors then work with the AI to develop new markup, and the tooling allows the site developers to compare the generated facsimile and the AI variant side-by-side so they can see the changes that the authors want and incorporate them into a new component variant. At least, that's the theory - we hit a few hiccups in the process and, so far, the AI generated components that Design Library spits out are just nonsense. We're still working on this but it seems like something is not right during the ingestion process. Stay tuned.
10. **Authentication** - almost every site has a section that needs to be protected. Coming from Sitecore XM/XP the authentication system built into Sitecore is of no use any more. We still wanted to give authors the ability to easily control access to the pages in the environment, so we ended up adding a pick-list field to each Page item called "Role". When blank, anyone can access the page. When a role was selected the .NET middleware invokes the built-in policy based authentication system. This allows the site developers to customise any sort of authentication mechanism they want, from integrated identity-management to custom forms or simple redirects.
11. **Dictionary, Languages, Sitemap, Robots, Redirects, ErrorPages** - We run a GraphQL query when the app starts to collect the entire site map for the site, including redirects, the robots.txt content and the sitemap content. It's a pretty hideous GQL query, for the default language it looks something like this:

    ```graphql
    query {
      site {
        siteInfo( site: "sitename" ) {
          name hostname language
          redirects { pattern redirectType target isLanguagePreserved isQueryStringPreserved locale }
          routes( language: "en", after: null ) {
            pageInfo { hasNext endCursor }
            results { routePath }
          }
          robots sitemap
          errorHandling( language: "en" ) { notFoundPagePath serverErrorPagePath }
          dictionary( language: "en", after: null ) {
            pageInfo { hasNext endCursor }
            results { key value }
          }
        }
      }
    }
    ```

    This gets us a lot of routing information straight away, allowing us to deterministically avoid making requests to the Layout Service for routes that we know aren't there - like all those hacker requests looking for `.env` files. Keeping these off the Sitecore endpoint means fast 404s that remove load from our systems and less chance of hitting 429s from Sitecore throttling us. We can also build a global Dictionary helper, robots and sitemap content, and set up our middleware to respect configured Error and NotFound pages. A quirk of this is that both the Dictionary and the Routes are paged lists of content, and they page simultaneously using that `after` parameter, so you need to track _both_ result lists at once and keep calling the GQL adjusting the `after` parameter until `hasNext` is `false` on _both_.

    Another gotcha is that, actually, there's no way we found to get a list of the system's languages using the GraphQL APIs. We ended up requiring site developers to list the languages their site supports as environment variables so that we can pre-fetch the content for each language ahead of time as above, and block requests or fallback for languages and locales we know we aren't supporting, rather than sending requests to the Layout Service for content it cannot give us.
12. **Multisite support** - many of the sample React sites from Sitecore come with multisite support. We opted not to support this from a single app service. Your Sitecore environment can still have as many sites as you want - the name of the site for this App Service goes into configuration - but we decided not to support multiple sites from a single App Service. In Blazor it's trivial to build your components into a shared Razor Component Library (RCL) and use the same components in lots of sites. You can even use the exact same library to build desktop and mobile apps if you want. More than likely the decision to split the Sitecore content into multiple sites was driven by the need to vary the content, the audience or the design, in which case you'd end up building separate rendering hosts anyway. If you _do_ decide to go with multi-site support you will need to do the whole previous list of data once per site, and you also can't get the list of sites from GraphQL so that will end up as manual config too.
13. **Marketplace** - in the theme of _keeping it Blazor_ I decided to tackle the Marketplace as well, building out a separate SDK for that and porting Sitecore's entire BlokUI library to Blazor as well, including Tailwind support. We have 7 marketplace apps right now and 4 more in the works ... more than anyone at the time of writing. Every one of them is running on our Blazor SDK! Most of them are simple utilities, but by the time you read this we'll have launched our most ambitious Marketplace App yet - [JSON-LD Schema Manager](https://jsonldschemamanager.com). If you haven't seen it you should go check it out! By the way the JSON-LD Schema Manager website is also SitecoreAI, and you guessed it, also on the Blazor SDK.

## The result.

When you put all this together you get a really delightful, modern .NET development experience.

- hot reloads in development
- 15 second builds
- startup time under 10 seconds
- trivial component development process
- page delivery **under 10 milliseconds** with no output caching
- CDN not even needed
- almost ceremony-free

Try saying any of that about your last MVC site on Sitecore XM!

With images delivered through the Sitecore Experience Edge CDN, our app service only needs to handle the HTML requests and APIs. For a truly geo-distributed audience we put an app service on each side of the planet and use Traffic Manager - a DNS-based geo routing system - to manage the traffic flow and reduce latency. It costs almost nothing because it does almost nothing.

<!-- markdownlint-disable-next-line MD033 -->
You can easily combine your main website, customer portal, and API layer in a single VS project or plumb in some Azure Functions. It runs flawlessly on Linux app services and uses virtually no memory or compute ... we run most of our sites on single-instance P0 environments with Dev, Auth and Prod apps all running from a single App Service Plan with just 1 CPU. I benchmarked this setup with the full PING Works website to <u>over 2,000 pages per second</u>. Is that 27M/sec, sadly no, but it's still **200x** more capacity than Xfinity.com would need, and they do 500M pages per month. I'm going to guess it's way more than you need too. **This absolutely decimates your hosting bills.**

## The wrap-up.

All said and done, the build was quite a bit more involved than I had expected - which I should probably have expected, I guess. The main website rendering and authoring support was actually the easiest part. The APIs are well documented and there's plenty of working code to read and learn from. Supporting all the ancillary functions was where we hit the road blocks. Some of these have little documentation and were only partly implemented in the examples. Often we needed to combine information from many sources. AI helped the process but made a lot of mistakes and, in the end, only the mechanical parts - the wrapping of well-documented APIs - benefited from AI tools. The rest was good old-fashioned elbow grease and a whole lot of trial and error.

If you're about to embark on this process the first questions you should ask are "How much of the extended ecosystem do we need to support natively? What is the cost for getting all these parts working?".

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  I'm <a href="https://www.linkedin.com/in/richardhauer/" target="_blank">Richard Hauer</a>, Founder and CTO at <a href="https://www.ping-works.com.au/" target="_blank">PING Works</a> in Sydney. I have been lucky to receive <a href="https://mvp.sitecore.com/en/Directory/Profile?id=2963d2702ed3419c643a08dac705cb85" target="_blank">15 Sitecore MVP awards across the Technology, Cloud and Ambassador categories</a>. I have been a software developer and architect for almost 35 years. I have worked in many tech stacks over the years including COBOL, SQL, C++, VB, Java, and TypeScript but I like C# the most. It's not the best at everything, maybe not even the best at anything, but I find it elegant, concise, expressive and easy to read. This is the driving force behind this project.
</aside>
<!-- markdownlint-enable MD033 -->
