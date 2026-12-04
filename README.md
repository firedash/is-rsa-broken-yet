# Is RSA Broken Yet?

A one-page static explainer. Everything is in `docs/index.html`; there is no build step.

## What updates by itself

"Latest headlines" loads from the public Hacker News search API on each visit. A scheduled job re-checks the news every 6 hours and updates the timeline and "Last checked" date. The job also sets the verdict itself (NO / NOT SURE / YES) with no human review, using the evidence bar in its prompt, and pushes straight to `main`. Check the commit history if the verdict ever changes.

## Before launch

1. Set `SIGNUP_URL` and `TIP_URL` in `docs/index.html` (buttons stay hidden while empty).
2. Re-check the sources. The "Last checked" date is updated by the scheduled job and also appears on the share card.
3. Open every source link once.
4. If you move to a custom domain, update `og:url` and `og:image`.

## Deploy

GitHub Pages: in the repository, open Settings, then Pages, choose "Deploy from a branch", branch `main`, folder `/docs`.

## Rules for edits

- No Anthropic or Claude branding in the name, domain or logo.
- Never ask visitors for keys or seed phrases.
- Every factual claim keeps a source.
