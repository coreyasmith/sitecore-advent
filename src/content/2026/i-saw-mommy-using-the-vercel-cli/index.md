---
title: "I Saw Mommy Using the Vercel CLI"
author: "Rob Ahnemann"
pubDate: 2026-12-25T00:00:00-05:00
description: "Lesser-known Vercel CLI commands for SitecoreAI architects: webhooks, crons, redirects, agent, and bisect."
authorImage: "@/assets/authors/rob-ahnemann.jpg"
authorUrl: "https://www.linkedin.com/in/robahnemann/"
socialImage: "./social.png"
---

![I Saw Mommy Using the Vercel CLI](./hero.jpg)

If you’ve been working with SitecoreAI, you’ve likely also been working with Vercel.  It’s straightforward to set up and configure, has amazing support for Next.js, and the UI is super clean.  And it has a pretty neat CLI for you to use.  Hopefully you’ve used it.  If not…you need to use it. Or else.

You probably know `vercel dev` and `vercel build` and probably even `vercel link`.  Telling you about these mainstream commands would be a gift in itself.  But you can go read about them elsewhere.  Like the [official docs](https://vercel.com/docs/cli).  I’ll wait.

![Sleepy Santa](./santa_waiting.jpg)

<!-- markdownlint-disable-next-line MD033 -->
But the reason you’re here, nay, the reason we’re all here, is because there are a set of CLI commands that every SitecoreAI Architect should know about.  They’re well off the beaten trail, though.  Why? I don’t know.  It’s a Holiday Mystery<sup>TM</sup>.   So pull up a recliner and grab your eggnog as you sit back and enjoy a tale of nerdy merriment.

## Vercel Webhook

The first command is `vercel webhook`.  Webhooks are nothing new to Sitecore Architects.  It’s how Forms data is passed to an endpoint. It’s how Edge communicates when content is published.  But not everyone knows that Vercel can raise webhooks of its own.  Admit it, you didn’t know that.  It’s ok.  You can get events for almost anything.  Deployments, Projects, Domains and even things like [Feature Flags](https://vercel.com/docs/flags).  Say you wanted to alert a Slack channel when a deployment was completed.   Take this simple code running on your site under `/api/webhooks/vercel`:

```typescript
import { createHmac, timingSafeEqual } from 'node:crypto';
import { NextRequest, NextResponse } from 'next/server';

type VercelWebhookEvent = {
  id: string;
  type: string;
  createdAt: number;
  payload: {
    target?: 'production' | 'staging' | null;
    deployment?: { id: string; url: string; name: string };
    links?: { deployment?: string; project?: string };
  };
};

export async function POST(req: NextRequest) {
  const secret = process.env.VERCEL_WEBHOOK_SECRET;
  if (!secret) {
    return NextResponse.json({ error: 'VERCEL_WEBHOOK_SECRET not set' }, { status: 500 });
  }

  const body = await req.text();
  const expected = createHmac('sha1', secret).update(body).digest('hex');
  const received = req.headers.get('x-vercel-signature') ?? '';

  const valid =
    received.length === expected.length && timingSafeEqual(Buffer.from(received), Buffer.from(expected));
  if (!valid) {
    return NextResponse.json({ error: 'invalid_signature' }, { status: 403 });
  }

  const event = JSON.parse(body) as VercelWebhookEvent;
  const { deployment, target, links } = event.payload;
  const summary = `${event.type} ${target ?? 'preview'} ${deployment?.url ?? ''} ${links?.deployment ?? ''}`.trim();
  console.log('[webhook:vercel]', summary);

  // Forward to Slack/Teams so the content team knows when your release was a success or if a coworker's fails.
  if (process.env.SLACK_WEBHOOK_URL) {
    await fetch(process.env.SLACK_WEBHOOK_URL, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ text: summary }),
    });
  }

  return NextResponse.json({ received: true });
}

```

Simple enough.  That just posts a summary of a successful or failed deployment to that Slack Webhook URL.  And how would you link that webhook using the CLI?

`vercel webhooks create https://<your-prod-domain>/api/webhooks/vercel --event deployment.succeeded  --event deployment.error  --project <project_id>`

You’ll see something like this:

![Screenshot of a Webhook Creation Dialog](./advent_webhook_created.png)

And you should be able to see this now with the `vercel webhooks inspect <id>` command.

![Screenshot of a Webhook Details Dialog](./advent_webhook_inspect.png)

Could you handle deployment webhooks with something like Jira or ADO? For sure.  But what if someone went in to redeploy a project from the UI to update an environment variable?  You’ll know *every* time now.

![Nice Lady with a song that is totally overplayed](./maria_waiting.jpg)

## Vercel Cron

Our next hidden gem is the `vercel cron` command.  This allows you to set up cron jobs directly on Vercel. The example below allows a scheduled refresh of key pages in the site that are stored in an environment variable. Imagine a News Landing Page that isn’t automatically refreshed every time a News Article is published.  You may want to keep this up to date regardless of traffic on your site.

```typescript
import { NextRequest, NextResponse } from 'next/server';

// Paths to warm after a deployment or on a schedule. Comma-separated, e.g. "/,/about,/products".
const DEFAULT_PATHS = ['/'];

/**
 * Vercel Cron target. Requests key Sitecore-rendered pages so the first real visitor
 * after a revalidation does not pay the Experience Edge round trip.
 *
 * Vercel sends `Authorization: Bearer <CRON_SECRET>` when the CRON_SECRET env var is set.
 */
export async function GET(req: NextRequest) {
  const secret = process.env.CRON_SECRET;
  if (!secret || req.headers.get('authorization') !== `Bearer ${secret}`) {
    return NextResponse.json({ error: 'unauthorized' }, { status: 401 });
  }

  const paths = process.env.WARM_PATHS?.split(',').map((p) => p.trim()).filter(Boolean) ?? DEFAULT_PATHS;
  const origin = req.nextUrl.origin;

  const results = await Promise.all(
    paths.map(async (path) => {
      const started = Date.now();
      try {
        const res = await fetch(new URL(path, origin), { cache: 'no-store' });
        return { path, status: res.status, ms: Date.now() - started };
      } catch (error) {
        return { path, status: 0, ms: Date.now() - started, error: String(error) };
      }
    })
  );

  const failed = results.filter((r) => r.status < 200 || r.status >= 400);
  console.log('[cron:warm-cache]', JSON.stringify(results));

  return NextResponse.json({ warmed: results.length, failed: failed.length, results }, { status: failed.length ? 207 : 200 });
}
```

To add a cron job, use:

`vercel crons add --path /api/cron/warm-cache --schedule "*/30 * * * *"`

This will actually just update your vercel.json file to add in the new cron job. You’ll need to deploy it to production, though.  And if you’re having trouble with cron timing syntax…that’s ok. It means you’ve gone outside to touch grass in your life.  If you’re like the rest of us, you can visit <https://crontab.cronhub.io/> and play around with some values and see what does what.

If you wanted to test this out once it’s deployed, simply run `vercel crons run /api/cron/warm-cache` and watch the world turn.

## Vercel Redirects

Our third command is the `vercel redirects` command. It’s no secret there’s a bunch of different ways to do redirects in SitecoreAI.  You can use SXA redirects, you can use CDN redirects if you put a CDN in front of Vercel, and you can use Vercel itself with either middleware or configuration.  There’s a whole section of the vercel.json for this: <https://vercel.com/docs/routing/redirects/configuration-redirects>.

But maybe you’ve found yourself in a little bit of a scramble, or your boss came to you and said "Holy crap, Rob. We need to add a production redirect now. Someone renamed the Merp Page and should be viewing the Derp Page!  THIS IS URGENT!"  While it’s tempting to respond with "Why don’t you ask your new favorite employee Claude?", you realize that job security at this time in your life is pretty important.  So you run the following:

`vercel redirect add /merp /derp`

You’ll get a nice little wizard that helps you fill in all the details:

![A screenshot of the redirect CLI response](./advent_redirect_create.png)

Once you’re done, you can deploy it to production and it takes immediate effect.  No publish required.  You can even see it from the Vercel UI:

![A screenshot of the Vercel Redirect dialog](./advent_redirect_view.png)

If you’re really a glutton for punishment, there’s even an ability to add redirects with a CSV using the following format outlined here: <https://vercel.com/docs/cli/redirects#file-formats>.

`source,destination,status,caseSensitive,preserveQueryParams`

*Note: the limit of 10,000 redirects still applies.  If you have more than 10,000 redirects, your boss probably should take away your production access and go ask his favorite employee where he went wrong. You're also getting coal.*

![A screenshot of a classy gentleman taking care of his stuff](./redirects_full.jpg)

## Vercel Agent

Fourth up is the `vercel agent` command. This is super quick, and super easy.  It adds some Vercel best practices to your AGENTS.md file, which can be quite nice when it comes to using AI in your development life.  Run it simply with:

`vercel agent`

Here’s what it added to mine:

```markdown
<!-- VERCEL BEST PRACTICES START -->
## Best practices for developing on Vercel

These defaults are optimized for AI coding agents (and humans) working on apps that deploy to Vercel.

- Treat Vercel Functions as stateless + ephemeral (no durable RAM/FS, no background daemons), use Blob or marketplace integrations for preserving state
- Edge Functions (standalone) are deprecated; prefer Vercel Functions
- Don't start new projects on Vercel KV/Postgres (both discontinued); use Marketplace Redis/Postgres instead
- Store secrets in Vercel Env Variables; not in git or `NEXT_PUBLIC_*`
- Provision Marketplace native integrations with `vercel integration add` (CI/agent-friendly)
- Sync env + project settings with `vercel env pull` / `vercel pull` when you need local/offline parity
- Use `waitUntil` for post-response work; avoid the deprecated Function `context` parameter
- Set Function regions near your primary data source; avoid cross-region DB/service roundtrips
- Tune Fluid Compute knobs (e.g., `maxDuration`, memory/CPU) for long I/O-heavy calls (LLMs, APIs)
- Use Runtime Cache for fast **regional** caching + tag invalidation (don't treat it as global KV)
- Use Cron Jobs for schedules; cron runs in UTC and triggers your production URL via HTTP GET
- Use Vercel Blob for uploads/media; Use Edge Config for small, globally-read config
- If a deployment URL returns a Vercel Deployment Protection 401/403, retry the same URL with `vercel curl <url>`; don't disable protection or manage bypass secrets manually
- Add OpenTelemetry via `@vercel/otel` on Node; don't expect OTEL support on the Edge runtime
- Enable Web Analytics + Speed Insights early
- Use AI Gateway for model routing, set AI_GATEWAY_API_KEY, using a model string (e.g. 'anthropic/claude-sonnet-4.6'), Gateway is already default in AI SDK
  needed. Always curl https://ai-gateway.vercel.sh/v1/models first; never trust model IDs from memory
- For durable agent loops or untrusted code: use Workflow (pause/resume/state) + Sandbox; use Vercel MCP for secure infra access
<!-- VERCEL BEST PRACTICES END -->
```

Once I added this, I told my new friend Claude (I poached him from my boss) to see that I updated that file and to take another look at my repository for any improvements.  Claude actually noted my Slack webhook needed a tweak:

![A screenshot of a developer UI for changing code blocks](./advent_agents_change.png)

How’s that for some pertinent feedback?

## Vercel Bisect

Our final command for the day is the `vercel bisect` command.  Sure, you may sound like a crazy nerd for saying you’re going to “go bisect me some vercels” but bisect is actually pretty cool. Sometimes you break the build. Ok, you don’t ever break the build, but you’re going to be called in to figure out what the hell happened when someone ELSE broke the build.  And that’s sometimes a total pain because you have to track down WHEN something broke.  Once you track down when, you can trace it back to a commit, and then you can blame a friend for being lazy or using Haiku to help code.  Ok, so let’s set this up for you.

You have a script called `bisect-check.sh` which you use to check whether or not the site is good or bad. This could be pretty much any bash script. In the script below, we’re going to check the “/healthz” endpoint. 200 is good. Anything else is bad. This looks like the following:

```bash
#!/usr/bin/env bash
#
# Exit codes follow the bisect contract: 0 = good, non-zero = bad, 125 = skip.
# Checks that /healthz answers {"status":"ok"} without going through the Sitecore proxy.
# /healthz never calls Experience Edge, so any other answer is a regression in this app,
# and the check works with or without a SitecoreAI instance behind the deployment.
#
# The deployment URL is read from $1, then $VERCEL_BISECT_URL, then $URL.
# Confirm how your CLI version passes it with `vercel bisect --help`.

BASE_URL="${1:-${VERCEL_BISECT_URL:-${URL:-}}}"
if [ -z "$BASE_URL" ]; then
  echo "bisect-check: no deployment URL supplied, skipping" >&2
  exit 125
fi
case "$BASE_URL" in
  http*) ;;
  *) BASE_URL="https://$BASE_URL" ;;
esac

# Deployment URLs (including production ones) sit behind Deployment Protection by default.
HEADERS=()
if [ -n "$VERCEL_AUTOMATION_BYPASS_SECRET" ]; then
  HEADERS=(-H "x-vercel-protection-bypass: $VERCEL_AUTOMATION_BYPASS_SECRET")
fi

BODY_FILE="$(mktemp)"
trap 'rm -f "$BODY_FILE"' EXIT
STATUS=$(curl -s -m 20 -o "$BODY_FILE" -w '%{http_code}' "${HEADERS[@]}" "${BASE_URL%/}/healthz")

# Skip Unreachable, or blocked by Deployment Protection.
# If every deployment skips with 401/403, set VERCEL_AUTOMATION_BYPASS_SECRET.
if [ "$STATUS" = "000" ] || [ "$STATUS" = "401" ] || [ "$STATUS" = "403" ]; then
  echo "Check: HTTP $STATUS from $BASE_URL (unreachable or protected), skipping" >&2
  exit 125
fi

if [ "$STATUS" = "200" ] && grep -q '"status":"ok"' "$BODY_FILE"; then
  echo "Check: GOOD $BASE_URL"
  exit 0
fi

echo "Check: BAD $BASE_URL (HTTP $STATUS)"
exit 1
```

Pretty simple, and I’m not going to explain it for you. Throw it into ChatGPT if you want!

Now, we know we have a set of deployments like so:

![A list of deployments from the Vercel CLI](./advent_bisect_list.png)

I know it was working at "kn7orz0qt" and I just checked it at the latest "81k5tlm98".  Someone broke it somewhere between the two, but I’m too lazy to check all the ones in between.  Yes, this is only five deployments.  Imagine if you had 50. Or 100. It would be…annoying at best. Let’s run bisect:

`vercel bisect --good https://site-kn7orz0qt-<project>.vercel.app --bad  https://site-81k5tlm98-<project>.vercel.app --run ./scripts/bisect-check.sh --path /`

You’ll see something along these lines:

![The results from the bisect CLI command](./advent_bisesct_output.png)

After looking at the commit that was linked to that deployment, you can clearly see that the change introduced (it was a lazy, lazy change) broke the healthcheck.  In reality, it’s not going to be as black and white as this, and content might be involved, too. But it gives you a good starting point to hunt, which is about all you can ask for these days.  That and some wicked spiked eggnog.

We're at the end of our journey. You've migrated from the Naughty List to the Nice List.  You've decked all the things that need decking.  Consider this day a victory as you spring forth and Vercel CLI all the things.  Happy Holidays!

![Not the author for sure](./yum.jpg)

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  <p><a href="https://www.linkedin.com/in/robahnemann/" target="_blank">Rob</a> leads the Sitecore Practice at <a href="https://www.epam.com/" target="_blank">EPAM</a>. He's a professional nerd and also the author/owner over at <a href="https://rockpapersitecore.com" target="_blank">Rock, Paper, Sitecore</a>. Rob is a <a href="https://mvp.sitecore.com/en/Directory/Profile?id=dc00b45f3780415a695d08de252ca6a3" target="_blank">10x Sitecore MVP</a>, which may be as hard to swallow as Grandma Ahnemann's fruitcake.</p>
  <p>When not nerding out over all the technology bits, Rob likes to play with his dogs, volunteer with his kids' Band Programs and count down the days until AI takes over the world. He makes sure all his prompts include "Please" and "Thanks".</p>
</aside>
<!-- markdownlint-enable MD033 -->
