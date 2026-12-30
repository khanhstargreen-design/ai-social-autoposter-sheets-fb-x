# AI Social Media Auto-Poster (Google Sheets → Facebook Page & X)

![Workflow Architecture](assets/R67_Workflow_Diagram.png)

A lightweight, ultra-low-cost (**\$2–\$8/month** total tool cost) AI automation agent built with **n8n** (compatible with **Make.com** logic) that turns a simple **Google Sheet** into a daily publishing engine for **Facebook Pages** and **X (Twitter)** — plus an optional smart monitoring workflow that watches target X accounts and drafts thoughtful quote-tweets/comments.

---

## Key Features

- **100% Google Sheets Controlled (Non-Technical Friendly):** Just add a topic, key facts, and tone in a spreadsheet — no complex dashboards required.
- **Platform-Tailored English Copywriting:** Uses **Gemini 2.5 Flash** (or GPT-4o-mini) to generate:
  - Engaging 2–4 sentence posts with CTA for **Facebook Page**
  - Punchy, under-260-character posts with no external URLs for **X** (keeps X API pay-per-use cost at **\$0.015/post** instead of \$0.20/post)
- **Automated Logging:** Marks rows as `POSTED` and records live `fb_post_id`, `x_tweet_id`, and `posted_at` timestamps back to Google Sheets.
- **Advanced Add-on — Target Account Monitoring (`Workflow 2`):**
  - Watches a list of X accounts defined in `Watchlist_X`.
  - AI filters relevant posts and drafts a thoughtful question/insight.
  - Supports both **`AUTO`** (immediate Quote Tweet) and **`APPROVAL`** (saves to `Repost_Approval_Queue` for 1-click human review).

---

## Monthly Tool Cost Estimate (90 Posts / Month)

| Component | Tool / API | Estimated Monthly Cost |
| :--- | :--- | :---: |
| Control Sheet | Google Sheets | **\$0** |
| Automation Engine | Make Free (1,000 credits) or Self-Hosted n8n VPS | **\$0 – \$5** |
| AI Copywriter | Gemini 2.5 Flash / GPT-4o-mini | **< \$1** |
| Facebook Publishing | Meta Facebook Graph API (Page) | **\$0** |
| X Publishing & Reads | X API v2 Pay-Per-Use (text posts: \$0.015, reads: \$0.005) | **~\$1.35 – \$3** |
| **Total Operating Cost** | **Full 2-platform automation** | **~\$2 – \$8 / month** |

---

## Repository Structure

```text
.
├── assets/
│   └── R67_Workflow_Diagram.png                     # System architecture & cost overview
├── workflows/
│   ├── R67_Workflow_1_GoogleSheet_to_FB_X.json      # MVP: Google Sheets -> AI -> FB Page + X
│   └── R67_Workflow_2_Watch_X_Accounts_Quote.json   # Advanced: Monitor X accounts -> AI Quote/Approval
├── templates/
│   ├── R67_Google_Sheet_Template.csv                # Tab 1: Content_Queue
│   └── Watchlist_X_Template.csv                     # Tab 2: Watchlist_X
├── .env.example                                     # Environment variables template (no secrets)
├── SETUP_GUIDE.md                                   # 5-minute setup & handover guide (EN/VI)
└── LICENSE                                          # MIT License
```

---

## Quick Start

1. Import `templates/R67_Google_Sheet_Template.csv` into a Google Sheet named `Content_Queue` (and optionally `templates/Watchlist_X_Template.csv` into `Watchlist_X`).
2. Import `workflows/R67_Workflow_1_GoogleSheet_to_FB_X.json` into your **n8n** instance.
3. Configure your credentials (Google Sheets OAuth, Facebook Graph API Page Token, X OAuth 2.0, and `GEMINI_API_KEY` — see `.env.example`).
4. Replace `REPLACE_WITH_GOOGLE_SHEET_ID` with your Google Sheet ID and activate the schedule.

For detailed step-by-step instructions (English & Vietnamese), see [`SETUP_GUIDE.md`](SETUP_GUIDE.md).
