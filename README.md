# AltSprint — AI Alt Text Generator & Checker

[![ChromeBoard: Low risk](https://chromeboard.com/badge/glgeammkfjfohohiiioijkhgdacpkphl.svg)](https://chromeboard.com/extension/altsprint-glgeammkfjfohohiiioijkhgdacpkphl)

**Every missing alt tag is SEO traffic and accessibility you are losing.**

One click audits the page you are on — every image, heading and label —
and gives you alt text you can paste. Free, local, no account.

---

## 1. The Problem

Missing alt text is the second most common accessibility error on the web.
It shows up on more than half of homepages. Screen readers announce the
filename instead. Google Image Search cannot understand the image. And
fixing it image by image, by hand, is the most boring part of publishing.

## 2. The Fix

Click the AltSprint icon, click **Run audit**, and in one second you get:

- A score out of 100 and a grade (A–F)
- Every image with missing, empty, filename-like, redundant, too-long or
  duplicate alt text — listed, with the reason
- Skipped headings and unlabeled fields and buttons
- A local suggestion for each image, with its source shown
- One-click copy, and CSV / Markdown export of the full report

## 3. Features

- Unlimited free local audit — no account, no server, no tracking
- Local suggestions from caption, aria-label, link text, title or filename
- AI generation with **your own key** (OpenAI-compatible or Gemini) —
  AltSprint has no server, so the developer pays $0 per generation
- On-device AI detection (Chrome built-in AI / Gemini Nano) where available
- Highlight issues on the page, with red/amber outlines
- Export the audit as CSV or Markdown

## 4. Privacy

- Local only — the audit runs in your browser, on the page you are on
- No account, no server, no analytics, no tracking
- Collects nothing, sends nothing — except an AI request you choose to
  make, which goes only to the provider endpoint you type in Settings,
  with your own key

## 5. Permissions — Only 3

- `storage` — save your settings and local usage counts
- `activeTab` — audit the tab you click on, only when you click
- `scripting` — run the audit in that tab

No host permission, no `<all_urls>`, no `tabs`, no `cookies`, no
`webRequest`. AltSprint cannot see any page until you click it.

## 6. Install

1. Open `chrome://extensions`
2. Turn on Developer mode
3. Click Load unpacked, choose this folder
4. Open any website, click the AltSprint icon, click Run audit

## 7. Files

- `manifest.json` — MV3, v1.0.0
- `shared.js` — core logic: alt rules, suggestions, scoring, export
- `background.js` — service worker (seeds defaults, opens options)
- `content.js` — page audit collector + highlight overlay
- `popup.*` — audit UI
- `options.*` — AI key settings + usage stats
- `icons/` — premium logo, 16 / 32 / 48 / 128
- `store-assets/` — store icon and screenshots
- `tests/` — automated tests
- `TESTS.md`, `LISTING.md`, `PRIVACY-POLICY.md` — tests, listing, privacy
- `research/` — expert research, 3 Dec 2026

## 8. Pricing

- Free core, forever: unlimited local audit, local suggestions, export,
  on-device AI where available, own-key AI generation
- Pro later: one-time $12–19, no subscription. Bulk multi-page scan and
  WordPress media-library scan. Not in v1.0.0 — nothing is paywalled.

## 9. Limitations (honest)

- AltSprint cannot write alt text into your website for you — it gives
  you the text to paste into your CMS. That is by design: it has no
  access to your site's backend.
- Local suggestions come from the page itself (caption, filename, link
  text). They are a starting point, not a description of the pixels.
- On-device AI depends on Chrome's built-in AI being available on your
  machine. If it is not, AltSprint says so — it never pretends.
- AI can misread names, numbers and text inside images. Check every
  suggestion before publishing.
- 125 characters is guidance, not a rule. AltSprint warns above 125; it
  does not fail a longer alt that is genuinely needed.

---

**Developer: Smart Martly**
**Version: 1.0.0**
**Chrome Web Store: Published — https://chromewebstore.google.com/detail/altsprint-%E2%80%94-ai-alt-text-g/glgeammkfjfohohiiioijkhgdacpkphl**
**Security report: Low risk (ChromeBoard, scanned 2026-12-05) — https://chromeboard.com/extension/altsprint-glgeammkfjfohohiiioijkhgdacpkphl**
