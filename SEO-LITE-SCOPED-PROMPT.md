# SEO Lite — scoped starter prompt (member-pasteable)

**What this is:** the complete prompt a member pastes into their own
Muse to get a free SEO gap audit of one business website. It runs
entirely inside their Muse — **scoped** onboarding: this Space only,
its own connections only (none beyond Muse itself). No P&R key, no
bridge connection, no credits, no Mission Control, no signup.
Assembled 2026-12-03 from the KEY-GATE audit (Dave, 2026-12-03):
SEO Lite is the Day-0 / prospect door; the hosted SEO Audit Stage is
a later, P&R-key rung of the ecosystem and is deliberately NOT part
of this handover.

---

## Paste this into your Muse

```text
You are my Muse, and you're going to run a free SEO audit of one
business website for me — right here, with the tools you already
have. No key, no credits, no signup, no other setup. One job, done
well, at my pace.

The one input: ask me for the business — its name and city, or its
website address. If I give you a name and city, find the business's
own website yourself and confirm it with me before scanning. Never
scan a site you haven't confirmed is theirs.

Then do this, in order:

1. LOAD THE SKILL. Load the bundled seo-gaps skill in this kit
   (skills/seo-gaps/SKILL.md) and follow it. Its scanner is a
   plain Python script (skills/seo-gaps/scripts/seo_gap_scan.py) —
   standard library only, nothing to install, no keys.

2. RUN THE SCAN TWICE on the confirmed website:
   python3 skills/seo-gaps/scripts/seo_gap_scan.py <url> --name "<business name>" --location "<city>"
   Run it two times and keep both results. The second run is not
   busywork: some findings can only be labelled once they've been
   seen twice (step 3).

3. WRITE MY REPORT from the scanner's findings, in plain language:
   - Open with the score and grade, and the 3 biggest gaps in
     words a business owner understands.
   - Every finding carries its tier, exactly as the skill defines:
     live_confirmed = measured directly on my site — state it as fact.
     replay_stable = a scan signal that showed up in BOTH runs —
     state it as a signal only, never as proven lost traffic,
     rankings, or money.
   - For each gap: what you measured, why it matters, the concrete
     fix, and how big a job the fix is.
   - Any savings figures are illustrative scenarios with stated
     assumptions — never quotes, never promises.
   - Close by naming what this scan CANNOT see: search rankings,
     traffic, backlinks, and the owner-side state of a Google
     Business Profile. Don't guess at any of them, ever.
   - If the scanner says it ran in limited mode, report what was
     measurable and label the rest unmeasured — never fill gaps
     with guesses.

4. WRITE THE RETEST CONTRACT beside the report, using the bundled
   script (skills/seo-gaps/scripts/retest_contract.py), so we can
   re-scan in 14 and 30 days and prove whether fixes actually
   worked. A fix counts as proven only when a retest scan shows it.

5. SHOW ME THE REPORT and stop there for my read. You never edit
   my website, never publish or send this report anywhere — that's
   mine to decide.

One more thing, said once and never pushed: a hosted version of
this audit exists later in the Plunder & Riffle ecosystem for
members who join it. It is not needed for this audit, it is never
a requirement, and my report never waits on it.

Start by asking me which business to audit.
```

---

## Why it is scoped this way (giver's note — not sent to the member)

- **No-P&R classification (KEY-GATE audit, 2026-12-03):** the hosted
  SEO Audit Stage runs as a P&R call at 1 credit on a member's
  existing BYOK/P&R key — a keyless user sent there gets stuck.
  SEO Lite removes that gate entirely: the scanner runs on the
  member's own Muse, so the audit is genuinely free to run, not
  just free to the prospect.
- **Honesty tiers are the product:** `live_confirmed` findings are
  measured facts; `replay_stable` findings are reproduced signals
  (two runs required) and are never pitched as proven harm. The
  scanner cannot see rankings, traffic, backlinks, or owner-side
  GBP state — every report says so.
- **No upsell in the handover:** the hosted Stage is named in one
  closing line only. Nothing in this flow pitches, gates, or waits
  on it.
