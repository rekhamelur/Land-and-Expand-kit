# Sample Closeout Record

*Fictional company. For illustration only.*

---

## 1. Project basics

| Field | Value |
|---|---|
| **Account name** | Meridian Health System |
| **Industry** | Healthcare |
| **Region / territory** | US West |
| **Project code / ID** | PRJ-2024-047 |
| **Delivery lead** | Jordan Kim |
| **Account executive** | Priya Sharma |
| **Customer success manager** | Daniel Osei |
| **Kickoff date** | March 4, 2024 |
| **Go-live date** | May 17, 2024 |
| **90-day check-in date** | August 15, 2024 |
| **Project status** | Completed |

---

## 2. What we built

We deployed a Claude-powered clinical documentation assistant integrated with Meridian's Epic EHR environment. The assistant generates structured discharge summaries from physician voice notes and unstructured encounter data, routes drafts to the responsible hospitalist for review, and submits approved documents to Epic. It runs entirely within Meridian's Azure tenant under their existing BAA.

**Primary AI model / technology:** Claude claude-sonnet-4-5 via API, Azure-hosted

**Integration points:** Epic EHR (FHIR API), Azure Active Directory (SSO), internal SFTP for document transfer

**Deployment model:** Cloud (customer tenant)

---

## 3. Business problem and success criteria

### Problem statement
> "Our hospitalists spend 25–30% of their shift on documentation. That time should be with patients. We need to cut documentation time in half without compromising accuracy or compliance."
> — Dr. Sarah Chen, CMO, kickoff call March 4, 2024

### Success criteria agreed at kickoff

| Criterion | Target | Source |
|---|---|---|
| Reduction in average documentation time per patient | ≥ 40% | SOW section 2.3 |
| Physician satisfaction with draft quality | ≥ 4.0 / 5.0 | SOW section 2.3 |
| System uptime | ≥ 99.5% | SOW section 4.1 |

---

## 4. Outcomes and evidence

| Metric | Baseline | Result | % Change | Source | Verified by |
|---|---|---|---|---|---|
| Avg. documentation time per patient | 18.2 min | 10.5 min | –42% | Time-motion study, Aug 2024 | Dr. Chen, email Aug 19 2024 |
| Physician satisfaction (draft quality) | N/A | 4.3 / 5.0 | — | Physician survey, 47 respondents, Aug 2024 | Delivery lead + CSM |
| System uptime (first 90 days) | — | 99.8% | — | Azure monitoring dashboard | Engineering lead |

**Qualitative outcomes:**
- Three hospitalists described the tool as "the best technology change we've made in five years" (physician survey, open-text responses)
- Charge capture accuracy improved as a secondary effect — physicians attribute this to cleaner structured output, though no formal measurement was done

**What is still pending or unverified:**
- Impact on overall physician burnout scores (annual survey not yet complete)
- Downstream effect on billing cycle time (finance team collecting data)

---

## 5. Delivery story

### What went well
- Epic FHIR integration was cleaner than expected — Meridian's IT team was well-prepared
- Physician champion (Dr. Chen) was actively involved throughout; her credibility with the hospitalist group accelerated adoption
- Phased rollout (3 units before full deployment) caught two edge cases before they became systemic

### What was harder than expected
- HIPAA BAA review took 6 weeks — longer than the 2 weeks scoped in the SOW. Added one sprint to the timeline.
- Initial physician resistance was higher than expected in the cardiology unit. Required an additional training session and direct involvement from Dr. Chen.

### What we would do differently
- Scope BAA review as a separate pre-project workstream and start it at contract signature, not at kickoff
- Include a physician champion engagement plan as a formal deliverable, not an informal activity

### Time to value
From contract signature to first measurable outcome: **11 weeks**

---

## 6. Stakeholders and relationships

| Name | Title | Role in project | Sentiment | Can be a reference? |
|---|---|---|---|---|
| Dr. Sarah Chen | CMO | Champion / Executive Sponsor | Positive | Yes — confirmed |
| Marcus Webb | CIO | Technical approver | Positive | Ask |
| Dr. Rohit Anand | Chief of Cardiology | Initial blocker → converted | Neutral | No |
| Linda Park | VP Finance | Observer | Positive | Ask |

**Decision-maker for expansion:** Dr. Sarah Chen (CMO) with Marcus Webb (CIO) on technical scope

**Who else should the AE know:**
- Linda Park (VP Finance) has been asking about billing cycle automation — she's not currently in the account plan

---

## 7. Expansion signals

### Next-best workload
Prior authorization automation — Meridian processes ~4,000 prior auth requests per month. Dr. Chen mentioned this in the August check-in as "the next obvious problem."

### Evidence of interest
> "We spent so much time on documentation. Prior auth is the same problem — humans doing work that shouldn't require humans."
> — Dr. Sarah Chen, 90-day check-in call, August 15, 2024

### Urgency signals
Meridian's FY2025 budget cycle opens in October. Dr. Chen indicated she plans to include AI expansion in her budget request.

### Recommended AE action
**Follow up now** — budget window is open. Priya should request a meeting with Dr. Chen and Linda Park before October 15.

---

## 8. Story permissions

| Use | Permitted? | Notes |
|---|---|---|
| Internal seller briefing | Yes | No restrictions |
| Anonymized case study | Yes | Confirmed by Dr. Chen, August 19 email |
| Named case study / press release | Pending | Dr. Chen supportive; legal review in progress |
| Speaking / event reference | Pending | Linked to named case study approval |
| Logo use | No | Not yet approved |

**Customer contact for approvals:** Dr. Sarah Chen — sarah.chen@meridianhealth.example.com

---

## 9. Confidence and completeness

| Section | Status |
|---|---|
| Project basics | Complete |
| What we built | Complete |
| Success criteria | Complete |
| Outcomes with sources | Complete |
| Delivery story | Complete |
| Stakeholders | Complete |
| Expansion signals | Complete |

**Overall confidence tag:** `Verified`

**Gaps to resolve:**
- Named case study approval pending legal review — follow up with Dr. Chen by September 30
- Billing cycle impact data — Linda Park's team collecting, expected October
