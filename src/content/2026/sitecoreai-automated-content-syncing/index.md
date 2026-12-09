---
title: "SitecoreAI Automated Content Syncing"
author: "Chris Sulham"
pubDate: 2026-12-09T00:00:00-05:00
description: "Scripts that use Sitecore CLI automation keys to sync content between SitecoreAI environments."
authorImage: "@/assets/authors/chris-sulham.jpg"
authorUrl: "https://www.chrissulham.com/"
socialImage: "./social.png"
---

![SitecoreAI Automated Content Syncing](./hero.jpg)

It's the holiday season in 2026, and here's yet another solution for moving content around SitecoreAI now that packages are gone. This one is a set of PowerShell scripts using Sitecore CLI. They log in with client credentials instead of a browser, so they can run automatically in CI pipelines, test setups, or agentic processes.

## Why I made this

I've been doing a lot of tinkering lately with Sitecore's agentic APIs, building a chat bot that spins off agents to accomplish tasks for marketers. If you went to my Symposium talk with Dan Murphy this year, you saw it in action.

During development I had a lot of tests, including integration tests that hit Sitecore directly. I needed a way to spin up a tree of test fixtures before the integration tests ran, so the content was in the state the tests expected. That had to be automated, and it had to run without prompting me to log in. Sitecore CLI is set up for exactly this, and with automation keys it can log in on its own. What it didn't have was a convenient way to say "take these sites from QA and put them in dev" without hand-writing module files and bouncing between environment logins. Hence, this module.

## What it does

The scripts copy content for one or more sites from a source SitecoreAI environment to a target environment. The two environments can be in the same org or in different orgs. There are three modes:

| Mode | What it does |
|---|---|
| `pull` | Pulls content from the source environment to disk |
| `push` (default) | Pushes the content on disk to the target environment |
| `sync` | Pulls from the source, then pushes to the target |

`pull` and `push` support `-WhatIf` (or `-w`) for a dry run, just like Sitecore CLI does. By default, a site sync covers more than the content tree. It also brings along the site's Helix Project level templates, branch templates, renderings, placeholder settings, settings and media, all of which are necessary for a functioning Site template in SitecoreAI.

For my purposes it was necessary to sync all of this, but for most folks I expect you'd only be acting on content. This is all configurable.

## Why not just use the Content Transfer API?

When the Package Designer was removed from SitecoreAI this summer, Sitecore pointed us to the Content Transfer API and the Item Transfer API as replacements. We have multiple modules out there already using these APIs, and it was certainly possible to automate things using them too. I went with Sitecore CLI Serialization for a couple reasons:

- **Your project already has it.** The SitecoreAI starter kit ships with the Sitecore CLI and the serialization plugin already.
- **Dry runs.** `ser pull --what-if` and `ser push --what-if` tell you what would be added, updated or deleted before anything changes. When I'm syncing content from another environment, I want to see what's going to change before I pull it in.
- **YAML files.** Having my content as files on disk means my AI assistant can read it easily, add it to context, and make decisions based on it more easily.
- **Finer control.** Serialization rules let me exclude subtrees and push behavior can be set per include. The Content Transfer API's merge strategies (`OverrideExistingItem`, `KeepExistingItem`, `OverrideExistingTree`) apply to a whole data tree.

The Content Transfer API is the better choice in some cases. But if you want a repeatable, previewable sync of a known set of sites and content that a pipeline or an agent can run, serialization is easier to work with.

## How it works

The repo has two scripts. `Sync-Content.ps1` is the entry point and handles the modes. `ContentSync.psm1` does the work: config loading, workspace generation, logins, and running the CLI.

The scripts never touch your project's own `sitecore.json`, serialization modules, or `.sitecore/user.json`. Every CLI call runs against a generated workspace in a gitignored `.work/` folder next to the scripts:

```text
.work/
  sitecore.json                         generated; plugins copied from the project
  .sitecore/user.json                   login tokens, one endpoint per environment alias
  modules/<Site>/<Site>.module.json     regenerated from the config on every run
  modules/<Site>/serialization/...      pulled YAML
```

You don't write module files yourself. Instead, each site in the config becomes a serialization module named `ContentSync.<SiteName>`. These files get generated from configuration when you run the scripts.

## Setting it up

**1. Copy the scripts into your project.** Clone [the repo](https://github.com/csulham/scai_contentsync) and copy the files into a folder next to your project's `sitecore.json`, such as `<repo>/content-sync/`.

**2. Create the config.** Copy `content-sync.config.json.example` to `content-sync.config.json`. This file is not ignored by default, so you can commit it.

```jsonc
{
  "projectSitecoreJson": "../sitecore.json",
  "defaults": {
    "source": "qa",
    "target": "dev",
    "allowedPushOperations": "CreateAndUpdate"
  },
  "environments": {
    "dev":  { "cmUrl": "https://xmc-orga-project-dev.sitecorecloud.io" },
    "qa":   { "cmUrl": "https://xmc-orgb-project-qa.sitecorecloud.io" },
    "prod": { "cmUrl": "https://xmc-orgb-project-prod.sitecorecloud.io", "protected": true }
  },
  "sites": [
    { "name": "demo" }
  ]
}
```

Environment names (`dev`, `qa`, `prod`) are defaults but you can name them whatever you want, and add more. These are what you pass to `-Source` and `-Target` arguments. The `cmUrl` is the environment's CM host from the Deploy app.

**3. Create an automation client for each environment.** In SitecoreAI Deploy, go to Credentials, choose **Environment** (not Organization), and create an Automation credential for each environment you want to sync.

**4. Give the scripts the credentials.** Either copy `content-sync.secrets.json.example` to `content-sync.secrets.json` (it's gitignored) and fill it in:

```json
{
  "dev": { "clientId": "<dev client ID>", "clientSecret": "<dev client secret>" },
  "qa":  { "clientId": "<qa client ID>",  "clientSecret": "<qa client secret>" }
}
```

or set environment variables named `CONTENTSYNC_<ALIAS>_CLIENT_ID` and `CONTENTSYNC_<ALIAS>_CLIENT_SECRET`, such as `CONTENTSYNC_QA_CLIENT_SECRET`. Environment variables take precedence over the file, which makes it compatible with CI secrets.

## Using it

```powershell
# Preview a pull from QA, then do it
.\content-sync\Sync-Content.ps1 -Mode pull -Source qa -w
.\content-sync\Sync-Content.ps1 -Mode pull -Source qa

# Preview the push to dev, then do it (push is the default mode)
.\content-sync\Sync-Content.ps1 -Target dev -w
.\content-sync\Sync-Content.ps1 -Target dev

# Pull from QA and push to dev in one go, for one site, and publish
.\content-sync\Sync-Content.ps1 -Mode sync -Source qa -Target dev -Sites demo -Publish
```

If you leave out `-Source` or `-Target`, the defaults from the config are used. The other switches are `-Sites` to limit the run to specific sites, `-Publish` to publish pushed items, `-Force` to skip the protected-target prompt, and `-ConfigPath` / `-SecretsPath` if your files live elsewhere.

For the first time, you might do the following: pull with `-w`, pull for real, push with `-w`, then push for real.

## Why site collections and not individual sites?

The default paths follow the SXA conventions for a site collection:

| Category | Default path |
|---|---|
| `templates` | `/sitecore/templates/Project/{site}` |
| `branchTemplates` | `/sitecore/templates/Branches/Project/{site}` |
| `renderings` | `/sitecore/layout/Renderings/Project/{site}` |
| `placeholderSettings` | `/sitecore/layout/Placeholder Settings/Project/{site}` |
| `settings` | `/sitecore/system/Settings/Project/{site}` |
| `media` | `/sitecore/media library/Project/{site}` |
| `content` | `/sitecore/content/{site}` |

In my case I needed all the Project-level templates, settings, and so on that get stamped out when you create a new site from an SXA site template. Without them, the content would arrive in an environment that doesn't have the templates it's built on.

If you don't need those things, switch them off in the config. If your templates and renderings are deployed with your code, that's a good reason to turn them off. If you only need one site inside a collection, point the paths at it:

```json
"sites": [
  {
    "name": "demo-site",
    "include": {
      "templates": false,
      "branchTemplates": false,
      "renderings": false,
      "placeholderSettings": false,
      "settings": false
    },
    "paths": {
      "content": "/sitecore/content/demo/demo-site",
      "media": "/sitecore/media library/Project/demo/demo-site"
    }
  }
]
```

## Be careful with production

Mark production-like environments `"protected": true`. A real push to a protected target makes you type the environment's name to continue, and `-Force` is the only way around the prompt.

Be *VERY CAREFUL* before using these scripts to sync to production. The gate only protects environments you've marked as protected. Nothing stops you from configuring production as a lower environment and skipping that check entirely.

## Running it unattended

What I built it for. To run in a pipeline, a test setup step, or from an agent:

- Put the client IDs and secrets in environment variables from your secret store instead of the secrets file.
- Use `-Mode sync`. The `.work/` folder isn't committed, so `push` only works on a machine that has already pulled.
- Check the exit code and logs. The script logs any failure, including a failed login, a bad config, or a CLI error, and the file in `logs/` has the details.

For my integration tests, that means a step before the test suite that syncs the fixture content into the test environment, so every run starts from the same tree.

## What if I want my fixtures in source control?

Perfectly reasonable question! In that case you can un-ignore the `.work/` folder and commit those `.yaml` files. Then you only need to run `push` in your automation instead of a full `sync`.

For reasons outside the scope of this post, particular to my environments and situation, I didn't set it up this way by default.

## Repository Link

<https://github.com/csulham/scai_contentsync>

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <a href="https://www.chrissulham.com/" target="_blank">Chris Sulham</a> is a Solutions Architect at <a href="https://www.velir.com/" target="_blank">Velir</a>. He has been building with Sitecore since 2008.
</aside>
<!-- markdownlint-enable MD033 -->
