---
title: "Single and Multiline Text Fields in Sitecore: The HTML Dilemma"
author: "Marcel Gruber"
pubDate: 2026-12-08T00:00:00-05:00
description: "How to properly support a few bits of markup in single and multiline text fields in SitecoreAI."
authorImage: "@/assets/authors/marcel-gruber.jpg"
socialImage: "./social.png"
---

![Single and Multiline Text Fields in Sitecore: The HTML Dilemma](./hero.png)

<!-- markdownlint-disable-next-line MD026 -->
## Introduction;

Sometimes you need to support just a few bits of HTML in a plain text field: a `<sup>`, `&trade;`, or `<a>`. Anyway, full on switching to a Rich Text field opens the gates of hell. Slapping on `dangerouslySetInnerHTML` works, but it is, in fact, `dangerous`, and it has issues. A good solution is surprisingly simple, but it's easy to get wrong. In this post, I go over some technical trivia and gotchas, and I propose a few solutions.

## The Rich Text Field: A Cambrian Explosion of Complexity

The golden rule has always been: avoid Rich Text fields whenever possible. Give content authors as simple a field type as possible, lest they screw something up (they will). The pasting of formatted text from Word into rich text fields is so common, so quintessential, that robots may continue the practice as a way to honor traditions.

Further, as of November 2026, SitecoreAI's new rich text editor (CKEditor) [does not yet support](https://doc.sitecore.com/sai/en/developers/sitecoreai/content-modeling-and-presentation/sitecoreai-for-developers/pages-configuration/customize-the-rich-text-editor-toolbar.html#available-toolbar-items) the ability to paste in formatted text from Word and have it cleaned up automatically.

<!-- markdownlint-disable-next-line MD033 -->
<iframe src="https://www.youtube.com/embed/XL7iYqw0GNk" title="Why Pastor Meme" style="width: 100%; max-width: 360px; aspect-ratio: 9 / 16; border: 0; display: block; margin: 0 auto;" allow="autoplay; encrypted-media; picture-in-picture" allowfullscreen></iframe>

If you want that functionality in SitecoreAI, you'll need to use the Legacy Content Editor.

And so the ancestral trauma continues.

## Some Real Use Cases

Specific examples of actually reasonable use cases that I have actually seen in the wild:

- Character references and HTML entities: `&copy;`, `&trade;`, `&mdash;` (`©`, `™`, `--`)
- Inline elements:
  - `<br>`
  - `<sup>` / `<sub>`
  - `<em>` / `<strong>`
  - `<span>`
  - `<a>`

We need a way to support such a subset of HTML in single and multiline text fields. Before we solve for that, it helps to understand what is actually happening at the rendering layer.

## Sitecore Field Types vs JSS/Content SDK Component Types

In Sitecore (the CMS) you have your three text field types:

1. Single Line Text
2. Multiline Text
3. Rich Text

In JSS/Content SDK (the head application framework), you get two OOB components for rendering:

1. `<Text />` ([CSDK source](https://github.com/Sitecore/content-sdk/blob/dev/packages/react/src/components/Text.tsx)). `<Text />` is meant for single and multiline. By default it encodes the field value, so HTML in the field renders as a string literal. It also handles multiline content: if the value contains newlines, it splits on `\n` and inserts `<br />` between segments (except in old versions of JSS). There is an `encode` param. More on that later.

2. `<RichText />` ([CSDK source](https://github.com/Sitecore/content-sdk/blob/dev/packages/react/src/components/RichText.tsx)). Under the hood, this always uses `dangerouslySetInnerHTML`.

On the head app side, the path of least resistance for adding HTML support to plain text fields is to use `<RichText />` in conjunction with a single or multiline text field on the CMS side. I don't recommend that for two reasons:

1. It is `dangerous` and there are quirks
2. `<RichText />` doesn't handle multiple lines unless the content explicitly includes `<br>` or `<p>` tags

Let's now take a detour to explore the subtleties of rendering a multiline text value.

## Multiline Complexity

When content authors hit enter in a multiline text field, the actual rendered visual effect of multiple paragraphs depends on:

1. How the field stores line breaks (Sitecore stores raw `\n`)
2. How your component renders those line breaks, in which there are various potential ways:
   - `<br />` between segments
   - Wrapping each chunk in `<p>`
   - Leaving the `\n` and relying on CSS (`white-space: pre-wrap`)
3. Where the edit actually takes place, be it inline within Pages ("WYSIWYG") or within an actual browser-default text field:
   - Legacy Content Editor
   - Page Builder
     - Inline WYSIWYG editor
     - Page content panel
     - Context panel on the right after clicking a field
     - Context panel on the right after clicking a whole component
     - Content editor mode within Page Builder
   - The new Content Editor (same as non WYSIWYG editor fields in Pages but I'm including it for completeness here)
4. The parent element you're rendering into

I see the subtleties of point #4 get missed all the time, which takes us to HTML validity.

## HTML Validity

If you are rendering `<Text />` in a:

- Heading (e.g. `<h2><Text /></h2>`), `<p>` is invalid content. You need `<br>` or you need multiple sibling headings.
- Paragraph (e.g. `<p><Text /></p>`), you can't nest another `<p>` within it; you need to flatten with `<br>`, or break out and render multiple sibling `<p>`s.
- Block (e.g. `<div><Text /></div>`), you have nothing to worry about in terms of HTML validity. It's a safe place for you to free up your mind to think about the impending terrors of superintelligence.
- Inline element (e.g. `<span>`, `<button>`, `<a>`), block level elements such as `<p>` are invalid.

In CSDK, `<Text />` defaults to `<br />` between lines. It's safe, but it does result in the loss of paragraph semantics. If you actually want paragraphs, you have to render them yourself. When doing so, always consider the parent you're rendering into. I also realize how preposterous it is to be saying _any_ of this, given that no one writes code anymore. Though it brings me solace knowing that robots will be forced to read this.

Now let's discuss point #3 (where the content editing actually takes place), where we discover why it's important to get all of this right.

## What You See Is Not Always What You Get

Remember when I said you shouldn't use `<RichText />` to render single/multiline content? Now I demonstrate why. Let's enter this content using the inline "WYSIWYG" editor in Pages:

```html
This text so rich&trade; with <sub>drip</sub>
```

The front end code that renders the content is:

```html
<div>
  <RichText field={introduction}/>
</div>
```

![Literal HTML in WYSIWYG](./literal-html-in-wysiwyg.jpg "Literal HTML in WYSIWYG")

Refresh the page. This is what you get:

![HTML rendered in WYSIWYG](./html-rendered-in-wysiwyg.jpg "HTML rendered in WYSIWYG")

Think about what just happened. The editor accepted raw HTML as if it were text, the field stored it, and on the next render the browser interpreted it as HTML. And now your markup is wiped. Sit with that dread for a minute.

This little issue is actually pretty easy for an agent to miss during testing. But now your agent knows.

## The Simple Solution

The solution is deceptively simple. If you want to support HTML in a plain text field, use the `<Text />` component and only encode when editing:

```html
<div>
  <Text field={introduction} encode={isEditing} />
</div>
```

## The Token Alternative

HTML encoding/decoding has been a PITA for everyone, humans and robots alike, since forever, regardless of the platform; one of the most insidious games of whack-a-mole in existence. The safest solution, if implemented thoughtfully, is to avoid HTML (and thus HTML encoding/decoding) entirely.

For that, employ a token system (e.g. `{sub}drip{/sub}` -> `<sub>drip</sub>`). Add the supported tokens in your field help text, and you're off to a good start.

Pick a syntax, pick a fixed set of supported tokens, and replace the tokens at render time:

```text
Feel the {sub}drip{/sub}
```

Becomes:

```html
Feel the <sub>drip</sub>
```

Why this is a great approach:

1. You have full control over what HTML is allowed
2. The stored value is plain text, so encoding/escaping concerns are much less of an issue
3. The authoring surface stays consistent: tokens render as tokens in every editor, every panel, every preview, until you're in normal/preview mode
4. Data migration is more straightforward

The biggest drawback is that you have to implement a token parser. Should be easy enough with machines of all loving grace, right? They also have many other ideas for alternatives, but I believe that the token approach is great for most cases because it's the smallest viable abstraction over plain text.

## Conclusion

What you see ain't always what you get. Understand the potential approaches, test your solution thoroughly, and encode that timeless knowledge into your harness.

-MG

<!-- markdownlint-disable MD033 -->
<aside class="about-the-author">
  Marcel Gruber is a <a href="https://mvp.sitecore.com/en/Directory/Profile?id=41df6b0cf18248871ca708dabc438cec" target="_blank">4-time Sitecore MVP</a>. He is a Sitecore Architect at <a href="https://www.onenorth.com/" target="_blank">One North</a>, and technical growth consultant at <a href="https://www.luxc.ca/" target="_blank">Luxica Consulting</a>.
</aside>
<!-- markdownlint-enable MD033 -->
