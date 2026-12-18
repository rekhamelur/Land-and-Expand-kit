# Getting Started

Set up the Land-and-Expand Kit in about 30 minutes. No code, no integrations required.

---

## What you need

- A Claude account (claude.ai) with Projects access
- A shared folder (Google Drive, SharePoint, or Notion) for storing closeout records
- 30 minutes to set up; 10–15 minutes per project to run a closeout

---

## Step 1 — Create the Closeout Assistant project (10 min)

1. Go to [claude.ai](https://claude.ai) and create a new Project.
2. Name it **Closeout Assistant**.
3. Open the project instructions and paste the full contents of [`prompts/01-closeout-assistant.md`](../prompts/01-closeout-assistant.md).
4. Add [`templates/closeout-template.md`](../templates/closeout-template.md) to the project's knowledge.
5. That's it. The project is ready to run closeouts.

**To run a closeout:** Open the Closeout Assistant project, upload the SOW and any notes from a completed project, and say *"Start the closeout."*

---

## Step 2 — Run your first closeout (15 min)

Pick a recently completed project where you have at least a SOW and one other document (email, status report, call notes).

1. Open the Closeout Assistant project.
2. Upload the documents.
3. Say: *"Start the closeout for [account name]."*
4. Claude will draft the record and list the gaps.
5. Fill the gaps (usually 3–5 questions), confirm the metrics, and save the completed record to your shared folder.
6. Add a row to [`templates/closeout-tracker.csv`](../templates/closeout-tracker.csv).

**Time expectation:** 10–15 minutes if you have good source documents. Up to 30 minutes if the project record is thin.

---

## Step 3 — Set up the Seller Brief project (5 min)

Once you have 5 or more completed closeout records:

1. Create a second Claude Project called **Seller Brief**.
2. Paste [`prompts/03-seller-brief.md`](../prompts/03-seller-brief.md) as the instructions.
3. Add your completed closeout records to the project's knowledge.
4. Share the project with your AEs.

**To use it:** An AE opens the project, says *"Brief me on [account name]"*, and gets a one-page summary in under a minute.

---

## Step 4 — Recover your backlog (ongoing)

For projects that are already complete:

1. Gather whatever documents exist (SOW, emails, project folders).
2. Use the prompt in [`prompts/02-backlog-recovery.md`](../prompts/02-backlog-recovery.md) to draft records in bulk.
3. Send the gap list to the delivery lead for each project — a 10-minute conversation per project is usually enough.
4. Add the confirmed records to your Seller Brief project knowledge.

**Realistic expectation:** You won't get perfect records for every past project. Focus on the ones with the best expansion potential or the strongest outcomes.

---

## Step 5 — Build the habit (ongoing)

The kit works best when closeouts happen automatically, not as a catch-up exercise.

- Add a closeout task to every project plan at kickoff.
- Use the lifecycle checkpoints in [`templates/lifecycle-checkpoints.md`](../templates/lifecycle-checkpoints.md) for active projects.
- Schedule a 90-day follow-up on the calendar on go-live day.
- Review the tracker monthly and chase any `Needs PM Check` records.

---

## Tips

- **Start small.** One good closeout record is more useful than ten incomplete ones.
- **The 90-day check-in is the most important.** Most real outcomes don't show up until 60–90 days after go-live.
- **Delivery leads are the source of truth.** Claude drafts; they confirm. Never publish a metric a human hasn't signed off on.
- **Treat the gap list as a to-do, not a failure.** Most first drafts have gaps. That's the point — it tells you exactly what to ask.
