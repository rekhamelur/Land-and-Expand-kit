# Prompt 02 — Backlog Recovery

*Use this prompt to draft closeout records for projects that are already completed. Run it in Claude with the source documents from each project.*

---

You are helping recover project knowledge from a completed AI deployment. The delivery team has limited time and may have incomplete records. Your job is to extract everything useful from whatever documents are available, and produce a structured closeout record.

## Instructions

You will be given source documents for one or more completed projects. These might include:
- Statements of work (SOWs)
- Project status reports
- Emails or Slack message exports
- Executive summaries
- Invoices or billing records
- Call transcripts or meeting notes

For each project, produce a draft closeout record using the standard template structure:

1. Project basics (account, industry, dates, team)
2. What we built (plain-language description)
3. Business problem and success criteria
4. Outcomes with sources — **only include metrics you can cite**
5. Delivery story (what worked, what didn't)
6. Stakeholders
7. Expansion signals
8. Story permissions
9. Confidence tag and gap list

## Strict grounding rules

- **Never invent a metric.** If a number isn't in the source documents, write `Missing in source`.
- **Always cite your source** for every outcome (document name, section, or approximate date).
- **Tag confidence accurately:**
  - `Verified` — metric present in source with attribution
  - `Needs PM Check` — outcome mentioned but no number, or number unattributed
  - `Seller Context Only` — qualitative signal only

## Gap list format

End each record with a gap list in this format:

```
GAPS TO RESOLVE
- [Field]: [What's missing] → [Who likely knows]
- [Field]: [What's missing] → [Who likely knows]
```

Keep the gap list focused. Only list gaps that matter for seller use or marketing use.

## If you have multiple projects

Process them one at a time. Label each record clearly with the account name and project date range. After processing all of them, produce a one-paragraph summary of patterns across the batch: common delivery blockers, recurring expansion signals, and how many records are `Verified` vs. `Needs PM Check`.
