# Land-and-Expand Kit

**Turn finished deployments into customer success stories and expansion insights.**

A clean, modern single-page web app that helps enterprise AI delivery teams capture post-deployment intelligence — fast. Built for GTM leads and delivery managers who have messy closeout notes and no time for long CRM forms.

---

## 🎯 What It Does

After an AI deployment wraps, this tool turns raw notes (Slack dumps, emails, call transcripts, Certinia exports) into two high-value outputs:

- **Seller Land-and-Expand Briefs** — ready for the AE, with next-best workload pitch and tailored discovery questions
- **Marketing Evidence Cards** — anonymized, metric-verified stories ready for case studies and campaigns

It runs two parallel workflows:

| Track | Use When |
|-------|----------|
| **Live Closeout** | Capturing a single project as it closes |
| **Batch Backfill** | Retrospectively processing many completed accounts at once |

---

## ✨ Features

### Tab 1 — Live Closeout
- Toggle between **Paste Raw Notes** (transcripts, emails, bullets) and a **Quick 4-Question Form**
- One click generates two side-by-side copyable cards:
  - 🎯 **Seller Land-and-Expand Brief** — account snapshot, deployed tech, delivery risks, champion, next workload pitch, 3 AE discovery questions
  - 📣 **Marketing Evidence Card** — industry, use case, anonymized problem/solution, verified metrics, time-to-value
- **Save to Repository** appends the record to the shared view

### Tab 2 — Batch Backfill
- Paste multiple account blocks separated by `---`
- **Load 10 Sample Accounts** button for instant demo
- Extracts every account into a structured table with:
  - Account · Industry & Use Case · Verified Outcome · Delivery Blocker · Expansion Signal · Confidence Tag
- **Strict grounding rule:** never invents missing metrics — displays `Missing in source` and auto-tags as `Needs PM Check`
- 📩 **PM Check Ping** button generates a pre-filled 2-minute Slack/email for every gap

### Tab 3 — Repository & Insights
- Searchable, filterable table (by Industry, Confidence, Track)
- **KPI strip:** Total · Verified · Needs PM Check · Seller Context Only
- **Voice of Delivery Rollup:** recurring friction themes (Security/Compliance, Data Hygiene, Infrastructure, Procurement) + urgent pipeline triggers
- **Export CSV** and **Copy All as Markdown**

### Confidence Tags
| Tag | Meaning |
|-----|---------|
| 🟢 **Verified** | Quantified metric confirmed in source — ready for marketing |
| 🟡 **Needs PM Check** | Outcome mentioned but unconfirmed or missing data |
| 🔵 **Seller Context Only** | Qualitative signal only — useful for AE, not marketing |

---

## ⚙️ Settings — Pluggable AI Layer

The app ships in **Demo Mode** (smart rule-based extraction, works instantly with zero setup).

To enable live Claude AI extraction:
1. Click ⚙️ **Settings** (top right)
2. Enter your Anthropic API key (`sk-ant-...`)
3. Set model (default: `claude-sonnet-4-20250514`)

The `extractWithClaude(rawText, mode)` function is cleanly separated in the code — swap in your key and get richer, more nuanced extraction instantly.

---

## 🚀 Running Locally

No build step needed. It's a single self-contained HTML file.

**Option 1 — Open directly in browser:**
```bash
open index.html
```

**Option 2 — Serve locally (recommended for localStorage persistence):**
```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

**Option 3 — Deploy to GitHub Pages:**
1. Go to your repo Settings → Pages
2. Set source to `main` branch, `/ (root)`
3. App will be live at `https://rekhamelur.github.io/Land-and-Expand-kit`

---

## 🏗️ Tech Stack

| Layer | Choice |
|-------|--------|
| UI Framework | React 18 (CDN, no build step) |
| Styling | Tailwind CSS (CDN) |
| State Persistence | `localStorage` |
| AI Layer | Pluggable — Demo Mode by default, Claude API optional |
| Deployment | Any static host or `python3 -m http.server` |

---

## 📁 Structure

```
Land-and-Expand-kit/
├── index.html          # Complete app (React + Tailwind, self-contained)
└── README.md           # This file
```

---

## 🗺️ Roadmap

- [ ] Native Anthropic API integration with streaming
- [ ] Salesforce / HubSpot CRM push via webhook
- [ ] Multi-user shared repository (Supabase backend)
- [ ] Automated PM Check Ping via Slack API
- [ ] PDF / PowerPoint export for evidence cards
- [ ] Role-based views (AE · Marketing · Delivery Lead)

---

## 👤 Author

Built for the Dell AI Services GTM & Delivery team.
Designed to close the loop between delivery reality and go-to-market storytelling.

---

## 📄 License

MIT — use freely, adapt for your team.
