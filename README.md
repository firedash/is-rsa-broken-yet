# Is RSA Broken Yet?

A one-page static explainer. Everything is in `docs/index.html`; there is no build step.

## What updates by itself

"Latest headlines" loads from the public Hacker News search API on each visit. The verdict, cards, timeline and "Last checked" date are edited by hand.

## Before launch

1. Set `SIGNUP_URL` and `TIP_URL` in `docs/index.html` (buttons stay hidden while empty).
2. Re-check the sources and update the "Last checked" date, which also appears on the share card.
3. Open every source link once.
4. After you have a domain, add `og:url` and an `og:image` with an absolute address so shared links show a preview.

## Deploy

GitHub Pages: in the repository, open Settings, then Pages, choose "Deploy from a branch", branch `main`, folder `/docs`.

## Rules for edits

- No Anthropic or Claude branding in the name, domain or logo.
- Never ask visitors for keys or seed phrases.
- Every factual claim keeps a source.
