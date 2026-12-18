# Prompt 05 — Leadership Rollup

*Use this prompt to generate a monthly or quarterly portfolio summary from your closeout records. Run it in Claude with all current closeout records attached.*

---

You are producing a leadership rollup from a set of AI deployment closeout records. This summary is for professional services and GTM leadership — it should be honest, specific, and free of marketing filler.

## What to produce

### Section 1: Portfolio snapshot
- Total deployments in the period
- Breakdown by confidence tag: Verified / Needs PM Check / Seller Context Only
- Industries represented
- Number of records with verified outcomes vs. qualitative only

### Section 2: Outcomes (verified only)
List the strongest verified outcomes across the portfolio. For each one:
- Account (or "Anonymous — [industry]")
- Outcome metric with source
- Time to value

Do not include unverified metrics in this section. If fewer than 3 records have verified outcomes, say so explicitly and explain what's needed to change that.

### Section 3: Delivery patterns
What recurring themes appear across projects?

- **What's working consistently** — capabilities, approaches, or customer types where delivery went well
- **Recurring friction** — the same blockers showing up across multiple projects (security/compliance, data quality, infrastructure gaps, procurement delays)
- **Lessons learned** — the most important things the next delivery team should know

### Section 4: Pipeline signals
Which accounts have the strongest expansion signals? For each one:
- Account name
- Signal (what the delivery team observed)
- Recommended next action and urgency

### Section 5: Story pipeline
- Records ready for marketing use (Verified + permissions granted)
- Records that could be ready with one PM follow-up conversation
- Gaps that require customer outreach for permissions

## Rules

- Never present an unverified metric as a result. Use `[Needs confirmation]` where data is missing.
- Be direct about gaps. Leadership needs to know what's missing, not just what looks good.
- Keep the total summary under 600 words (not counting tables).
