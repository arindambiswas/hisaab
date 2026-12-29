# Hisaab — proof of what moved

A self-contained story deck for **Hisaab**, a household bank-transaction
watchdog: ten story frames on December 2026's banking-fraud wave, then a
16-question first-users survey. One HTML file, zero external requests,
works offline once downloaded.

**Live:** https://arindambiswas.github.io/hisaab/

## What's here

| File | Role |
|---|---|
| `index.html` | The deck — story + survey. Fully self-contained (inline CSS/JS, no CDNs, no webfonts). |
| `og.png` | 1200×630 social/WhatsApp link-preview card. Referenced by the `og:image` tag in `index.html`. |

## How it's deployed

GitHub Pages, from `main` at the repo root. Any push to `main` republishes
within a minute or so — no build step.

## Source of truth

This repo is the **published mirror**, not the workspace. The deck is
authored and verified locally (Playwright audits, `node --check`, rendered
screenshots) in the founder's private `hisaab` project. Publishing is:

```sh
cp <local>/hisaab-proof-of-what-moved.html site/index.html   # after verification
git add -A && git commit -m "…" && git push
```

Edit here only for emergencies; the next publish from the workspace will
overwrite it.

## Survey endpoint

The survey posts anonymously to an Apps Script Web App (`ENDPOINT_URL` in
`index.html`); open/submit pings land in a private spreadsheet. The
endpoint is unauthenticated by design — anonymous responses are the point.
Spam/volume controls are a known open question, not yet implemented.
