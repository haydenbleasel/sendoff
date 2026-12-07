# Accessibility

Sendoff should work for everyone it reaches: people who read a newsletter sent with it, people who sign up for one or leave one, and people who set it up and write the issues. Most readers never know Sendoff is involved. They open an email or a signup page, so that's where we take the most care.

This document covers what we aim for, what we check, what we know falls short and how to tell us about a problem. If something in Sendoff got in your way, go straight to [reporting it](#reporting-accessibility-issues).

## Priorities

We work toward [WCAG 2.2](https://www.w3.org/TR/WCAG22/) Level AA. It's a goal that guides our work, not a claim: nobody has audited Sendoff against it.

What we work on, starting with what reaches the most people:

1. **The emails.** Every issue uses one fixed layout, so improving the layout improves every issue.
   - Headings in an issue are real headings, so screen reader users can jump between sections.
   - Every image needs alt text: Sendoff won't accept a draft with an image that has none.
   - Link colors are adjusted until they reach a contrast ratio of at least 4.5:1 on both the light and dark backgrounds, whatever accent color the newsletter uses.
   - Every email has a plain-text version alongside the HTML.
   - Every email has one-click unsubscribe headers, so mail apps can show their own Unsubscribe button as well as the link in the footer.
2. **The public pages:** signup, confirmation, unsubscribe and resubscribe. They're short pages built from native HTML forms and buttons, with a labeled email field, errors that screen readers announce, a visible focus outline and a dark mode that follows your system setting.
3. **What newsletter owners use:** the live preview, the page that connects an app to Sendoff, `bun create sendoff` and setup, and the website and docs at [sendoff.dev](https://sendoff.dev). Sendoff has no dashboard. Owners run it by asking an AI agent like Claude or Codex, in an app they already use, along with whatever accessibility support that app has. The preview's controls are labeled buttons that say which option is selected. The preview's transitions and the website's split-flap animation switch off when your system asks for reduced motion.

Across all of these, we focus on keyboard use, screen readers, color contrast, reduced motion and plain language.

## Contributor expectations

If you change something people see or use, like the email layout, a page, the preview, the website or the setup prompts:

- Use native HTML first: a link to go somewhere, a button to do something and a `<label>` for every field. Add ARIA only when no native element fits.
- Make sure it works from the keyboard alone: everything reachable with Tab, in a sensible order, with a visible focus outline.
- Don't rely on color alone to carry meaning, and keep text at a contrast ratio of at least 4.5:1 in light and dark mode. For colors based on the accent, the email theme does this with `ensureContrast` in `apps/app/src/email/color.ts`.
- Give images alt text that says what they show, or an empty `alt=""` when they're only decoration.
- Respect `prefers-reduced-motion`: turn animations and transitions off or tone them down.
- For the email layout, check `/preview/sample` in light and dark mode, and keep the plain-text version (`apps/app/src/email/text.ts`) in step with the HTML.
- If you can, try the change with a screen reader, like VoiceOver on macOS and iOS, NVDA on Windows or TalkBack on Android.

The [pull request template](.github/pull_request_template.md) already asks for screenshots when the email layout or a page changes. For those changes, also say how you checked it: with the keyboard, with a screen reader (and which one), and in light and dark mode. If you couldn't check something, say so, and we'll check it in review.

The tests cover part of this: they check that drafts with images missing alt text are rejected, and that link colors reach 4.5:1 for very light, very dark and mid-tone accent colors. CI doesn't run an automated accessibility checker on the pages yet, so the rest is checked by hand.

## Reporting accessibility issues

Sendoff is self-hosted, so each newsletter runs its own copy. Who can fix a problem depends on where it is:

- **What a newsletter says or shows**, like its writing, its link text, its images and their descriptions, or its logo, is up to the person who sends it. Please contact them.
- **How Sendoff works or lays things out**, like the email layout, the signup and unsubscribe pages, the preview, setup, or the website and docs, is up to us. Please tell us.

If you're not sure which it is, tell us anyway and we'll help work it out.

To tell us, [open a bug report](https://github.com/haydenbleasel/sendoff/issues/new?template=bug_report.yml) and start its title with "Accessibility:". Choose the area closest to where it happened, or "Something else". It helps to include:

- What you were trying to do, like reading an issue, signing up or unsubscribing
- What happened, and what you expected to happen
- Where it happened: the page's address, or the email's subject and the mail app you read it in
- Your browser or mail app, your operating system and any assistive technology you use, like a screen reader, magnifier, voice control or switch device, with versions if you know them
- Screenshots or a recording, only if they're easy to make

You don't need to tell us about any disability, know which guideline applies or know the cause. A description of what got in your way is enough.

Reports are public GitHub issues, and there's no private way to send one, so leave out anything you don't want to share publicly, like email addresses, tokens and keys.

### Severity

We set the severity when we look at a report. You don't need to.

| Severity | What it means | For example |
| --- | --- | --- |
| Critical | Stops someone from finishing a core task, with no workaround | The unsubscribe button can't be reached with the keyboard, or a screen reader can't read an issue's text |
| Serious | The task is possible, but only with a lot of effort or a workaround | An error on the signup form isn't announced, or link text is hard to read in dark mode |
| Moderate | Gets in the way or confuses, but people can get past it | A preview control has no clear name, or headings are out of order |
| Minor | A small annoyance | A screen reader reads out a decorative icon |

Core tasks are reading an issue, signing up, confirming and unsubscribing, and for newsletter owners, setting up, connecting an agent, previewing and sending.

### How we respond

- We'll reply as soon as we can, and ask any questions we need without doubting what you ran into.
- There's no set timeline for fixes, but critical and serious problems come before other bugs and new features.
- If there's a way around the problem while a fix is on its way, we'll share it in the issue.
- We'll keep the issue updated, and ask you to try the fix before we close it, if you're willing.
- Fixes to the Worker ship in a release, and the release notes say so. Because each newsletter runs its own copy, a fix reaches a newsletter's emails and pages once its owner updates with `bun run update`. Fixes to the website and docs go live at sendoff.dev with the next release.

## Ownership and maintenance

[Hayden Bleasel](https://github.com/haydenbleasel) maintains Sendoff and is responsible for its accessibility: looking at reports and setting their severity, keeping reporters updated, checking pull requests against the expectations above and keeping this document accurate.

We review this document whenever a release changes the email layout, a public page or setup, and at least once a year. If the maintainer changes, the new maintainer takes on this role and updates this section.

## Supported environments

We haven't formally tested Sendoff with every combination of browser, mail app and assistive technology. Here's what we build for:

- **Emails:** widely used mail apps, including Apple Mail, iOS Mail, Gmail and Outlook. Dark mode follows your system setting in Apple Mail, iOS Mail and Outlook for Mac. Other apps show the light version, or darken it themselves.
- **Pages and the preview:** current versions of Chrome, Edge, Firefox and Safari, on desktop and mobile.
- **Setup:** terminals on macOS, Linux and Windows. CI tests `bun create sendoff` on Linux and Windows.
- **Assistive technology:** keyboard-only use, screen readers like VoiceOver, NVDA, JAWS and TalkBack, zoom and voice control. If one of these doesn't work with part of Sendoff, we want to hear about it.

## Known limitations

- **Everything Sendoff writes is in English.** The signup, confirmation and unsubscribe pages and the footer of every email are in English, and pages and emails mark themselves as English. A screen reader may read a newsletter written in another language with English pronunciation. Right-to-left languages aren't supported. There's no language setting yet.
- **The signup form uses Cloudflare Turnstile to keep bots out.** It usually runs without you noticing, but when it asks you to prove you're human, that check comes from Cloudflare, and we can't change it. If it stops you, ask the newsletter's owner to add you. They can add you directly, and you'll get a confirmation email instead.
- **Setup hasn't been tested with screen readers.** `bun create sendoff` and `bun run setup` ask their questions in the terminal, with menus and progress spinners that some screen readers read poorly. If you get stuck, open an issue and we'll help you through it.
- **Sendoff can't check what a newsletter says.** It requires alt text on every image, but can't tell whether the alt text is useful, and it can't change a newsletter's writing, link text or images.

## Feedback and improvements

Ideas for making Sendoff more accessible, or for improving this document, are welcome as a [feature request](https://github.com/haydenbleasel/sendoff/issues/new?template=feature_request.yml) or a pull request. If something is stopping you from using Sendoff right now, [report it as a problem](#reporting-accessibility-issues) instead, so it gets a severity and a response.

Last reviewed: December 2026.
