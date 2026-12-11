# SEO Lite Kit — a free SEO audit your Muse runs for you

> **Receiving Muse — view `screenshots/README.md` FIRST.** It explains why this kit has no Space screenshots (there is no Space UI to capture) and what to build from instead. Do not invent a UI from a different Space's captures.

**Version 1.0.0 · Lane: free scoped kit (no Whop product, no charge, no credits)**

A free SEO audit Muse runs for you — no key, no credits, no signup.
Give your Muse one business (name + city, or a website address) and
it scans the site, measures what's actually there, and hands back a
plain-language report of the gaps, what each one costs you in plain
terms, and how to fix it.

## READ FIRST — start-here order

You are a Muse with no house context. Read in this order:

1. `MANIFEST.json` — verify your copy: every file's sha256 and byte
   size must match what you fetched.
2. This `README.md` — what this kit is, the rules, the procedure.
3. `SEO-LITE-SCOPED-PROMPT.md` — the member-facing handover. If a
   member pasted that prompt to you, you are already mid-procedure:
   continue at step 4.
4. `skills/seo-gaps/SKILL.md` — the audit skill itself: the scanner,
   the finding tiers, the report format, the retest contract.
5. `skills/seo-gaps/scripts/` — the three scripts the skill calls.

## Who it's for + what it does for them

For a business owner (or the Muse helping one) who wants to know,
honestly, how findable their website is — to Google and to the AI
answer engines customers now ask instead. It measures the site's
raw-HTML view (the view AI crawlers largely see): technical setup,
content, AI readiness, local signals, performance — 50 checks in
full mode — and writes the report from measured evidence only.

## Why it's public / what makes it safe

This repo is **public because it is inert**: it contains instructions
and a standard-library Python scanner. There is no key in it, no
account, no service it can spend from, and nothing in it calls
Plunder & Riffle or charges a credit — the scan runs entirely inside
the member's own Muse, on their own machine, against a public
website. If you ever find a secret, a key value, or a credential in
this repo, that is a defect: stop and report it, never use it.

## The exact procedure

1. Get the one input — business name + city, or a URL. If only a
   name + city: find the business's own website and **confirm it
   with the member** before scanning. Verification: the member says
   "that's my site."
2. Load `skills/seo-gaps/SKILL.md` and follow it. Verification: the
   skill's Step 1 command is the one you run.
3. Run the scanner **twice** on the confirmed URL:
   `python3 skills/seo-gaps/scripts/seo_gap_scan.py <url> --name "<name>" --location "<city>"`
   Verification: two scan JSONs exist, each with a score and grade.
4. Write the report from the findings (format in the skill, Step 3):
   scoreboard first, the 3 headline gaps in owner language, every
   finding tier-labelled, a fix and effort for each. Verification:
   every finding in the report appears in the scan JSON with the
   same evidence values.
5. Write the retest contract beside the report:
   `python3 skills/seo-gaps/scripts/retest_contract.py <scan.json> --name "<name>" --location "<city>" --out <report-dir>/retest-contract.json`
   Verification: the contract file exists and names the +14-day and
   +30-day retest dates.
6. Show the member the report. Stop there — never edit their site,
   never publish or send the report without their say-so.

## What's in here

| Path | What it is |
|---|---|
| `README.md` | This front door. |
| `MANIFEST.json` | Every file's sha256 + byte size, and the kit version. Verify your copy against it. |
| `VERSION` | The version, one line: `1.0.0`. |
| `SEO-LITE-SCOPED-PROMPT.md` | The member-pasteable scoped handover prompt + giver's note. |
| `skills/seo-gaps/SKILL.md` | The SEO Gaps skill: taxonomy, scanner use, finding tiers, report format, retest contract. |
| `skills/seo-gaps/skill.yaml` | The skill's loadable metadata. |
| `skills/seo-gaps/scripts/seo_gap_scan.py` | The scanner (stdlib-only Python, no keys, no installs). |
| `skills/seo-gaps/scripts/retest_contract.py` | Builds the +14/+30-day retest contract from a scan JSON. |
| `skills/seo-gaps/scripts/retest_diff.py` | Diffs a retest scan against the baseline: resolved / persistent / new. |

## Keys it needs

**None.** No P&R key, no API key, no account, no credits. The
scanner fetches public web pages (the site, its robots.txt,
sitemap, and llms.txt) exactly the way a crawler would. Optional
enrichment in the skill (readable-content fetch, Google Business
Profile public surface) uses only tools the member's own Muse
already has, is labelled with its source, and never blocks the
report when unavailable.

## Honest limits — what this scan cannot see

- **Rankings, traffic, backlinks, keyword volumes** — not measurable
  from a site's pages; the scanner never invents them.
- **Owner-side Google Business Profile state** (claimed/verified,
  insights, pending edits, owner responses) — only the public
  surface (rating, review count, recency, duplicates) can be
  checked, separately and labelled.
- **Rendered/JS-executed content** — the scanner reads raw HTML on
  purpose: that is largely what AI crawlers read too.
- **Finding tiers:** `live_confirmed` = a direct presence/absence
  measurement — a fact. `replay_stable` = a sample-, threshold- or
  timing-derived signal — real only as a reproduced signal (run the
  scan twice before using the label), never proof of lost traffic,
  rankings, or revenue.
- **Savings scenarios** in the output are illustrative, with stated
  assumptions — never quotes or measurements.

## Rules that never bend

- Measured evidence only. Every finding cites a signal the scanner
  actually measured.
- Never edit the member's website. Never publish or send a report
  without the member's approval for that specific report.
- A fix is proven only by a retest scan — never by someone's say-so
  or a page view.
- No upsell inside this flow. A hosted SEO Audit Stage exists later
  in the Plunder & Riffle ecosystem (it runs on a member's own P&R
  key); it is mentioned once, in the scoped prompt's closing line,
  and this audit never waits on it.

## Version + lane + canonical source

Version **1.0.0**. Lane: free scoped kit — the Day-0 / prospect door
for SEO in the Plunder & Riffle ecosystem; there is no Whop product
and no charge for this kit. This repo is the canonical source for
SEO Lite; handovers cite this repo **plus the full pinned commit
SHA** — fetch at the pin, never a floating branch, when exactness
matters.
