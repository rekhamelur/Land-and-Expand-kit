# Pilot Playbook

An 8-week plan for running a Land-and-Expand Kit pilot with one team, plus the metrics that tell you whether it's working.

---

## Goal

Run the kit with one delivery team (3–5 projects) over 8 weeks. At the end, you should have:
- At least 3 completed closeout records with verified outcomes
- A working Seller Brief project used by at least 2 AEs
- A clear picture of what it takes to scale

---

## Week-by-week plan

### Weeks 1–2: Setup and first closeout

**Actions:**
- Set up the Closeout Assistant Claude Project (30 minutes — see getting-started.md)
- Identify 3 recently completed projects with available source documents
- Run the first closeout with the delivery lead present — treat it as a training session
- Identify gaps and assign follow-up owners

**What good looks like:**
- First closeout drafted in under 20 minutes
- Gap list has fewer than 5 items
- Delivery lead says the draft is roughly accurate

**Common problems at this stage:**
- Source documents are thin (SOW only, no call notes) → allocate more time per project
- Delivery lead doesn't have 20 minutes → schedule it; don't skip it
- Claude draft has significant errors → check that the template is in the project knowledge

---

### Weeks 3–4: Build the backlog

**Actions:**
- Complete closeouts for the 2 remaining identified projects
- Run backlog recovery on 2–3 older projects using `prompts/02-backlog-recovery.md`
- Chase gaps from Week 1–2 closeout with PM follow-up pings
- Add all completed records to a shared folder

**What good looks like:**
- 5 records in the shared folder
- At least 2 records tagged `Verified`
- Gap chasing takes less than 30 minutes per record

---

### Weeks 5–6: First seller brief

**Actions:**
- Set up the Seller Brief Claude Project
- Add the 5 completed records to its knowledge
- Brief 2 AEs and ask them to use it before their next customer meeting
- Collect feedback: was the brief accurate? Was anything missing? Did it save time?

**What good looks like:**
- AE uses the brief before a meeting
- AE feedback is positive or specific ("it was missing X")
- At least one AE asks for more accounts to be added

**What to do if the brief is inaccurate:**
- Check the closeout record for that account — the brief is only as good as the record
- Update the record and re-add it to the project knowledge

---

### Weeks 7–8: Measure and decide

**Actions:**
- Review all records: how many are `Verified`, `Needs PM Check`, `Seller Context Only`?
- Run a leadership rollup using `prompts/05-leadership-rollup.md`
- Interview 1–2 AEs: did having the brief change how they approached the meeting?
- Document what it took (time per closeout, gap resolution time, AE adoption friction)
- Decide: expand to more teams, adjust the process, or pause

---

## Metrics

### Volume metrics (track weekly)
| Metric | Target by Week 8 |
|---|---|
| Closeout records created | 5+ |
| Records tagged Verified | 3+ |
| Records with pending gaps resolved | 80%+ |
| AEs who used a seller brief | 2+ |

### Quality metrics (assess at Week 8)
| Question | How to measure |
|---|---|
| Are the briefs accurate? | AE feedback (1–5 scale) |
| Do sellers find them useful? | AE feedback (1–5 scale) |
| Are metrics traceable to sources? | Spot-check 3 records |
| Are gap lists being resolved? | Count open vs. closed gaps |

### Leading indicators of scale readiness
- Delivery leads ask to run closeouts without being prompted
- AEs request briefs before meetings proactively
- Marketing asks for stories from the library
- Leadership references the rollup in a team meeting

---

## Adoption risks and mitigations

| Risk | Mitigation |
|---|---|
| Delivery leads don't have time | Make the first closeout a 15-minute conversation, not a form to fill. Claude does the heavy lifting. |
| Source documents are too thin | Start with your best-documented projects. Use lifecycle checkpoints on future projects to avoid this. |
| AEs don't use the briefs | Find one AE who wants it, make it work for them, let them evangelize internally. |
| Metrics are hard to verify after the fact | The 90-day check-in is non-negotiable for verified outcomes. Put it on the calendar on go-live day. |
| Team moves on after the pilot | Assign one person to own the kit. Without an owner it won't survive the next reorganization. |

---

## After the pilot

If the pilot works, the most important next step is **assigning a permanent owner** — someone whose job includes keeping the closeout tracker up to date, chasing gaps, and refreshing the Seller Brief project knowledge as new records come in.

Without an owner, the kit becomes a folder of stale documents within 90 days.
